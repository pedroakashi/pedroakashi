"""
obterdadoscurva — Lambda de captura de curvas do IM8 (mesmo padrão da obterdadospreco).

Fluxo (Guia de Implementação v1.0, seção 3, passos 3 a 8):
  evento do Connector -> valida e filtra as curvas do escopo (curvas_escopo.py: tabela do guia, seção 14)
  -> idempotência no DynamoDB (mesma curva/data/versão já enfileirada = evento repetido, ignora)   [RECEIVED]
  -> credenciais (InfraSecretsMX3) -> token (STS)                                                  [CAPTURING]
  -> cadastrocurvas (tipo e convenção de prazo) -> pontos (pricing ou transfer) -> só os vértices
  -> guarda JSON bruto, hash e pilares no DynamoDB                                                 [CAPTURED]
  -> publica na SQS uma mensagem LEVE com as chaves do registro (PK/SK)                            [QUEUED]

Sem TABLE_NAME (DynamoDB desligado), a mensagem da SQS leva a curva e os pilares completos.
"""
import uuid

import controle_service as controle
from credentials_service import obtain_client_credentials
from curva_event_model import CurvaEventModel, EventoInvalido
from curvas_escopo import esta_no_escopo
from http_request_error import HttpRequestError
from im8_curvas_service import Im8CurvasService
from logger_config import logger
from pilares_service import filtrar_pilares
from sqs_service import publicar_mensagem
from sts_service import StsService


def lambda_handler(event, context):
    request_id = getattr(context, "aws_request_id", "local")
    correlation_id = str(uuid.uuid1())
    logger.configure(extra={"correlation_id": correlation_id, "aws_request_id": request_id})
    registros = event if isinstance(event, list) else [event]
    logger.info("Início da lambda ObterDadosCurvas.", total_eventos=len(registros),
                dynamodb="ligado" if controle.habilitado() else "desligado")

    # 1) Valida, filtra o escopo e checa idempotência antes de qualquer chamada externa.
    resultados, curvas = [], []
    for elemento in registros:
        try:
            curva = CurvaEventModel.from_event(elemento["payload"]["value"])
        except (EventoInvalido, KeyError, TypeError) as e:
            logger.error("Evento de curva inválido, descartado.", erro=str(e))
            resultados.append({"status": "INVALIDO", "erro": str(e)})
            continue
        if not esta_no_escopo(curva.codigo_curva):
            logger.info("Curva fora do escopo, ignorada.", codigo_curva=curva.codigo_curva, nome_curva=curva.nome_curva)
            resultados.append({"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva, "status": "IGNORADA"})
            continue

        pk, sk = controle.chave(curva.codigo_curva, curva.data_liberacao, curva.data_inclusao)
        existente = controle.obter(pk, sk)
        if existente and existente.get("status") in controle.JA_ENFILEIRADA:
            logger.info("Evento repetido: curva já processada, ignorada.", pk=pk, sk=sk, status=existente.get("status"))
            resultados.append({"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva,
                               "status": "DUPLICADA", "pk": pk, "sk": sk})
            continue
        controle.atualizar(pk, sk, controle.RECEIVED, correlation_id, contar_tentativa=True, campos={
            "curveCode": curva.codigo_curva, "curveName": curva.nome_curva, "executionDate": curva.data_liberacao,
            "sourceEvent": curva.to_dict()})
        curvas.append((curva, pk, sk))

    if not curvas:
        logger.info("Nenhuma curva para capturar no lote.", total=len(resultados))
        return {"correlation_id": correlation_id, "resultados": resultados}

    # 2) Credenciais e token só quando há curva para capturar.
    try:
        credentials_model = obtain_client_credentials()
        sts_token = StsService().obtain_sts_token(credentials_model)
    except Exception as e:
        for curva, pk, sk in curvas:
            controle.atualizar(pk, sk, controle.ERROR, correlation_id, erro=f"credencial/token: {e!r}"[:500])
        raise
    im8_service = Im8CurvasService(correlation_id, credentials_model.client_id)

    for curva, pk, sk in curvas:
        controle.atualizar(pk, sk, controle.CAPTURING, correlation_id)
        try:
            tipo, convencao = im8_service.obter_cadastro(sts_token, curva)
            if curva.tipo_curva and curva.tipo_curva != tipo:
                logger.warning("Tipo do evento diferente do cadastro; usando o do cadastro.",
                               codigo_curva=curva.codigo_curva, tipo_evento=curva.tipo_curva, tipo_cadastro=tipo)
            curva.tipo_curva, curva.convencao_prazo = tipo, convencao
            resposta, url = im8_service.obter_pontos(sts_token, curva)
            pontos, pilares = filtrar_pilares(resposta)
            if not pilares:
                raise ValueError("curva sem vértices (pilares) na resposta da API")
        except (HttpRequestError, ValueError) as e:
            logger.error("Falha ao capturar a curva.", codigo_curva=curva.codigo_curva, erro=str(e))
            controle.atualizar(pk, sk, controle.ERROR, correlation_id, erro=str(e))
            resultados.append({"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva,
                               "tipo_curva": curva.tipo_curva, "convencao_prazo": curva.convencao_prazo,
                               "status": "ERRO", "erro": str(e), "pk": pk, "sk": sk})
            continue

        payload_hash = controle.hash_payload(resposta)
        controle.atualizar(pk, sk, controle.CAPTURED, correlation_id, campos={
            "curveType": curva.tipo_curva, "conventionPrazo": curva.convencao_prazo, "sourceEvent": curva.to_dict(),
            "rawPayload": controle.payload_para_item(resposta), "payloadHash": payload_hash, "pillars": pilares,
            "totalPoints": len(pontos), "totalPillars": len(pilares)})
        logger.info("Curva capturada.", codigo_curva=curva.codigo_curva, total_pontos=len(pontos),
                    total_pilares=len(pilares), payload_hash=payload_hash[:16])

        # Republicação idêntica (mesmo payload de uma versão já entregue): não gera carga duplicada.
        igual = controle.versao_entregue_com_hash(pk, payload_hash, sk)
        if igual:
            logger.info("Republicação idêntica de versão já entregue: não enviada.", pk=pk, sk=sk, igual_a=igual)
            controle.atualizar(pk, sk, controle.DUPLICATE, correlation_id, campos={"duplicateOf": igual})
            resultados.append({"codigo_curva": curva.codigo_curva, "status": "DUPLICADA", "pk": pk, "sk": sk})
            continue

        # Mensagem para a Lambda de gravação: leve (chaves) com DynamoDB; completa sem ele.
        if controle.habilitado():
            mensagem = {"correlation_id": correlation_id, "pk": pk, "sk": sk,
                        "curva": {"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva}}
        else:
            mensagem = {"correlation_id": correlation_id, "curva": curva.to_dict(), "pilares": pilares}
        try:
            enviada = publicar_mensagem(mensagem)
        except Exception as e:
            logger.error("Falha ao publicar na SQS de curvas.", codigo_curva=curva.codigo_curva, erro=repr(e)[:300])
            controle.atualizar(pk, sk, controle.ERROR, correlation_id, erro=f"SQS: {e!r}"[:500])
            resultados.append({"codigo_curva": curva.codigo_curva, "status": "ERRO", "erro": f"SQS: {e!r}"[:300],
                               "pk": pk, "sk": sk})
            continue
        if enviada:
            controle.atualizar(pk, sk, controle.QUEUED, correlation_id)

        resultados.append({
            "codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva, "tipo_curva": curva.tipo_curva,
            "convencao_prazo": curva.convencao_prazo, "status": "CAPTURADA", "url_chamada": url,
            "total_pontos": len(pontos), "total_pilares": len(pilares), "enviada_fila": enviada,
            "pk": pk, "sk": sk, "mensagem_sqs": mensagem,
        })

    logger.info("Término.", total=len(resultados))
    return {"correlation_id": correlation_id, "resultados": resultados}
