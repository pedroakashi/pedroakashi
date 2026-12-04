# Obter Dados Curvas (`obterdadoscurva`)

Lambda que captura as curvas do IM8 e envia para a Lambda de gravar dados Murex. Segue o *Guia de Captura de Curvas IM8 v1.0* e o padrão da `obterdadospreco`: `requests` (com retry), `loguru` (logs em JSON), `boto3` (Secrets Manager e SQS), credencial no `InfraSecretsMX3` e token no STS.

**Escopo:** todas as curvas da tabela do Guia de Implementação v1.0 (seção 14), listadas em `curvas_escopo.py` (código IM8 → nome). Curvas que chegarem fora dessa lista são marcadas como `IGNORADA`, sem chamar a API. **Atenção:** a lista foi transcrita de fotos e tem 38 das 39 curvas do guia; a linha entre `JPY_KLm0_RM01` e `USD_KLg0_RM01` estava cortada. Conferir com o documento original e incluir a que falta.

**Fluxo:** evento do Connector (Kafka) → valida e filtra as curvas do escopo → credenciais (`InfraSecretsMX3`) → token (STS) → `cadastrocurvas` (tipo e convenção de prazo, ex.: `DC - 360`) → pontos (`pontoscurvas` com `filtro_vertices=true`, ou `pontotransferencias`) → mantém só os vértices (`indicadorVertice = 1`), calcula o Fator = 100000 / PU → guarda JSON bruto, hash e pilares no DynamoDB → publica na SQS uma mensagem leve com as chaves do registro (PK/SK).

**Formato dos pontos (documentação IM8):** a API devolve **PU** (`valorPonto`), não taxa. Cada pilar enviado para a gravação tem `data_vencimento`, `dias_corridos`, `dias_uteis`, `pu` e `fator`. A conversão para taxa (%) é feita na Lambda de gravação.

## Como testar (dentro da pasta da Lambda)

- `python teste_local.py`: simulado, sem rede e sem credencial, com o `evento_teste_3_curvas.json`. Gera `mensagens_sqs.json` para a Lambda de gravar.
- `python teste_local.py todas`: o mesmo, com o `evento_teste_todas_curvas.json` (todas as curvas do escopo). `python teste_local.py console`: só a ITLUP.
- `python teste_local.py rede`: só testa se a máquina alcança o STS e a API de curvas.
- `python teste_real.py`: chama o STS e a API de curvas **de verdade** em DEV, com o código da Lambda (só funciona na VDI). Pede o client secret na hora (não salva) e quais curvas testar (Enter = **todas**, rodando o `lambda_handler` inteiro com o `evento_teste_todas_curvas.json`, como na AWS; `3` = CUD, CUI e ITLUP; `todas` = chamada a chamada; ou códigos/nomes separados por vírgula). Grava as respostas em `respostas_reais`.

Se o pip estiver bloqueado, os testes usam substitutos locais. Instalar: `pip install -r requirements.txt`.

- `python diagnostico_pontos.py`: testa várias curvas, datas e variações da API de pontos de uma vez e diz em quais datas há pontos (só biblioteca padrão; rodar na VDI). Na pergunta das curvas, `todas` testa todas as curvas do guia.
- `python teste_sqs.py`: testa a **SQS de verdade** (fila de dev): publica as mensagens da captura com o `sqs_service.py`, lê da fila, passa para a Lambda de gravação no formato do gatilho e apaga só as que deram certo; opcionalmente repete as com erro até irem para a DLQ. Precisa de `pip install boto3` e das credenciais temporárias da AWS no terminal (passo a passo em `sqs/README.md`).

## Variáveis de ambiente

| Chave | Valor (dev) |
|---|---|
| `AWS_REGION_NAME` | `sa-east-1` |
| `SECRET_MANAGER_NAME` | `InfraSecretsMX3` |
| `AWS_LAMBDA_CLIENT_ID` / `AWS_LAMBDA_SECRET_ID` | nomes das chaves do client ID e do secret da aplicação **lambdacurva** dentro do segredo |
| `URLSts` | `https://des-sts-int.mbi.cloud.ihf` |
| `URL_IM8_CURVAS` | `https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf` (sem `/curvas/v1`) |
| `CA_CERT_PATH` | `/opt/certs/ca_bundle.crt` (layer `cloudsec-itau-ca-bundle-lambda-layer`) |
| `X_APIGW_API_ID` | **não preencher** (a API de curvas não usa esse header) |
| `CURVAS_PERMITIDAS` | opcional: substitui a lista do `curvas_escopo.py` (ex.: `6464;6453;6475`; no StackSpot use `;`). `*` = aceita qualquer curva |
| `FILTRO_VERTICES` | padrão `true`: pede à API só os vértices (`filtro_vertices=true`) |
| `ACCEPT_ENCODING` | padrão `gzip`. A página de pontos pricing cita `br`; para usar, instale também o pacote `brotli` |
| `FILA_CURVAS_URL` | URL da SQS de curvas (vazio = só registra no log) |
| `TABLE_NAME` | tabela do DynamoDB (`murex-curves-capture-dev`); vazio = desligado; `local` = arquivo JSON (só teste) |
| `TABLE_PK` / `TABLE_SK` | nomes das chaves da tabela (padrão `PK` e `SK`) |
| `RAW_PAYLOAD_MAX_BYTES` | tamanho máximo do `rawPayload` guardado no item (padrão 300000) |
| `TTL_DIAS` | opcional: grava `ttl` = agora + N dias (só se aprovado) |
| `LOG_JSON` | `true` na AWS; `false` deixa o log legível no teste local |

## Acesso à API de curvas (pré-requisitos da documentação)

1. Cadastro da sigla consumidora **MX3** nos provedores `CURVA_CADASTRO_PRICING_RO` / `CURVA_CADASTRO_TRANSFER_RO` (RITM8326604, aprovada).
2. Scopes associados ao client ID da `lambdacurva` nos 3 ambientes (**pendente**; sem eles a API responde 403): `curvas-api-curvas.read` (cadastro e pontos pricing) e `curvas-ipv-curvas.write` (cadastro e pontos transfer).
3. Pontos pricing também pedem os provedores `CURVA_PONTO_PRICING_RO` e `ASSET_CURVAS`; pontos transfer, `CURVA_PONTOS_TRANSFER_RO`.

Headers enviados (documentação de curvas): `Authorization: Bearer`, `x-itau-apikey` (client ID), `x-itau-correlationID` (UUID) e `Accept-Encoding`.

| Endpoint | Parâmetros |
|---|---|
| `GET /curvas/v1/cadastrocurvas` | `NomCurv` (ou `CodCurv`) e `ApenasUltimaVersao=true` |
| `GET /curvas/v1/pontoscurvas/{nome_curva}` | `data_execucao=yyyymmdd` (obrigatório) e `filtro_vertices=true` |
| `GET /curvas/v1/pontotransferencias` | `codigocurva` (int) e `dataexecucaocurva=yyyy-mm-dd`; sem `horaexecucaocurva` = última curva do dia |

## Persistência no DynamoDB (`controle_service.py`)

Segue o **Guia de Implementação v1.0, seção 7 (modelo proposto)**. O mesmo `controle_service.py` está nas duas Lambdas.

**Tabela:** `murex-curves-capture-{ambiente}` (ex.: `murex-curves-capture-dev`), variável `TABLE_NAME`. Chaves:

| Chave | Valor | Exemplo |
|---|---|---|
| `PK` (String, partition) | `CURVE#<curveCode>#<executionDate>` | `CURVE#6475#20261202` |
| `SK` (String, sort) | `EVENT#<data_inclusao do evento>` | `EVENT#2026-12-02T18:05:00Z` |

Cada evento (versão) da curva vira um item. Atributos do item:

| Atributo | Conteúdo |
|---|---|
| `curveCode` / `curveName` / `curveType` / `executionDate` | identificação da curva |
| `conventionPrazo` | convenção do cadastro (ex.: `DC - 360`), usada na conversão PU → taxa |
| `status` | `RECEIVED`, `CAPTURING`, `CAPTURED`, `QUEUED`, `TRANSFORMING`, `DELIVERED`, `ERROR` (+ `DUPLICATE`) |
| `sourceEvent` | evento normalizado do Kafka |
| `rawPayload` | JSON bruto da API de pontos (se passar de `RAW_PAYLOAD_MAX_BYTES`, padrão 300 KB, não é guardado e gera aviso; o guia pede decidir S3 depois de medir o maior payload real) |
| `payloadHash` | SHA-256 do payload, para deduplicação e integridade |
| `pillars` | os vértices normalizados (vencimento, dias, PU, fator), lidos pela gravação |
| `templateVersion` / `deliveredFile` / `deliveredFileHash` | gravados pela gravação no `DELIVERED` |
| `correlationId` | rastreabilidade ponta a ponta |
| `attempts` / `lastError` | operação e suporte |
| `createdAt` / `updatedAt` | timestamps UTC |
| `ttl` | só se `TTL_DIAS` for preenchida (guia: "se aprovada") |

**Fluxo de status:**

| Etapa | Lambda | Status |
|---|---|---|
| Evento válido e no escopo | captura | `RECEIVED` |
| Consultando a API | captura | `CAPTURING` |
| JSON bruto, hash e pilares guardados | captura | `CAPTURED` |
| Mensagem leve (`pk` + `sk`) publicada na SQS | captura | `QUEUED` |
| Gravação leu o item e está montando o XML | gravação | `TRANSFORMING` |
| XML entregue | gravação | `DELIVERED` |
| Falha em qualquer etapa | as duas | `ERROR` (+ `lastError`, `attempts`) |

**Idempotência:**
- **Evento repetido** (mesma curva, data e `data_inclusao` já `QUEUED`/`TRANSFORMING`/`DELIVERED`): a captura ignora, sem chamar a API.
- **Republicação idêntica** (novo evento, mas o `payloadHash` é igual ao de uma versão já `DELIVERED`): status `DUPLICATE` (com `duplicateOf`) e nada é enviado para a fila.
- **Mensagem repetida na SQS** de um item já `DELIVERED`: a gravação ignora (`JA_ENTREGUE`).
- Um item `DELIVERED` nunca volta para outro status.
- Item em `ERROR` é reprocessado quando o evento chega de novo.

**Sem `TABLE_NAME`** (tabela ainda não criada), a persistência fica desligada e a mensagem da SQS leva a curva e os pilares completos, como antes. Falha no DynamoDB nunca derruba a Lambda: gera aviso no log.

**Teste local:** os `teste_local.py` usam `TABLE_NAME=local`, que grava em `controle_local.json` (na pasta da captura) no lugar do DynamoDB. No fluxo completo, a captura grava o item e a gravação lê dele. Rodando a captura de novo, a curva entregue aparece como evento repetido.

**Para pedir ao Well:** tabela `murex-curves-capture-dev` com `PK` (String) + `SK` (String), on-demand, e as permissões abaixo nas roles.

## Deploy em dev (StackSpot)

| Input do plugin `infraestrutura-aws-lambda` | Valor |
|---|---|
| function_name | `lambdaobterdadoscurvas` (sugestão, no padrão das de preços) |
| runtime | o mesmo da `obterdadospreco` (`python3.11`); o código roda em 3.11 e 3.12 |
| handler | `lambda_function.lambda_handler` |
| memory_size / timeout | `256` / `100` (igual ao padrão) |
| layers | `cloudsec-itau-ca-bundle-lambda-layer` (**obrigatória**: certificado em `/opt/certs/ca_bundle.crt`) + Datadog, igual à `obterdadospreco` |
| VPC (`aws-vpc-conn`) | `vpc-product-mx3` (precisa alcançar `*.mbi.cloud.ihf` e `*.aws.cloud.ihf`) |
| role (`aws-iam-role-conn`) | `<PENDENTE>` (ver Permissões) |
| bibliotecas | `requests` e `loguru` do `requirements.txt` |

**environment_variables (desenvolvimento):**
```
AWS_REGION_NAME=sa-east-1,SECRET_MANAGER_NAME=InfraSecretsMX3,AWS_LAMBDA_CLIENT_ID=<PENDENTE>,AWS_LAMBDA_SECRET_ID=<PENDENTE>,URLSts=https://des-sts-int.mbi.cloud.ihf,URL_IM8_CURVAS=https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf,CA_CERT_PATH=/opt/certs/ca_bundle.crt,FILTRO_VERTICES=true,ACCEPT_ENCODING=gzip,FILA_CURVAS_URL=<PENDENTE>,TABLE_NAME=murex-curves-capture-dev,LOG_JSON=true
```
- `AWS_LAMBDA_CLIENT_ID` / `AWS_LAMBDA_SECRET_ID`: **nomes das chaves** dentro do `InfraSecretsMX3` onde ficará a credencial de curvas (não é o valor da credencial).
- `FILA_CURVAS_URL` vazia não quebra: a Lambda só registra no log que não enviou. Dá para fazer o primeiro deploy sem a fila.

**Gatilho:** Connector Lambda Sink do tópico Kafka de curvas → alias `v1` da Lambda (`<PENDENTE>`: tópico e configuração do Connector).

## Permissões (para o repositório de IAM)

Sempre com o ARN do recurso específico, nunca `*`.

| Lambda | Ação | Recurso |
|---|---|---|
| captura | `secretsmanager:GetSecretValue` | segredo `InfraSecretsMX3` |
| captura | `sqs:SendMessage` | SQS de curvas |
| gravação | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes`, `sqs:ChangeMessageVisibility` | SQS de curvas |
| gravação | `elasticfilesystem:ClientMount`, `elasticfilesystem:ClientWrite` | EFS do Murex (se `DESTINO=efs`) |
| gravação | `s3:PutObject` | bucket de saída (se `DESTINO=s3`) |
| gravação | `s3:GetObject` | bucket de templates (só se `TEMPLATES_BUCKET` for usado) |
| captura | `dynamodb:GetItem`, `dynamodb:UpdateItem`, `dynamodb:Query` | tabela `murex-curves-capture-{ambiente}` |
| gravação | `dynamodb:GetItem`, `dynamodb:UpdateItem` | tabela `murex-curves-capture-{ambiente}` |
| as duas | `kms:Decrypt` | chave KMS do segredo / da fila, se forem criptografados |
| as duas | logs e VPC (ENI) | normalmente já vem no template do time |

## Arquivos

Todos os arquivos ficam na mesma pasta, sem subpastas.

### `requirements.txt`

```text
# Lambda de captura de curvas (obterdadoscurva) — mesmo padrão da obterdadospreco
requests>=2.31
loguru>=0.7
# boto3 já vem no runtime Python da AWS Lambda (não precisa empacotar).
# Para testar fora da AWS com chamadas reais ao Secrets Manager / SQS, instale também:
# boto3>=1.28
```

### `lambda_function.py`

```python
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
```

### `logger_config.py`

```python
import os
import sys
import time
from sys import platform

from loguru import logger

if platform == "linux" or platform == "linux2":
    os.environ['TZ'] = 'America/Sao_Paulo'
    time.tzset()

logger.remove()
format_template = "<green>{time:YYYY-MM-DD HH:mm:ss.SSS}</green> | <level>{level: <8}</level>\
 | <cyan>{name}</cyan>:<cyan>{function}</cyan>:<cyan>{line}</cyan> - <level>{message}</level> | {extra}"

# Na AWS sai em JSON (serialize=True, igual à obterdadospreco). No teste local, LOG_JSON=false deixa legível.
logger.add(sink=sys.stderr, backtrace=False, diagnose=False, format=format_template,
           serialize=os.getenv("LOG_JSON", "true").lower() == "true")
```

### `curvas_escopo.py`

```python
import os

# Escopo: todas as curvas da tabela do Guia de Implementação v1.0 (seção 14), código IM8 -> nome da curva.
# Conferido em 03/12/2026 contra as fotos das páginas 9 e 10 do guia: 38 curvas batem (nome, código e prazo).
# Falta 1 (o guia lista 39): a linha entre JPY_KLm0_RM01 e USD_KLg0_RM01 ficou cortada na foto. Ver a linha comentada.
# A convenção de prazo (comentário) é só referência: a Lambda usa a que vem do cadastrocurvas.
#
# CURVAS_PERMITIDAS (opcional) substitui esta lista:  6464;6453;6475  (separe por ; , ou |)
#                                                      *              (aceita qualquer curva que chegar)
CURVAS_PADRAO = {
    "7441": "PYG_Klg0",                  # DC-360
    "2327": "NOK_KLm0_RM01",             # DC-360
    "2361": "BRL_KLm0_RM01",             # DU-252
    "2309": "CAD_KLm0_RM01",             # DC-360
    "2310": "CHF_KLm0_RM01",             # DC-360
    "6464": "CUD_KLm0_RM01",             # DC-360
    "4540": "USDBZG_Spm0_RM01",          # DC-360
    "6453": "CUI_KLm0_RM01",             # DC-360
    "2315": "DKK_KLm0_RM01",             # DC-360
    "2348": "EUR_KLm0_RM01",             # DC-360
    "2210": "GBP_SOm0",                  # DC-360
    "6475": "ITLUP_KLm0_RM01",           # DC-360
    "2321": "JPY_KLm0_RM01",             # DC-360
    # "????": "???_KLm0_RM01",            # LINHA 39 DO GUIA (entre JPY e USD_KLg0): cortada na foto, preencher código e nome
    "2368": "USD_KLg0_RM01",             # DU-252
    "2305": "USD_KLm0_RM01",             # DC-360
    "7734": "USDBBAS_Spm0_RM01",         # DC-360
    "2307": "ARS_KLm0_RM01",             # DC-360
    "2308": "AUD_KLm0_RM01",             # DC-360
    "2328": "NZD_KLm0_RM01",             # DC-360
    "2360": "USD_BRml_RM01",             # DU-252
    "2005": "W_CBT_USm0",                # DC-360
    "1997": "S_CBOT_USm0",               # DC-360
    "1998": "C_CBOT_USm0",               # DC-360
    "8405": "U_KLm0",                    # DC-360
    "8406": "OMR_KLm0",                  # DC-360
    "8426": "USDURU_Spm0_RM01",          # DC-360
    "1300": "CNY_KLm0",                  # DC-360
    "1394": "COP_KLm0",                  # DC-360
    "1244": "CLP_KLm0",                  # DC-360
    "1310": "MXN_KLm0",                  # DC-360
    "1312": "PEN_KLm0",                  # DC-360
    "2497": "LA_LME_Usm0_RM01",          # DC-360
    "2003": "SB_NYB_USm0",               # DC-360
    "2000": "LP_LME_USm0",               # DC-360
    "2192": "XB_KLm0",                   # DC-360
    "2002": "CL_NYM_USm0",               # DC-360
    "3681": "PYG_PYm0",                  # DC-360
    "8304": "V_CUI_KLm0_RM01",           # DC-360
}


def curvas_permitidas():
    valor = (os.getenv("CURVAS_PERMITIDAS") or "").strip()
    if valor == "*":
        return None                                    # sem filtro
    if valor:
        return {c.strip() for c in valor.replace(";", ",").replace("|", ",").split(",") if c.strip()}
    return set(CURVAS_PADRAO)


def esta_no_escopo(codigo_curva):
    permitidas = curvas_permitidas()
    return permitidas is None or str(codigo_curva).strip() in permitidas
```

### `credentials_model.py`

```python
from dataclasses import dataclass


@dataclass
class CredentialsModel:
    client_id: str
    client_secret: str
```

### `curva_event_model.py`

```python
import re
from dataclasses import dataclass, asdict
from datetime import datetime
from typing import Optional

TIPOS_VALIDOS = ("BASE", "COMPOSTA", "TRANSFER")


class EventoInvalido(Exception):
    pass


@dataclass
class CurvaEventModel:
    """Evento de curva (payload.value do Connector). nome_tipo_curva é opcional:
    se faltar, o tipo é resolvido pelo cadastrocurvas (guia, 6.4)."""
    codigo_curva: str
    nome_curva: str
    tipo_curva: Optional[str]
    data_liberacao: str      # yyyymmdd
    data_inclusao: str
    convencao_prazo: Optional[str] = None   # do cadastrocurvas (curvaBase.prazo.nome), ex.: "DC - 360", "DU - 252"

    @classmethod
    def from_event(cls, value):
        for campo in ("codigo_curva", "nome_curva", "data_liberacao", "data_inclusao"):
            if not str(value.get(campo) or "").strip():
                raise EventoInvalido(f"campo obrigatório ausente: {campo}")
        tipo = str(value.get("nome_tipo_curva") or "").strip().upper() or None
        if tipo and tipo not in TIPOS_VALIDOS:
            raise EventoInvalido(f"nome_tipo_curva desconhecido: {tipo}")
        return cls(codigo_curva=str(value["codigo_curva"]).strip(),
                   nome_curva=str(value["nome_curva"]).strip(),
                   tipo_curva=tipo,
                   data_liberacao=_para_yyyymmdd(str(value["data_liberacao"]).strip()),
                   data_inclusao=str(value["data_inclusao"]).strip())

    def to_dict(self):
        return asdict(self)


def _para_yyyymmdd(texto):
    if re.fullmatch(r"\d{8}", texto):
        return texto
    if re.match(r"\d{4}-\d{2}-\d{2}", texto):
        return datetime.strptime(texto[:10], "%Y-%m-%d").strftime("%Y%m%d")
    raise EventoInvalido(f"data_liberacao inválida: {texto}")
```

### `http_request_error.py`

```python
class HttpRequestError(Exception):
    def __init__(self, message, status_code, url_called, detalhe=None):
        super().__init__(message)
        self.message = message
        self.status_code = status_code
        self.url_called = url_called
        self.detalhe = detalhe or {}      # diagnóstico: corpo da resposta, x-amzn-ErrorType, x-amzn-RequestId
```

### `credentials_service.py`

```python
import json
import os

import boto3
from botocore.exceptions import ClientError

from credentials_model import CredentialsModel
from logger_config import logger


def obtain_client_credentials():
    """Mesmo padrão da obterdadospreco: segredo compartilhado (SECRET_MANAGER_NAME, ex.: InfraSecretsMX3)
    com uma chave por lambda. Os NOMES das chaves vêm de AWS_LAMBDA_CLIENT_ID / AWS_LAMBDA_SECRET_ID."""
    aws_client_id = os.getenv("AWS_LAMBDA_CLIENT_ID")
    aws_secret_id = os.getenv("AWS_LAMBDA_SECRET_ID")
    region_name = os.getenv("AWS_REGION_NAME")
    secret_name = os.getenv("SECRET_MANAGER_NAME")

    session = boto3.session.Session()
    client = session.client(service_name='secretsmanager', region_name=region_name)

    try:
        secret_value_response = client.get_secret_value(SecretId=secret_name)
        secrets = json.loads(secret_value_response["SecretString"])
        return CredentialsModel(secrets[aws_client_id], secrets[aws_secret_id])
    except ClientError as e:
        logger.exception("Ocorreu um ClientError ao buscar as credenciais no secrets manager.", secret_name=secret_name)
        raise e
    except KeyError as e:
        logger.error("Chave não encontrada no secret.", secret_name=secret_name, chave=str(e))
        raise e
    except Exception as e:
        logger.exception("Ocorreu um erro inesperado durante a recuperação das credenciais.", secret_name=secret_name)
        raise e
```

### `sts_service.py`

```python
import os

import requests
from requests.adapters import HTTPAdapter, Retry

from http_request_error import HttpRequestError
from logger_config import logger


class StsService:

    def __init__(self):
        self.url_base = os.getenv("URLSts")
        self.certificate_path = os.getenv("CA_CERT_PATH")

    def obtain_sts_token(self, credentials_model):
        request_path = self.url_base.rstrip("/") + "/api/oauth/token"
        try:
            session = requests.Session()
            retries = Retry(total=5, backoff_factor=1, status_forcelist=[502, 503, 504], allowed_methods={'GET'})
            session.mount('https://', HTTPAdapter(max_retries=retries))

            data = {
                'grant_type': 'client_credentials',
                'client_id': credentials_model.client_id,
                'client_secret': credentials_model.client_secret
            }
            response = session.get(data=data, url=request_path, verify=self.certificate_path, timeout=10)

            if response.status_code == 200:
                return response.json()['access_token']

            logger.error("Falha no sts request. Não foi possível obter o token.",
                         status_code_error=response.status_code, error_message=response.reason,
                         url_called=response.url)
            raise HttpRequestError(message=response.reason, status_code=response.status_code,
                                   url_called=response.url)
        except HttpRequestError:
            raise
        except Exception as e:
            logger.exception("Ocorreu um erro inesperado durante a recuperação do token jwt do sts.")
            raise e
```

### `im8_curvas_service.py`

```python
import os
from urllib.parse import quote

import requests
from requests.adapters import HTTPAdapter, Retry

from curva_event_model import TIPOS_VALIDOS
from http_request_error import HttpRequestError
from logger_config import logger


class Im8CurvasService:
    """API de curvas do IM8, no mesmo padrão do im8_service.py da obterdadospreco.
    Cabeçalhos da documentação da API de curvas: x-itau-apikey, Accept-Encoding, x-itau-correlationID e
    Authorization. x-apigw-api-id NÃO é usado na API de curvas (só é enviado se a variável for preenchida).
    Accept-Encoding: padrão gzip (ACCEPT_ENCODING). A página de pontos pricing cita 'br'; para usar br, instale o
    pacote 'brotli' junto (o requests só descomprime br com ele).
    A URL é montada pela configuração (URL_IM8_CURVAS): o campo `url` do evento nunca é chamado."""

    def __init__(self, correlation_id, client_id):
        self.base_url = os.getenv("URL_IM8_CURVAS").rstrip("/") + "/curvas/v1"
        self.x_itau_apikey = client_id
        self.x_itau_correlation_id = correlation_id
        self.x_apigw_api_id = os.getenv("X_APIGW_API_ID")
        self.certificate_path = os.getenv("CA_CERT_PATH")

    def obter_cadastro(self, sts_token, curva):
        """cadastrocurvas (última versão): devolve (tipo, convencao_prazo).
        Resposta: vigencias[].desTipoCurv (BASE/COMPOSTA/TRANSFER) e vigencias[].curvaBase.prazo.nome (ex.: 'DU - 252')."""
        cadastro = self._get(sts_token, f"{self.base_url}/cadastrocurvas",
                             {"NomCurv": curva.nome_curva, "ApenasUltimaVersao": "true"}, curva, "cadastrocurvas")
        registros = cadastro if isinstance(cadastro, list) else [cadastro]
        vigencias = [v for r in registros if isinstance(r, dict) for v in (r.get("vigencias") or [])
                     if isinstance(v, dict)]
        vigencias.sort(key=lambda v: not v.get("indUltiVers"))     # última versão primeiro
        for vigencia in vigencias:
            tipo = str(vigencia.get("desTipoCurv") or "").strip().upper()
            if tipo in TIPOS_VALIDOS:
                base = vigencia.get("curvaBase") or {}
                composta = vigencia.get("curvaComposta") or {}
                prazo = ((base.get("prazo") or {}).get("nome") or (composta.get("prazo") or {}).get("nome"))
                logger.info("Cadastro da curva.", codigo_curva=curva.codigo_curva, tipo_curva=tipo,
                            versao=vigencia.get("numVersCurv"), vertice=(base.get("vertice") or {}).get("nome"),
                            prazo=prazo)
                return tipo, prazo
        raise ValueError("tipo da curva (desTipoCurv) não encontrado no cadastrocurvas")

    def obter_pontos(self, sts_token, curva):
        """Documentação 'Pontos curva pricing' e 'Pontos curva transfer':
        BASE/COMPOSTA -> GET /pontoscurvas/{nome}?data_execucao=yyyymmdd[&filtro_vertices=true]
        TRANSFER      -> GET /pontotransferencias?codigocurva=<int>&dataexecucaocurva=yyyy-mm-dd
                         (sem horaexecucaocurva = última curva do dia)."""
        d = curva.data_liberacao                                   # yyyymmdd
        if curva.tipo_curva == "TRANSFER":
            url = f"{self.base_url}/pontotransferencias"
            params = {"codigocurva": curva.codigo_curva, "dataexecucaocurva": f"{d[:4]}-{d[4:6]}-{d[6:]}"}
        else:
            url = f"{self.base_url}/pontoscurvas/{quote(curva.nome_curva, safe='')}"
            params = {"data_execucao": d}
            if os.getenv("FILTRO_VERTICES", "true").lower() == "true":
                params["filtro_vertices"] = "true"                 # a API já devolve só os vértices (pilares)
        return self._get(sts_token, url, params, curva, "pontos"), url

    def _get(self, sts_token, url, params, curva, nome_chamada):
        try:
            session = requests.Session()
            retries = Retry(total=6, backoff_factor=1, status_forcelist=[502, 503, 504], allowed_methods={'GET'})
            session.mount('https://', HTTPAdapter(max_retries=retries))

            headers = {
                "x-itau-apikey": self.x_itau_apikey,
                "x-itau-correlationID": self.x_itau_correlation_id,
                "Authorization": "Bearer " + sts_token,
                "Accept-Encoding": os.getenv("ACCEPT_ENCODING", "gzip"),   # requests descomprime gzip sozinho
            }
            if self.x_apigw_api_id:
                headers["x-apigw-api-id"] = self.x_apigw_api_id

            response = session.get(url=url, params=params, headers=headers, verify=self.certificate_path, timeout=15)
            logger.info(f"Resposta da API {nome_chamada} do IM8.", codigo_curva=curva.codigo_curva,
                        status=response.status_code, url_called=response.url,
                        tamanho_bytes=len(response.content or b""))

            if response.status_code == 200:
                try:
                    return response.json()
                except ValueError:
                    raise HttpRequestError(message="resposta 200 não é JSON (compressão '"
                                           + str(response.headers.get("Content-Encoding")) + "'?)",
                                           status_code=response.status_code, url_called=response.url)

            detalhe = {"corpo": (response.text or "")[:300],
                       "x_amzn_error_type": response.headers.get("x-amzn-ErrorType"),
                       "x_amzn_request_id": response.headers.get("x-amzn-RequestId")}
            logger.error(f"Falha na chamada da api {nome_chamada} do IM8.", status_code_error=response.status_code,
                         error_message=response.reason, url_called=response.url, **detalhe)
            raise HttpRequestError(message=response.reason, status_code=response.status_code,
                                   url_called=response.url, detalhe=detalhe)
        except HttpRequestError:
            raise
        except Exception as e:
            logger.exception(f"Erro inesperado na chamada da api {nome_chamada} do IM8.", url=url)
            raise e
```

### `pilares_service.py`

```python
from datetime import datetime

from logger_config import logger

FATOR_BASE = 100000      # documentação: Fator = 100000 / PU (cálculo feito pelo sistema consumidor)


class RespostaPontosInvalida(ValueError):
    pass


def _data_iso(texto):
    """'2024-11-12' (pricing) ou '07/08/2022 00:00:00' (transfer) -> '2024-11-12'."""
    texto = str(texto or "").strip()
    for formato in ("%Y-%m-%d", "%d/%m/%Y %H:%M:%S", "%d/%m/%Y", "%Y-%m-%dT%H:%M:%S"):
        try:
            return datetime.strptime(texto[:19] if "T" in texto else texto, formato).strftime("%Y-%m-%d")
        except ValueError:
            continue
    return texto or None


def extrair_pontos(resposta):
    """Normaliza a resposta das duas APIs para uma lista de pontos no mesmo formato.

    Pricing (pontoscurvas):         {"success", "request", "result": [{dataVencimento, valorPonto, qtdDiasCorridos,
                                     qtdDiasUteis, indicadorVertice}], "errors"}
    Transfer (pontotransferencias): {"cod_curv", ..., "txt_objt_vlr_curv": [{dat_vcto, vlr_pont, qtd_dia_crri,
                                     qtd_dia_util, ind_vrte}]}
    """
    if not isinstance(resposta, dict):
        raise RespostaPontosInvalida("resposta de pontos não é um objeto JSON")

    if "result" in resposta:                                       # pricing (BASE / COMPOSTA)
        if resposta.get("success") is False:
            raise RespostaPontosInvalida(f"API de pontos retornou success=false: {resposta.get('errors')}")
        brutos, chaves = resposta.get("result") or [], ("dataVencimento", "valorPonto", "qtdDiasCorridos",
                                                         "qtdDiasUteis", "indicadorVertice")
    elif "txt_objt_vlr_curv" in resposta:                          # transfer
        brutos, chaves = resposta.get("txt_objt_vlr_curv") or [], ("dat_vcto", "vlr_pont", "qtd_dia_crri",
                                                                    "qtd_dia_util", "ind_vrte")
    else:
        raise RespostaPontosInvalida(f"formato de resposta desconhecido (chaves: {list(resposta)[:10]})")

    data, valor, corridos, uteis, vertice = chaves
    pontos = []
    for p in brutos:
        if not isinstance(p, dict):
            continue
        pontos.append({"data_vencimento": _data_iso(p.get(data)), "pu": p.get(valor),
                       "dias_corridos": p.get(corridos), "dias_uteis": p.get(uteis),
                       "vertice": int(p.get(vertice) or 0) == 1})
    return pontos


def filtrar_pilares(resposta):
    """Mantém só os vértices (indicadorVertice = 1) e calcula o Fator = 100000 / PU.
    Guia, seção 6.3: PU zerado (ou inválido) é ERRO FUNCIONAL da curva inteira, nunca descarte nem divisão
    automática; assim a curva não vai para o Murex com pilar faltando. Vértice com prazo 0 (o próprio dia) não
    é vencimento e fica de fora. Devolve (pontos_normalizados, pilares)."""
    pontos = extrair_pontos(resposta)
    pilares = []
    for p in pontos:
        if not p["vertice"]:
            continue                                               # ponto interpolado
        try:
            dias = int(p["dias_corridos"])
        except (TypeError, ValueError):
            raise RespostaPontosInvalida(f"vértice com prazo inválido: venc {p['data_vencimento']}, dias {p['dias_corridos']!r}")
        if dias <= 0:
            continue                                               # D0: não é vencimento
        try:
            pu = float(p["pu"])
        except (TypeError, ValueError):
            pu = None
        if pu is None or pu <= 0:
            raise RespostaPontosInvalida(f"vértice com PU zerado ou inválido (erro funcional, guia 6.3): "
                                         f"venc {p['data_vencimento']}, {dias} dc, PU {p['pu']!r}")
        pilares.append({"data_vencimento": p["data_vencimento"], "dias_corridos": dias,
                        "dias_uteis": p["dias_uteis"], "pu": pu, "fator": FATOR_BASE / pu})
    logger.info("Pilares filtrados.", total_pontos=len(pontos), total_pilares=len(pilares))
    return pontos, pilares
```

### `sqs_service.py`

```python
import json
import os

import boto3

from logger_config import logger

TIPO_MENSAGEM = "CURVA"          # identifica a mensagem se a fila for compartilhada com outros fluxos (ex.: preços)
_cliente_cache = {}


def _cliente():
    regiao = os.getenv("AWS_REGION_NAME", "sa-east-1")
    if regiao not in _cliente_cache:
        _cliente_cache[regiao] = boto3.client("sqs", region_name=regiao)
    return _cliente_cache[regiao]


def publicar_mensagem(mensagem):
    """Envia a mensagem para a SQS de curvas, que aciona a Lambda de gravar dados (gatilho SQS).
    Com DynamoDB: mensagem leve (correlation_id + PK/SK). Sem DynamoDB: curva + pilares completos.
    Fila FIFO (URL terminando em .fifo): agrupa por curva e deduplica pela chave do registro.
    Se FILA_CURVAS_URL não estiver configurada (teste local / fila ainda não criada), só registra no log.
    Erro no envio é propagado para quem chamou (a captura marca a curva como ERROR)."""
    url_fila = os.getenv("FILA_CURVAS_URL")
    codigo = mensagem["curva"]["codigo_curva"]
    if not url_fila:
        logger.info("Fila de curvas não configurada: mensagem não enviada.", codigo_curva=codigo)
        return False

    mensagem = {"tipo": TIPO_MENSAGEM, **mensagem}
    parametros = {
        "QueueUrl": url_fila,
        "MessageBody": json.dumps(mensagem, ensure_ascii=False, default=str),
        "MessageAttributes": {
            "tipo": {"DataType": "String", "StringValue": TIPO_MENSAGEM},
            "correlationId": {"DataType": "String", "StringValue": mensagem["correlation_id"]},
            "codigoCurva": {"DataType": "String", "StringValue": str(codigo)},
        },
    }
    if url_fila.endswith(".fifo"):
        parametros["MessageGroupId"] = f"curva-{codigo}"
        chave = f"{mensagem.get('pk') or codigo}|{mensagem.get('sk') or mensagem['correlation_id']}"
        parametros["MessageDeduplicationId"] = chave.replace("#", "-")[:128]

    resposta = _cliente().send_message(**parametros)
    logger.info("Mensagem enviada para a fila de curvas.", codigo_curva=codigo, message_id=resposta.get("MessageId"),
                pk=mensagem.get("pk"), sk=mensagem.get("sk"), total_pilares=len(mensagem.get("pilares") or []))
    return True
```

### `controle_service.py`

```python
"""
Persistência no DynamoDB, conforme o Guia de Implementação v1.0 (seção 7 - Persistência no DynamoDB).
O mesmo arquivo é usado nas duas Lambdas (captura e gravação).

Tabela: murex-curves-capture-{ambiente}   (variável TABLE_NAME)
    PK = CURVE#<curveCode>#<executionDate>        ex.: CURVE#6475#20261202
    SK = EVENT#<data_inclusao do evento>          uma versão por evento (republicação = novo item)

Atributos: curveCode, curveName, curveType, executionDate, status, sourceEvent, rawPayload, payloadHash,
           pillars, conventionPrazo, templateVersion, correlationId, attempts, lastError, createdAt, updatedAt, ttl

Status (guia): RECEIVED -> CAPTURING -> CAPTURED -> QUEUED -> TRANSFORMING -> DELIVERED, ou ERROR.
               DUPLICATE (extra): republicação idêntica (mesmo payloadHash) de uma versão já entregue.

Sem TABLE_NAME a persistência fica desligada e as Lambdas trocam a curva completa pela SQS (modo sem Dynamo).
TABLE_NAME=local grava em arquivo JSON (só teste local; não usar na AWS).
"""
import hashlib
import json
import os
import time
from datetime import datetime, timezone
from decimal import Decimal

from logger_config import logger

RECEIVED, CAPTURING, CAPTURED, QUEUED = "RECEIVED", "CAPTURING", "CAPTURED", "QUEUED"
TRANSFORMING, DELIVERED, ERROR, DUPLICATE = "TRANSFORMING", "DELIVERED", "ERROR", "DUPLICATE"
JA_ENFILEIRADA = (QUEUED, TRANSFORMING, DELIVERED, DUPLICATE)    # evento repetido: não captura de novo
LIMITE_RAW_PAYLOAD = int(os.getenv("RAW_PAYLOAD_MAX_BYTES", "300000"))   # item do DynamoDB tem limite de 400 KB


def habilitado():
    return bool(os.getenv("TABLE_NAME"))


def _local():
    return os.getenv("TABLE_NAME") == "local"


def _agora():
    return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


def chave(codigo_curva, data_execucao, data_inclusao):
    return f"CURVE#{codigo_curva}#{data_execucao}", f"EVENT#{data_inclusao}"


def hash_payload(conteudo):
    """SHA-256 do payload (JSON canônico): diferencia republicação idêntica de uma nova versão da curva."""
    texto = json.dumps(conteudo, sort_keys=True, ensure_ascii=False, separators=(",", ":"), default=str)
    return hashlib.sha256(texto.encode("utf-8")).hexdigest()


def payload_para_item(conteudo):
    """JSON bruto da API como texto, se couber no item. Se não couber, devolve None (guia: decidir S3 após medir)."""
    texto = json.dumps(conteudo, ensure_ascii=False, default=str)
    if len(texto.encode("utf-8")) <= LIMITE_RAW_PAYLOAD:
        return texto
    logger.warning("rawPayload maior que o limite: não guardado no DynamoDB (avaliar S3).",
                   tamanho_bytes=len(texto.encode("utf-8")), limite=LIMITE_RAW_PAYLOAD)
    return None


def _para_dynamo(valor):
    if isinstance(valor, float):
        return Decimal(str(valor))
    if isinstance(valor, dict):
        return {k: _para_dynamo(v) for k, v in valor.items() if v is not None}
    if isinstance(valor, list):
        return [_para_dynamo(v) for v in valor]
    return valor


def _de_dynamo(valor):
    if isinstance(valor, Decimal):
        return int(valor) if valor == valor.to_integral_value() and "." not in str(valor) else float(valor)
    if isinstance(valor, dict):
        return {k: _de_dynamo(v) for k, v in valor.items()}
    if isinstance(valor, list):
        return [_de_dynamo(v) for v in valor]
    return valor


# ------------------------------------------------------------------ backends
_tabela_cache = {}


def _tabela():
    nome = os.getenv("TABLE_NAME")
    if nome not in _tabela_cache:
        import boto3
        _tabela_cache[nome] = boto3.resource("dynamodb", region_name=os.getenv("AWS_REGION_NAME", "sa-east-1")).Table(nome)
    return _tabela_cache[nome]


def _arquivo_local():
    return os.getenv("CONTROLE_LOCAL_ARQUIVO") or os.path.join(os.getcwd(), "controle_local.json")


def _ler_local():
    try:
        with open(_arquivo_local(), encoding="utf-8") as f:
            return json.load(f)
    except (OSError, ValueError):
        return {}


def _salvar_local(dados):
    with open(_arquivo_local(), "w", encoding="utf-8") as f:
        json.dump(dados, f, indent=2, ensure_ascii=False, default=str)


def _nomes_chave():
    return os.getenv("TABLE_PK", "PK"), os.getenv("TABLE_SK", "SK")


# ------------------------------------------------------------------ operações
def obter(pk, sk):
    """Item atual (ou None). Erro de leitura vira None + aviso no log."""
    if not habilitado():
        return None
    nome_pk, nome_sk = _nomes_chave()
    try:
        if _local():
            return _ler_local().get(f"{pk}|{sk}")
        return _de_dynamo(_tabela().get_item(Key={nome_pk: pk, nome_sk: sk}).get("Item"))
    except Exception as e:
        logger.warning("Não foi possível ler o registro no DynamoDB.", pk=pk, sk=sk, erro=repr(e)[:200])
        return None


def atualizar(pk, sk, status, correlation_id, campos=None, erro=None, contar_tentativa=False,
              nao_sobrescrever=(DELIVERED,)):
    """Grava status + campos. createdAt só na criação; attempts soma 1 quando contar_tentativa;
    lastError guarda o último erro. Um item DELIVERED não volta para outro status.
    Falha no DynamoDB nunca derruba a Lambda: devolve False e registra aviso."""
    if not habilitado():
        return False
    nome_pk, nome_sk = _nomes_chave()
    agora = _agora()
    campos = {k: v for k, v in (campos or {}).items() if v is not None}
    try:
        if _local():
            dados = _ler_local()
            item = dados.get(f"{pk}|{sk}") or {nome_pk: pk, nome_sk: sk, "createdAt": agora, "attempts": 0}
            if item.get("status") in nao_sobrescrever and item.get("status") != status:
                logger.info("Status mantido no controle.", pk=pk, sk=sk, atual=item.get("status"), ignorado=status)
                return False
            item.update(campos, status=status, updatedAt=agora, correlationId=correlation_id)
            if contar_tentativa:
                item["attempts"] = int(item.get("attempts") or 0) + 1
            if erro:
                item["lastError"] = str(erro)[:500]
            if os.getenv("TTL_DIAS") and "ttl" not in item:
                item["ttl"] = int(time.time()) + int(os.getenv("TTL_DIAS")) * 86400
            dados[f"{pk}|{sk}"] = item
            _salvar_local(dados)
        else:
            nomes = {"#st": "status", "#up": "updatedAt", "#cr": "createdAt", "#cid": "correlationId"}
            valores = {":st": status, ":agora": agora, ":cid": correlation_id or "-"}
            sets = ["#st = :st", "#up = :agora", "#cr = if_not_exists(#cr, :agora)", "#cid = :cid"]
            if contar_tentativa:
                nomes["#at"] = "attempts"
                valores.update({":zero": 0, ":um": 1})
                sets.append("#at = if_not_exists(#at, :zero) + :um")
            if erro:
                nomes["#le"] = "lastError"
                valores[":le"] = str(erro)[:500]
                sets.append("#le = :le")
            if os.getenv("TTL_DIAS"):
                nomes["#ttl"] = "ttl"
                valores[":ttl"] = int(time.time()) + int(os.getenv("TTL_DIAS")) * 86400
                sets.append("#ttl = if_not_exists(#ttl, :ttl)")
            for i, (k, v) in enumerate(campos.items()):
                nomes[f"#c{i}"], valores[f":c{i}"] = k, _para_dynamo(v)
                sets.append(f"#c{i} = :c{i}")
            parametros = {"Key": {nome_pk: pk, nome_sk: sk}, "UpdateExpression": "SET " + ", ".join(sets),
                          "ExpressionAttributeNames": nomes, "ExpressionAttributeValues": valores}
            if nao_sobrescrever:
                condicoes = []
                for i, s in enumerate(nao_sobrescrever):
                    valores[f":n{i}"] = s
                    condicoes.append(f"#st <> :n{i}")
                parametros["ConditionExpression"] = ("attribute_not_exists(#st) OR #st = :st OR ("
                                                     + " AND ".join(condicoes) + ")")
            try:
                _tabela().update_item(**parametros)
            except Exception as e:
                if "ConditionalCheckFailed" in type(e).__name__ or "ConditionalCheckFailed" in str(e):
                    logger.info("Status mantido no controle.", pk=pk, sk=sk, ignorado=status)
                    return False
                raise
        logger.info("Controle atualizado.", pk=pk, sk=sk, status=status)
        return True
    except Exception as e:
        logger.warning("Não foi possível gravar no DynamoDB (fluxo segue).", pk=pk, sk=sk, status=status,
                       erro=repr(e)[:200])
        return False


def versao_entregue_com_hash(pk, payload_hash, exceto_sk):
    """SK de outra versão da mesma curva/data já DELIVERED com o mesmo payloadHash (republicação idêntica)."""
    if not habilitado():
        return None
    nome_pk, _ = _nomes_chave()
    try:
        if _local():
            itens = [v for k, v in _ler_local().items() if k.startswith(f"{pk}|")]
        else:
            from boto3.dynamodb.conditions import Key
            itens = _de_dynamo(_tabela().query(KeyConditionExpression=Key(nome_pk).eq(pk)).get("Items", []))
        for item in itens:
            sk = item.get(_nomes_chave()[1])
            if sk != exceto_sk and item.get("status") == DELIVERED and item.get("payloadHash") == payload_hash:
                return sk
    except Exception as e:
        logger.warning("Não foi possível consultar versões no DynamoDB.", pk=pk, erro=repr(e)[:200])
    return None
```

### `teste_local.py`

```python
"""
Teste local da captura de curvas, sem AWS.

  python teste_local.py            -> SIMULADO com evento_teste_3_curvas.json (CUD, CUI, ITLUP + 1 fora do escopo)
  python teste_local.py todas      -> SIMULADO com evento_teste_todas_curvas.json (todas as curvas do guia)
  python teste_local.py console    -> SIMULADO com evento_teste_console.json (só a ITLUP)
  python teste_local.py arq.json   -> SIMULADO com outro arquivo de evento desta pasta
      (o modo SIMULADO roda o código inteiro com STS e IM8 de mentira e salva mensagens_sqs.json
       e controle_local.json para a Lambda de gravar dados)
  python teste_local.py rede       -> REDE: só verifica se a máquina alcança o STS e a API de curvas
  python teste_local.py rede URL   -> REDE testando também outra URL base da API de curvas

Instale as bibliotecas com:  pip install -r requirements.txt
Se o pip estiver bloqueado, o teste roda mesmo assim usando substitutos locais.
Nenhum modo usa credencial nem grava na AWS.
"""
import json
from datetime import datetime, timedelta
import os
import socket
import ssl
import sys
import urllib.error
import urllib.request
from types import SimpleNamespace
from unittest.mock import patch

PASTA = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, PASTA)
os.environ.setdefault("LOG_JSON", "false")

# ---------------------------------------------------------------------------------------------
# Substitutos para rodar o TESTE LOCAL numa máquina sem pip (loguru / requests / boto3).
# Só entram se a biblioteca real NÃO estiver instalada. Não fazem parte da Lambda na AWS.
# ---------------------------------------------------------------------------------------------
import sys
import types


def _instalar_substitutos():
    try:
        import loguru  # noqa: F401
    except ImportError:
        class _Logger:
            def _log(self, nivel, mensagem, **campos):
                extras = " ".join(f"{k}={v}" for k, v in campos.items())
                print(f"{nivel:<8} | {mensagem} {extras}".rstrip())

            def info(self, mensagem, *a, **k): self._log("INFO", mensagem, **k)
            def warning(self, mensagem, *a, **k): self._log("WARNING", mensagem, **k)
            def error(self, mensagem, *a, **k): self._log("ERROR", mensagem, **k)
            def exception(self, mensagem, *a, **k): self._log("ERROR", mensagem, **k)
            def debug(self, *a, **k): pass
            def remove(self, *a, **k): pass
            def add(self, *a, **k): pass
            def configure(self, *a, **k): pass

        mod = types.ModuleType("loguru")
        mod.logger = _Logger()
        sys.modules["loguru"] = mod
        print("[aviso] loguru não instalado: usando substituto local.")

    try:
        import requests  # noqa: F401
    except ImportError:
        req = types.ModuleType("requests")
        adapters = types.ModuleType("requests.adapters")

        class Session:
            def mount(self, *a, **k): pass
            def get(self, *a, **k): raise RuntimeError("requests não instalado: chamada real indisponível")

        class HTTPAdapter:
            def __init__(self, *a, **k): pass

        class Retry:
            def __init__(self, *a, **k): pass

        req.Session, adapters.HTTPAdapter, adapters.Retry, req.adapters = Session, HTTPAdapter, Retry, adapters
        sys.modules.update({"requests": req, "requests.adapters": adapters})
        print("[aviso] requests não instalado: usando substituto local.")

    try:
        import boto3  # noqa: F401
    except ImportError:
        boto3_mod = types.ModuleType("boto3")
        sessao = types.ModuleType("boto3.session")
        botocore = types.ModuleType("botocore")
        excecoes = types.ModuleType("botocore.exceptions")

        class _Session:
            def client(self, *a, **k): raise RuntimeError("boto3 não instalado: AWS indisponível")

        class ClientError(Exception):
            pass

        sessao.Session = _Session
        boto3_mod.session = sessao
        boto3_mod.client = lambda *a, **k: (_ for _ in ()).throw(RuntimeError("boto3 não instalado"))
        excecoes.ClientError = ClientError
        botocore.exceptions = excecoes
        sys.modules.update({"boto3": boto3_mod, "boto3.session": sessao,
                            "botocore": botocore, "botocore.exceptions": excecoes})
        print("[aviso] boto3 não instalado: usando substituto local.")


_instalar_substitutos()
# ---------------------------------------------------------------------------------------------

URL_STS = "https://des-sts-int.mbi.cloud.ihf"
URL_CURVAS_PADRAO = "https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf"


# --------------------------------------------------------------------------- modo SIMULADO
# Eventos de teste (python teste_local.py <opção>):
EVENTOS = {
    "3": "evento_teste_3_curvas.json",           # padrão: CUD, CUI, ITLUP + 1 curva fora do escopo
    "console": "evento_teste_console.json",      # só a ITLUP (o mesmo evento usado no console da AWS)
    "todas": "evento_teste_todas_curvas.json",   # todas as curvas do curvas_escopo.py + 1 fora do escopo
}
# Convenção de prazo simulada no cadastro (pelo guia, só estas são DU - 252; as demais, DC - 360).
CURVAS_DU_252 = {"2361", "2368", "2360"}


def modo_simulado(escolha_evento="3"):
    os.environ.setdefault("TABLE_NAME", "local")                    # controle em arquivo (não usa AWS)
    os.environ.setdefault("CONTROLE_LOCAL_ARQUIVO", os.path.join(PASTA, "controle_local.json"))
    os.environ.update(SECRET_MANAGER_NAME="InfraSecretsMX3", AWS_LAMBDA_CLIENT_ID="CHAVE_CLIENT_ID",
                      AWS_LAMBDA_SECRET_ID="CHAVE_SECRET", URLSts=URL_STS, URL_IM8_CURVAS=URL_CURVAS_PADRAO)
    os.environ.pop("FILA_CURVAS_URL", None)
    import im8_curvas_service
    import lambda_function
    import sts_service
    def get_falso(self, sts_token, url, params, curva, nome_chamada):
        print(f"   -> chamaria: GET {url}  params={params}")
        if nome_chamada == "cadastrocurvas":                     # formato da doc 'Consumo cadastro'
            return {"codCurv": int(curva.codigo_curva), "nomCurv": curva.nome_curva, "descCurv": curva.nome_curva,
                    "vigencias": [{"numVersCurv": 1, "indUltiVers": True, "desTipoCurv": "BASE",
                                   "curvaBase": {"vertice": {"codigo": 2, "nome": "PU"},
                                                 "prazo": {"codigo": 2, "nome": "DU - 252" if str(curva.codigo_curva)
                                                           in CURVAS_DU_252 else "DC - 360"}}}]}
        # formato da doc 'Pontos curva pricing' (indicadorVertice 1 = vértice, 0 = interpolado)
        pontos = []
        for dias, taxa, vertice in [(1, 6.0, 1), (15, 6.05, 0), (30, 6.1, 1), (45, 6.11, 0), (90, 6.13, 1),
                                    (135, 6.14, 0), (180, 6.15, 1), (360, 6.25, 1)]:
            vcto = datetime.strptime(curva.data_liberacao, "%Y%m%d") + timedelta(days=dias)
            pontos.append({"dataVencimento": vcto.strftime("%Y-%m-%d"), "qtdDiasCorridos": dias,
                           "qtdDiasUteis": max(1, round(dias * 252 / 365)), "indicadorVertice": vertice,
                           "valorPonto": 100000 / (1 + taxa / 100) ** (dias / 360)})
        return {"success": True, "request": {"codCurva": int(curva.codigo_curva), "nomeCurva": curva.nome_curva,
                                             "dataExec": curva.data_liberacao}, "result": pontos, "errors": None}

    evento_arq = EVENTOS.get(escolha_evento, escolha_evento)
    if not os.path.exists(os.path.join(PASTA, evento_arq)):
        print(f"Evento não encontrado: {evento_arq}. Opções: {', '.join(EVENTOS)} ou o nome de um arquivo .json.")
        return
    with open(os.path.join(PASTA, evento_arq), encoding="utf-8") as f:
        evento = json.load(f)

    print(f"\n=== SIMULADO (evento: {evento_arq}) - STS e IM8 de mentira ===\n")
    credenciais = SimpleNamespace(client_id="client-teste", client_secret="secret-teste")
    with patch.object(lambda_function, "obtain_client_credentials", return_value=credenciais), \
         patch.object(sts_service.StsService, "obtain_sts_token", return_value="token-de-teste"), \
         patch.object(im8_curvas_service.Im8CurvasService, "_get", get_falso):
        resultado = lambda_function.lambda_handler(evento, None)

    print("\n=== RESULTADO (o que a Lambda devolveria) ===")
    print(json.dumps(resultado, indent=2, ensure_ascii=False))

    mensagens = [r["mensagem_sqs"] for r in resultado["resultados"] if r.get("status") == "CAPTURADA"]
    destino = os.path.join(PASTA, "mensagens_sqs.json")
    with open(destino, "w", encoding="utf-8") as f:
        json.dump(mensagens, f, indent=2, ensure_ascii=False)
    print(f"\n{len(mensagens)} mensagem(ns) para a Lambda de gravar dados salvas em: {destino}")
    if os.getenv("TABLE_NAME") == "local":
        print(f"Controle (simulando o DynamoDB) em: {os.environ['CONTROLE_LOCAL_ARQUIVO']}")


# --------------------------------------------------------------------------- modo REDE
def testar_endereco(nome, url):
    print(f"\n{nome}: {url}")
    try:
        with urllib.request.urlopen(urllib.request.Request(url, method="GET"), timeout=10) as r:
            print(f"   ALCANÇOU. Respondeu HTTP {r.status}.")
    except urllib.error.HTTPError as e:
        print(f"   ALCANÇOU. Respondeu HTTP {e.code} (normal sem login: a rede chega lá).")
    except urllib.error.URLError as e:
        motivo = e.reason
        if isinstance(motivo, ssl.SSLCertVerificationError) or "CERTIFICATE_VERIFY_FAILED" in str(motivo):
            print("   ALCANÇOU, mas o Python não confia no certificado do banco.")
        elif isinstance(motivo, socket.gaierror):
            print("   NÃO ALCANÇOU: o nome não foi encontrado (DNS).")
        elif "timed out" in str(motivo):
            print("   NÃO ALCANÇOU: tempo esgotado (bloqueio de rede/firewall).")
        else:
            print(f"   NÃO ALCANÇOU: {type(motivo).__name__}: {motivo}")
    except (socket.timeout, TimeoutError):
        print("   NÃO ALCANÇOU: tempo esgotado (bloqueio de rede/firewall).")
    except Exception as e:
        print(f"   ERRO: {type(e).__name__}: {e}")


def modo_rede(url_curvas):
    print("\n=== TESTE DE REDE (sem login, sem credencial) ===")
    testar_endereco("STS", URL_STS + "/api/oauth/token")
    testar_endereco("API de curvas", url_curvas.rstrip("/") + "/curvas/v1/cadastrocurvas")


if __name__ == "__main__":
    if len(sys.argv) > 1 and sys.argv[1].lower() == "rede":
        modo_rede(sys.argv[2] if len(sys.argv) > 2 else URL_CURVAS_PADRAO)
    else:
        modo_simulado(sys.argv[1] if len(sys.argv) > 1 else "3")
```

### `teste_real.py`

```python
r"""
Teste REAL da captura de curvas, na sua máquina (sem AWS).

Usa o código de verdade da Lambda (sts_service.py, im8_curvas_service.py, pilares_service.py) para:
  1. gerar o token no STS de DEV com o client ID e o secret da aplicação de curvas (lambdacurva);
  2. chamar o cadastrocurvas e o pontoscurvas das curvas escolhidas (Enter/'evento' = TODAS as curvas, rodando a Lambda inteira
     com o evento_teste_todas_curvas.json, como na AWS; '3' = CUD, CUI e ITLUP; 'todas'; ou códigos/nomes);
  3. salvar as respostas reais na pasta 'respostas_reais' (para conferir os nomes dos campos).

Não usa Secrets Manager nem SQS: o client ID e o secret são pedidos na hora e NÃO são salvos.
O token e o secret nunca são impressos.

  python teste_real.py

Se o pip estiver bloqueado, o script usa substitutos locais (urllib) no lugar do requests e do loguru.
A validação de certificado fica DESLIGADA só neste teste local (igual ao Insomnia em dev).
"""
import base64
import getpass
import gzip
import json
import os
import ssl
import sys
import types
import urllib.error
import urllib.parse
import urllib.request
from datetime import date, datetime, timedelta, timezone

PASTA = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, PASTA)
os.environ.setdefault("LOG_JSON", "false")

CLIENT_ID_DEV = "b0dfd2ba-166c-4dde-864d-52fbc654824e"           # aplicação lambdacurva (DEV) - não é secreto
URL_STS_DEV = "https://des-sts-int.mbi.cloud.ihf"
URL_CURVAS_DEV = "https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf"
PASTA_SAIDA = os.path.join(PASTA, "respostas_reais")


# ---------------------------------------------------------------------------------------------
# Substitutos para máquina sem pip. Só entram se a biblioteca real NÃO estiver instalada.
# ---------------------------------------------------------------------------------------------
def _instalar_loguru_substituto():
    try:
        import loguru  # noqa: F401
        return
    except ImportError:
        pass

    class _Logger:
        def _log(self, nivel, mensagem, **campos):
            extras = " ".join(f"{k}={v}" for k, v in campos.items())
            print(f"  {nivel:<7} | {mensagem} {extras}".rstrip())

        def info(self, mensagem, *a, **k): self._log("INFO", mensagem, **k)
        def warning(self, mensagem, *a, **k): self._log("WARNING", mensagem, **k)
        def error(self, mensagem, *a, **k): self._log("ERROR", mensagem, **k)
        def exception(self, mensagem, *a, **k): self._log("ERROR", mensagem, **k)
        def debug(self, *a, **k): pass
        def remove(self, *a, **k): pass
        def add(self, *a, **k): pass
        def configure(self, *a, **k): pass

    mod = types.ModuleType("loguru")
    mod.logger = _Logger()
    sys.modules["loguru"] = mod
    print("[aviso] loguru não instalado: usando substituto local.")


def _instalar_requests_substituto():
    """Implementa o pedaço do requests que o código usa (Session.get), com urllib, sem validar certificado."""
    if os.getenv("TESTE_FORCAR_SUBSTITUTO") != "1":
        try:
            import requests
            import urllib3
            urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
            return
        except ImportError:
            pass

    class Response:
        def __init__(self, status_code, reason, url, content, headers):
            self.status_code, self.reason, self.url = status_code, reason, url
            self.content, self.headers = content, headers

        def json(self):
            return json.loads(self.content.decode("utf-8"))

        @property
        def text(self):
            return self.content.decode("utf-8", errors="replace")

    class Session:
        def __init__(self):
            self.verify = False

        def mount(self, *a, **k):
            pass

        def get(self, url, params=None, headers=None, data=None, verify=None, timeout=30):
            if params:
                url = url + ("&" if "?" in url else "?") + urllib.parse.urlencode(params)
            headers = dict(headers or {})
            corpo = None
            if data is not None:
                corpo = urllib.parse.urlencode(data).encode("utf-8")
                headers.setdefault("Content-Type", "application/x-www-form-urlencoded")
            pedido = urllib.request.Request(url, data=corpo, headers=headers, method="GET")
            contexto = ssl._create_unverified_context()
            try:
                resposta = urllib.request.urlopen(pedido, context=contexto, timeout=timeout)
            except urllib.error.HTTPError as e:
                resposta = e
            conteudo = resposta.read()
            if (resposta.headers.get("Content-Encoding") or "").lower() == "gzip":
                conteudo = gzip.decompress(conteudo)
            return Response(resposta.status, resposta.reason, resposta.geturl(), conteudo, resposta.headers)

    class HTTPAdapter:
        def __init__(self, *a, **k): pass

    class Retry:
        def __init__(self, *a, **k): pass

    req, adapters = types.ModuleType("requests"), types.ModuleType("requests.adapters")
    req.Session, adapters.HTTPAdapter, adapters.Retry, req.adapters = Session, HTTPAdapter, Retry, adapters
    sys.modules.update({"requests": req, "requests.adapters": adapters})
    print("[aviso] requests não instalado: usando substituto local (urllib).")


_instalar_loguru_substituto()
_instalar_requests_substituto()

from credentials_model import CredentialsModel          # noqa: E402
from curva_event_model import CurvaEventModel           # noqa: E402
from curvas_escopo import CURVAS_PADRAO                 # noqa: E402
from http_request_error import HttpRequestError         # noqa: E402
from im8_curvas_service import Im8CurvasService         # noqa: E402
from pilares_service import filtrar_pilares             # noqa: E402
from sts_service import StsService                      # noqa: E402

DICAS = {
    401: "token recusado: confira o client ID / secret.",
    403: "sem permissão na API de curvas: a liberação (RITM) ainda não chegou nesse client ID.",
    404: "sem dados para essa curva/data: tente outra data.",
}


def _perguntar(texto, padrao=""):
    resposta = input(f"{texto}" + (f" [{padrao}]" if padrao else "") + ": ").strip()
    return resposta or padrao


def _ultimo_dia_util():
    dia = date.today() - timedelta(days=1)
    while dia.weekday() >= 5:
        dia -= timedelta(days=1)
    return dia.strftime("%Y%m%d")


def _resumo_token(token):
    """Lê só o 'scope' e a validade de dentro do token, sem imprimir o token."""
    try:
        parte = token.split(".")[1]
        dados = json.loads(base64.urlsafe_b64decode(parte + "=" * (-len(parte) % 4)))
        return dados.get("scope"), dados.get("exp")
    except Exception:
        return None, None


def _salvar(nome, conteudo):
    os.makedirs(PASTA_SAIDA, exist_ok=True)
    caminho = os.path.join(PASTA_SAIDA, nome)
    with open(caminho, "w", encoding="utf-8") as f:
        json.dump(conteudo, f, ensure_ascii=False, indent=2)
    return caminho


def rodar_lambda_com_evento(arquivo, client_id, secret, data_execucao):
    """Roda o lambda_handler DE VERDADE (filtro de escopo, cadastro, pontos, pilares, controle) com um arquivo de
    evento, contra a API real de DEV. Só troca: credencial (digitada, em vez do Secrets Manager), certificado
    (desligado, só local), DynamoDB (arquivo respostas_reais/controle_local.json) e SQS (não envia)."""
    from unittest.mock import patch
    import lambda_function

    caminho = arquivo if os.path.isabs(arquivo) else os.path.join(PASTA, arquivo)
    if not os.path.exists(caminho):
        print(f"Arquivo de evento não encontrado: {caminho}")
        return
    with open(caminho, encoding="utf-8") as f:
        evento = json.load(f)
    agora = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    for e in evento:                                   # mesma data para todas as curvas; nova versão a cada execução
        e["payload"]["value"].update(data_liberacao=data_execucao, data_inclusao=agora)

    os.makedirs(PASTA_SAIDA, exist_ok=True)
    os.environ["TABLE_NAME"] = "local"
    os.environ["CONTROLE_LOCAL_ARQUIVO"] = os.path.join(PASTA_SAIDA, "controle_local.json")
    os.environ.pop("FILA_CURVAS_URL", None)

    class StsLocal(StsService):
        def __init__(self, *a, **k):
            super().__init__(*a, **k)
            self.certificate_path = False              # só neste teste local

    class Im8Local(Im8CurvasService):
        def __init__(self, *a, **k):
            super().__init__(*a, **k)
            self.certificate_path = False

        def _get(self, sts_token, url, params, curva, nome_chamada):
            conteudo = super()._get(sts_token, url, params, curva, nome_chamada)
            sufixo = "cadastro" if nome_chamada == "cadastrocurvas" else f"pontos_{curva.data_liberacao}"
            _salvar(f"{curva.nome_curva}_{sufixo}.json", conteudo)
            return conteudo

    credencial = CredentialsModel(client_id=client_id, client_secret=secret)
    print(f"\n[Lambda] {len(evento)} evento(s) de {os.path.basename(caminho)}, data {data_execucao} ...")
    with patch.object(lambda_function, "obtain_client_credentials", return_value=credencial), \
         patch.object(lambda_function, "StsService", StsLocal), \
         patch.object(lambda_function, "Im8CurvasService", Im8Local):
        resultado = lambda_function.lambda_handler(evento, None)

    print("\n" + "=" * 100)
    print(f"{'Curva':<22}{'Status':<11}{'Tipo':<7}{'Prazo':<10}{'Pontos':<8}{'Pilares':<8}Erro")
    contagem, mensagens = {}, []
    for r in resultado["resultados"]:
        st = r.get("status")
        contagem[st] = contagem.get(st, 0) + 1
        nome = r.get("nome_curva") or r.get("pk") or r.get("codigo_curva") or "-"
        print(f"{str(nome)[:21]:<22}{st:<11}{str(r.get('tipo_curva') or '-'):<7}{str(r.get('convencao_prazo') or '-'):<10}"
              f"{str(r.get('total_pontos', '-')):<8}{str(r.get('total_pilares', '-')):<8}{str(r.get('erro') or '')[:45]}")
        if st == "CAPTURADA" and r.get("mensagem_sqs"):
            mensagens.append(r["mensagem_sqs"])
    print("=" * 100)
    print("Resumo:", ", ".join(f"{k}: {v}" for k, v in contagem.items()))
    print(f"Respostas da API e controle (simulando o DynamoDB) em: {PASTA_SAIDA}")
    if mensagens:
        arq_msg = _salvar("mensagens_sqs_real.json", mensagens)
        config = {m["curva"]["codigo_curva"]: {"nome_curva": m["curva"]["nome_curva"],
                  "currency": m["curva"]["nome_curva"][:3], "type": "TESTE",
                  "generator": f"TESTE {m['curva']['nome_curva']}"} for m in mensagens}
        arq_cfg = _salvar("curvas_murex_teste.json", {"_comentario": "SÓ PARA TESTE: currency/type/generator "
                          "provisórios. Não usar em produção.", **config})
        print(f"\nMensagens para a Lambda de gravação: {arq_msg}")
        print("Para gerar o XML (configuração Murex provisória), na pasta gravardadosmurex (PowerShell):")
        print(f'  $env:CURVAS_MUREX_CONFIG="{arq_cfg}"')
        print(f"  python teste_local.py {arq_msg}")
    else:
        print("\nNenhuma curva capturada com pontos nessa data: não há mensagens para a gravação.")


def main():
    print("=" * 78)
    print("TESTE REAL — captura de curvas (STS + API de curvas de DEV)")
    print("=" * 78)
    client_id = _perguntar("Client ID", CLIENT_ID_DEV)
    secret = getpass.getpass("Client secret de DEV (não aparece ao digitar/colar): ").strip()
    if not secret:
        print("Secret vazio: encerrando.")
        return
    data_execucao = _perguntar("Data de execução (yyyymmdd)", _ultimo_dia_util())
    apigw = _perguntar("x-apigw-api-id (Enter = não enviar)", "")
    print("\nQuais curvas capturar?")
    print("  Enter / evento -> TODAS as curvas do guia, rodando a Lambda com o evento_teste_todas_curvas.json")
    print("  todas          -> todas as curvas do guia, chamada a chamada (sem rodar a Lambda)")
    print("  3              -> só CUD, CUI e ITLUP")
    print("  6475,BRL_BRm0  -> códigos ou nomes separados por vírgula | arquivo.json -> outro arquivo de evento")
    escolha = _perguntar("Curvas", "evento")
    if escolha.strip() == "3":
        escolha = "6464,6453,6475"
    if escolha.strip().lower() == "evento" or escolha.strip().lower().endswith(".json"):
        arquivo = "evento_teste_todas_curvas.json" if escolha.strip().lower() == "evento" else escolha.strip()
        os.environ["URLSts"] = os.getenv("URLSts") or URL_STS_DEV
        os.environ["URL_IM8_CURVAS"] = os.getenv("URL_IM8_CURVAS") or URL_CURVAS_DEV
        if apigw:
            os.environ["X_APIGW_API_ID"] = apigw
        else:
            os.environ.pop("X_APIGW_API_ID", None)
        rodar_lambda_com_evento(arquivo, client_id, secret, data_execucao)
        return
    if escolha.strip().lower() == "todas":
        selecionadas = dict(CURVAS_PADRAO)
    else:
        selecionadas = {}
        for item in [c.strip() for c in escolha.replace(";", ",").split(",") if c.strip()]:
            if item.isdigit():
                if item not in CURVAS_PADRAO:
                    print(f"Código fora do escopo (curvas_escopo.py): {item}. Informe o NOME da curva.")
                    return
                selecionadas[item] = CURVAS_PADRAO[item]
            else:                                   # curva pelo nome (pode ser de fora do escopo, só para teste)
                codigo = next((c for c, n in CURVAS_PADRAO.items() if n == item), f"teste-{item}")
                selecionadas[codigo] = item

    os.environ["URLSts"] = os.getenv("URLSts") or URL_STS_DEV
    os.environ["URL_IM8_CURVAS"] = os.getenv("URL_IM8_CURVAS") or URL_CURVAS_DEV
    if apigw:
        os.environ["X_APIGW_API_ID"] = apigw
    else:
        os.environ.pop("X_APIGW_API_ID", None)

    # 1) Token
    print("\n[1] Token no STS ...")
    try:
        sts = StsService()
        sts.certificate_path = False          # só neste teste local: não valida o certificado (igual ao Insomnia)
        token = sts.obtain_sts_token(CredentialsModel(client_id=client_id, client_secret=secret))
    except HttpRequestError as e:
        print(f"    FALHOU: HTTP {e.status_code} ({e.message}). Confira o client ID e o secret.")
        return
    except Exception as e:
        print(f"    FALHOU: {type(e).__name__}: {e}")
        return
    scope, exp = _resumo_token(token)
    validade = datetime.fromtimestamp(exp, tz=timezone.utc).strftime("%H:%M:%S UTC") if exp else "?"
    print(f"    OK: token gerado (válido até {validade}). scope: {scope}")

    # 2) Cadastro + pontos de cada curva, guardando as respostas cruas
    respostas = {}
    _get_original = Im8CurvasService._get

    def _get_guardando(self, sts_token, url, params, curva, nome_chamada):
        conteudo = _get_original(self, sts_token, url, params, curva, nome_chamada)
        respostas[(curva.nome_curva, nome_chamada)] = conteudo
        return conteudo
    Im8CurvasService._get = _get_guardando

    correlation_id = f"teste-real-{datetime.now():%Y%m%d%H%M%S}"
    servico = Im8CurvasService(correlation_id, client_id)
    servico.certificate_path = False          # só neste teste local
    resultado, mensagens = [], []
    for codigo, nome in selecionadas.items():
        print(f"\n[2] {nome} ({codigo}) ...")
        curva = CurvaEventModel(codigo_curva=codigo, nome_curva=nome, tipo_curva=None,
                                data_liberacao=data_execucao, data_inclusao=datetime.now(timezone.utc).isoformat())
        linha = {"curva": nome, "cadastro": "-", "tipo": "-", "pontos": "-", "pilares": "-"}
        try:
            curva.tipo_curva, curva.convencao_prazo = servico.obter_cadastro(token, curva)
            linha.update(cadastro="200", tipo=curva.tipo_curva)
            print(f"    cadastro OK: tipo {curva.tipo_curva}, prazo '{curva.convencao_prazo}' -> "
                  f"{_salvar(f'{nome}_cadastro.json', respostas.get((nome, 'cadastrocurvas')))}")

            resposta, url = servico.obter_pontos(token, curva)
            _salvar(f"{nome}_pontos_{data_execucao}.json", resposta)
            pontos, pilares = filtrar_pilares(resposta)
            linha.update(pontos=str(len(pontos)), pilares=str(len(pilares)))
            print(f"    pontos OK: {len(pontos)} pontos, {len(pilares)} pilares (vértices) -> respostas_reais")
            for p in pilares[:3]:
                print(f"      ex.: venc {p['data_vencimento']}  {p['dias_corridos']} dc  PU {p['pu']}  fator {p['fator']:.8f}")
            if pilares:                             # mensagem completa (formato sem DynamoDB) para testar a gravação
                mensagens.append({"tipo": "CURVA", "correlation_id": correlation_id, "curva": curva.to_dict(),
                                  "pilares": pilares})
        except HttpRequestError as e:
            etapa = "cadastro" if linha["cadastro"] == "-" else "pontos"
            linha[etapa] = str(e.status_code)
            print(f"    {etapa} FALHOU: HTTP {e.status_code}. {DICAS.get(e.status_code, '')}")
            for chave, valor in (getattr(e, "detalhe", None) or {}).items():
                if valor:
                    print(f"      {chave}: {valor}")
        except ValueError as e:
            if linha["cadastro"] == "-":                       # erro ao ler o cadastro
                linha["cadastro"] = "200*"
                _salvar(f"{nome}_cadastro.json", respostas.get((nome, "cadastrocurvas")))
                print(f"    cadastro respondeu, mas: {e}. Resposta salva em respostas_reais.")
            else:                                              # cadastro ok, pontos sem dados (success=false)
                linha["pontos"] = "vazio"
                print(f"    pontos sem dados: {e}")
                print("      -> a API respondeu, mas não há pontos para essa data. Rode de novo com outra data.")
        except Exception as e:
            print(f"    ERRO: {type(e).__name__}: {e}")
        resultado.append(linha)

    print("\n" + "=" * 78)
    print(f"{'Curva':<18}{'Cadastro':<10}{'Tipo':<11}{'Pontos':<8}{'Pilares':<8}")
    for r in resultado:
        print(f"{r['curva']:<18}{r['cadastro']:<10}{r['tipo']:<11}{r['pontos']:<8}{r['pilares']:<8}")
    print("=" * 78)
    if os.path.isdir(PASTA_SAIDA):
        print(f"Respostas salvas em: {PASTA_SAIDA}")
    if mensagens:
        arq_msg = _salvar("mensagens_sqs_real.json", mensagens)
        config = {m["curva"]["codigo_curva"]: {"nome_curva": m["curva"]["nome_curva"],
                  "currency": m["curva"]["nome_curva"][:3], "type": "TESTE", "generator": f"TESTE {m['curva']['nome_curva']}"}
                  for m in mensagens}
        arq_cfg = _salvar("curvas_murex_teste.json", {"_comentario": "SÓ PARA TESTE: currency/type/generator provisórios. "
                          "Não usar em produção.", **config})
        print(f"\nMensagens com dado real para a Lambda de gravação: {arq_msg}")
        print("Para gerar o XML com esse dado (configuração Murex provisória, só para teste), na pasta gravardadosmurex (PowerShell):")
        print(f'  $env:CURVAS_MUREX_CONFIG="{arq_cfg}"')
        print(f"  python teste_local.py {arq_msg}")


if __name__ == "__main__":
    main()
```

### `diagnostico_pontos.py`

```python
r"""
Diagnóstico: por que a API de pontos responde "Curva não existe ou não possui pontos para o dia solicitado"?

Testa várias combinações de uma vez, contra a API REAL de DEV (rodar na VDI):
  - curvas: CUD, CUI, ITLUP + duas de controle (BRL_KLm0_RM01 e BRL_BRm0, a do exemplo da documentação)
  - datas: os últimos N dias úteis + datas de 2024 (o cadastro de DEV foi atualizado em 20/09/2024 e o
    exemplo da documentação usa 11/11/2024)
  - com e sem filtro_vertices=true
  - formato da data yyyymmdd e yyyy-mm-dd
  - endpoints de apoio: statuspontos e verticecurvas

  python diagnostico_pontos.py          (Enter nas curvas = 5 de referência; 'todas' = todas as do guia)

Só usa a biblioteca padrão do Python (não precisa de pip). Pede o client secret na hora e não salva.
Não imprime token nem secret. Validação de certificado desligada só neste teste local (igual ao Insomnia).
As respostas com dados ficam em respostas_reais/diagnostico_*.json.
"""
import base64
import getpass
import gzip
import json
import os
import ssl
import time
import urllib.error
import urllib.parse
import urllib.request
import uuid
from datetime import date, timedelta

PASTA = os.path.dirname(os.path.abspath(__file__))
SAIDA = os.path.join(PASTA, "respostas_reais")
URL_STS = os.getenv("URLSts", "https://des-sts-int.mbi.cloud.ihf").rstrip("/") + "/api/oauth/token"
URL_CURVAS = os.getenv("URL_IM8_CURVAS", "https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf").rstrip("/") + "/curvas/v1"
CLIENT_ID_DEV = "b0dfd2ba-166c-4dde-864d-52fbc654824e"
CURVAS = ["ITLUP_KLm0_RM01", "CUD_KLm0_RM01", "CUI_KLm0_RM01", "BRL_KLm0_RM01", "BRL_BRm0"]
DATAS_2024 = ["20241111", "20241001", "20240920", "20240919", "20240102"]
CTX = ssl._create_unverified_context()


class Sessao:
    def __init__(self, client_id, secret):
        self.client_id, self.secret = client_id, secret
        self.token, self.expira = None, 0

    def _novo_token(self):
        corpo = urllib.parse.urlencode({"grant_type": "client_credentials", "client_id": self.client_id,
                                        "client_secret": self.secret}).encode()
        pedido = urllib.request.Request(URL_STS, data=corpo, method="POST",
                                        headers={"Content-Type": "application/x-www-form-urlencoded"})
        with urllib.request.urlopen(pedido, context=CTX, timeout=20) as r:
            bruto = r.read()
            if (r.headers.get("Content-Encoding") or "").lower() == "gzip":
                bruto = gzip.decompress(bruto)
            dados = json.loads(bruto.decode())
        self.token = dados["access_token"]
        self.expira = time.time() + int(dados.get("expires_in", 300)) - 30
        parte = self.token.split(".")[1]
        scope = json.loads(base64.urlsafe_b64decode(parte + "=" * (-len(parte) % 4))).get("scope")
        return scope

    def get(self, caminho, params):
        if time.time() > self.expira:
            self._novo_token()
        url = f"{URL_CURVAS}/{caminho}" + ("?" + urllib.parse.urlencode(params) if params else "")
        pedido = urllib.request.Request(url, headers={
            "Authorization": "Bearer " + self.token, "x-itau-apikey": self.client_id,
            "x-itau-correlationID": str(uuid.uuid4()), "Accept-Encoding": "gzip"})
        try:
            resposta = urllib.request.urlopen(pedido, context=CTX, timeout=30)
        except urllib.error.HTTPError as e:
            resposta = e
        conteudo = resposta.read()
        if (resposta.headers.get("Content-Encoding") or "").lower() == "gzip":
            conteudo = gzip.decompress(conteudo)
        texto = conteudo.decode("utf-8", errors="replace")
        try:
            corpo = json.loads(texto)
        except ValueError:
            corpo = texto
        return resposta.status, corpo, url


def dias_uteis(n):
    dia, saida = date.today(), []
    while len(saida) < n:
        dia -= timedelta(days=1)
        if dia.weekday() < 5:
            saida.append(dia.strftime("%Y%m%d"))
    return saida


def resumo(status, corpo):
    if status != 200:
        return f"HTTP {status}", str(corpo)[:70]
    if isinstance(corpo, dict) and "success" in corpo:
        if corpo.get("success"):
            pontos = corpo.get("result") or []
            vert = sum(1 for p in pontos if isinstance(p, dict) and int(p.get("indicadorVertice") or 0) == 1)
            return "COM DADOS", f"{len(pontos)} pontos ({vert} vértices)"
        return "sem dados", "; ".join(map(str, corpo.get("errors") or []))[:70]
    return "200", str(corpo)[:70]


def salvar(nome, corpo):
    os.makedirs(SAIDA, exist_ok=True)
    caminho = os.path.join(SAIDA, nome)
    with open(caminho, "w", encoding="utf-8") as f:
        json.dump(corpo, f, ensure_ascii=False, indent=2)
    return caminho


def main():
    print("=" * 96)
    print("DIAGNÓSTICO DA API DE PONTOS (DEV)")
    print("=" * 96)
    client_id = input(f"Client ID [{CLIENT_ID_DEV}]: ").strip() or CLIENT_ID_DEV
    secret = getpass.getpass("Client secret de DEV (não aparece ao digitar/colar): ").strip()
    escolha = input("Curvas: Enter = 5 de referência | 'todas' = todas do guia (curvas_escopo.py) + BRL_BRm0 | "
                    "ou nomes separados por vírgula: ").strip()
    if escolha.lower() == "todas":
        from curvas_escopo import CURVAS_PADRAO
        curvas = list(CURVAS_PADRAO.values()) + ["BRL_BRm0"]
        padrao_dias = "5"                         # 39 curvas: menos datas por curva para não demorar
    elif escolha:
        curvas = [c.strip() for c in escolha.split(",") if c.strip()]
        padrao_dias = "10"
    else:
        curvas, padrao_dias = list(CURVAS), "10"
    n = int(input(f"Quantos dias úteis para trás testar [{padrao_dias}]: ").strip() or padrao_dias)
    print(f"\n{len(curvas)} curva(s) x até {n + len(DATAS_2024)} data(s). Pode levar alguns minutos.")
    datas = dias_uteis(n) + DATAS_2024

    s = Sessao(client_id, secret)
    try:
        scope = s._novo_token()
    except Exception as e:
        print(f"\nFalha ao gerar o token: {e}")
        return
    print(f"\nToken OK. scope: {scope}\n")

    achados = {}
    print(f"{'Curva':<18}{'Data':<10}{'Filtro':<8}{'Resultado':<12}Detalhe")
    print("-" * 96)
    for curva in curvas:
        for d in datas:
            status, corpo, url = s.get(f"pontoscurvas/{urllib.parse.quote(curva, safe='')}", {"data_execucao": d})
            r, det = resumo(status, corpo)
            if r != "sem dados":
                print(f"{curva:<18}{d:<10}{'não':<8}{r:<12}{det}")
            if r == "COM DADOS":
                achados.setdefault(curva, d)
                salvar(f"diagnostico_{curva}_{d}.json", corpo)
                st2, c2, _ = s.get(f"pontoscurvas/{urllib.parse.quote(curva, safe='')}",
                                   {"data_execucao": d, "filtro_vertices": "true"})
                r2, det2 = resumo(st2, c2)
                print(f"{curva:<18}{d:<10}{'sim':<8}{r2:<12}{det2}")
                break                                            # achou a data mais recente: próxima curva
            if status in (401, 403):
                print("  -> sem permissão: o problema é acesso, não dado. Parando esta curva.")
                break
        else:
            print(f"{curva:<18}{'—':<10}{'não':<8}{'sem dados':<12}nenhuma das {len(datas)} datas testadas tem pontos")

    print("\n--- Formato da data (ITLUP, primeira data testada) ---")
    for d in (datas[0], f"{datas[0][:4]}-{datas[0][4:6]}-{datas[0][6:]}"):
        status, corpo, url = s.get("pontoscurvas/ITLUP_KLm0_RM01", {"data_execucao": d})
        print(f"  data_execucao={d:<12} -> {' | '.join(resumo(status, corpo))}")

    print("\n--- Endpoints de apoio (status e vértices) ---")
    for caminho, params in [("statuspontos/ITLUP_KLm0_RM01", {}),
                            ("statuspontos/ITLUP_KLm0_RM01", {"data_execucao": datas[0]}),
                            ("verticecurvas/ITLUP_KLm0_RM01", {}),
                            ("verticecurvas/ITLUP_KLm0_RM01", {"data_execucao": datas[0]})]:
        status, corpo, url = s.get(caminho, params)
        nome = caminho.replace("/", "_") + ("_" + params["data_execucao"] if params else "")
        if status == 200:
            salvar(f"diagnostico_{nome}.json", corpo)
        print(f"  {caminho} {params or ''} -> HTTP {status}: {str(corpo)[:110]}")

    print("\n--- Resumo por curva ---")
    for c in curvas:
        print(f"  {c:<22}{'TEM pontos em ' + achados[c] if c in achados else 'sem pontos em DEV nas datas testadas'}")
    salvar("diagnostico_resumo.json", {c: achados.get(c) for c in curvas})

    print("\n" + "=" * 96)
    print("CONCLUSÃO")
    if not achados:
        print("Nenhuma curva teve pontos em nenhuma data testada, nem a do exemplo da documentação (BRL_BRm0).")
        print("-> Provável: DEV sem carga de pontos (ou sem pontos para esta aplicação). Perguntar ao time de curvas.")
    else:
        for c, d in achados.items():
            print(f"  {c}: tem pontos em {d}  (resposta salva em respostas_reais)")
        faltam = [c for c in curvas if c not in achados]
        if faltam:
            print(f"  Sem pontos em nenhuma data: {', '.join(faltam)}")
        print("-> A API e o acesso funcionam; o que falta é dado dessas curvas/datas em DEV.")
        print("   Rode o teste_real.py com uma data acima para validar o código com dado real.")
    print("Me mande esta tela e os arquivos respostas_reais/diagnostico_*.json.")


if __name__ == "__main__":
    main()
```

### `teste_sqs.py`

```python
r"""
Teste da SQS de curvas com a FILA DE VERDADE (AWS dev), rodando as duas Lambdas na sua máquina:

  1. publica as mensagens da captura na fila, com o sqs_service.py da Lambda de captura
  2. lê as mensagens da fila (como o gatilho SQS faria)
  3. passa para o lambda_handler da Lambda de gravação (pasta ..\gravardadosmurex) no formato do gatilho
  4. apaga da fila só as mensagens que deram certo (igual ao ReportBatchItemFailures);
     as com erro ficam na fila e, depois de 3 tentativas, vão para a DLQ
  5. (opcional) repete as com erro na hora, sem esperar os 600 s, para ver a mensagem chegar na DLQ

  python teste_sqs.py

Antes de rodar:
  - a fila precisa existir (criada pelo console ou pela esteira) e você precisa da URL dela;
  - credenciais temporárias da AWS no terminal: no portal de acesso da AWS, conta dev, "Chaves de acesso"
    -> "Opção 1: definir variáveis de ambiente" -> aba PowerShell -> copiar e colar no terminal do VS Code
    (vale algumas horas; não salve essas chaves em arquivo nem mande em chat);
  - boto3 instalado (pip install boto3).

Mensagens usadas (a primeira que existir):
  respostas_reais\mensagens_sqs_real.json   (teste_real.py: dado real, ex.: BRL_BRm0)
  mensagens_sqs.json                        (teste_local.py: dado simulado)
"""
import json
import os
import subprocess
import sys

PASTA = os.path.dirname(os.path.abspath(__file__))
PASTA_GRAVACAO = os.path.join(os.path.dirname(PASTA), "gravardadosmurex")
SAIDA = os.path.join(PASTA, "respostas_reais")
REGIAO = os.getenv("AWS_REGION_NAME", "sa-east-1")
FILA_PADRAO = "https://sqs.sa-east-1.amazonaws.com/338890946726/murex-curves-queue-dev"
sys.path.insert(0, PASTA)
os.environ.setdefault("LOG_JSON", "false")


def _perguntar(texto, padrao=""):
    resposta = input(f"{texto}" + (f" [{padrao}]" if padrao else "") + ": ").strip()
    return resposta or padrao


def _arquivo_mensagens():
    for caminho in (os.path.join(SAIDA, "mensagens_sqs_real.json"), os.path.join(PASTA, "mensagens_sqs.json")):
        if os.path.exists(caminho):
            return caminho
    return None


def main():
    print("=" * 90)
    print("TESTE DA SQS DE CURVAS (fila real na AWS + Lambdas locais)")
    print("=" * 90)
    try:
        import boto3
    except ImportError:
        print("boto3 não está instalado: rode  pip install boto3  (ou faça o teste pelo console da AWS).")
        return

    try:
        identidade = boto3.client("sts", region_name=REGIAO).get_caller_identity()
        print(f"Credencial AWS OK: conta {identidade['Account']}")
    except Exception as e:
        print(f"Sem credencial AWS válida no terminal ({type(e).__name__}).")
        print("Cole as variáveis de ambiente do portal de acesso da AWS (aba PowerShell) e rode de novo.")
        return

    url_fila = _perguntar("URL da fila", os.getenv("FILA_CURVAS_URL") or FILA_PADRAO)
    arq = _perguntar("Arquivo de mensagens", _arquivo_mensagens() or "")
    if not arq or not os.path.exists(arq):
        print("Nenhum arquivo de mensagens. Rode antes o teste_real.py (ex.: curva BRL_BRm0) ou o teste_local.py.")
        return
    with open(arq, encoding="utf-8") as f:
        mensagens = json.load(f)
    leves = any(m.get("pk") for m in mensagens)
    print(f"{len(mensagens)} mensagem(ns) de {arq} ({'com chaves do DynamoDB' if leves else 'completas'})")

    sqs = boto3.client("sqs", region_name=REGIAO)
    try:
        atributos = sqs.get_queue_attributes(QueueUrl=url_fila, AttributeNames=["All"])["Attributes"]
    except Exception as e:
        print(f"Não consegui acessar a fila: {type(e).__name__}: {e}")
        return
    print(f"Fila OK: visibilidade {atributos.get('VisibilityTimeout')} s, "
          f"DLQ: {json.loads(atributos['RedrivePolicy'])['deadLetterTargetArn'].split(':')[-1] if 'RedrivePolicy' in atributos else 'não configurada'}")

    # 1) publicar com o código da Lambda de captura
    os.environ["FILA_CURVAS_URL"] = url_fila
    os.environ["AWS_REGION_NAME"] = REGIAO
    from sqs_service import publicar_mensagem
    for m in mensagens:
        publicar_mensagem(m)
    print(f"\n[1] {len(mensagens)} mensagem(ns) publicada(s) na fila pelo sqs_service.py")

    # 2) ler da fila (como o gatilho SQS)
    recebidas, tentativas = [], 0
    while len(recebidas) < len(mensagens) and tentativas < 5:
        tentativas += 1
        lote = sqs.receive_message(QueueUrl=url_fila, MaxNumberOfMessages=10, WaitTimeSeconds=5,
                                   AttributeNames=["All"], MessageAttributeNames=["All"]).get("Messages", [])
        recebidas += lote
    print(f"[2] {len(recebidas)} mensagem(ns) lida(s) da fila")
    if not recebidas:
        print("Nenhuma mensagem voltou. Confira a URL e se a fila não tem outro consumidor (gatilho) ligado.")
        return
    for m in recebidas[:3]:
        attrs = {k: v.get("StringValue") for k, v in (m.get("MessageAttributes") or {}).items()}
        print(f"    id {m['MessageId'][:8]}...  tentativa {m['Attributes'].get('ApproximateReceiveCount')}  atributos {attrs}")

    falhas = _gravar_e_apagar(sqs, url_fila, recebidas, arq, leves)
    if falhas is None:
        return

    # 5) opcional: repetir as que falharam na hora (sem esperar a visibilidade) até caírem na DLQ
    max_tentativas = int(json.loads(atributos["RedrivePolicy"])["maxReceiveCount"]) if "RedrivePolicy" in atributos else 0
    if falhas and max_tentativas and _perguntar(
            f"\nRepetir as {len(falhas)} com erro agora até irem para a DLQ ({max_tentativas} tentativas)? s/N", "N").lower() == "s":
        pendentes = [m for m in recebidas if m["MessageId"] in falhas]
        for rodada in range(2, max_tentativas + 2):
            for m in pendentes:                         # volta a ficar visível já (no gatilho real: após 600 s)
                sqs.change_message_visibility(QueueUrl=url_fila, ReceiptHandle=m["ReceiptHandle"], VisibilityTimeout=0)
            novas = []
            for _ in range(3):
                novas += sqs.receive_message(QueueUrl=url_fila, MaxNumberOfMessages=10, WaitTimeSeconds=2,
                                             AttributeNames=["All"], MessageAttributeNames=["All"]).get("Messages", [])
                if len(novas) >= len(pendentes):
                    break
            if not novas:
                print(f"\nTentativa {rodada}: a fila não devolveu as mensagens -> foram para a DLQ.")
                break
            print(f"\nTentativa {rodada}: {len(novas)} mensagem(ns) recebida(s) de novo")
            falhas_rodada = _gravar_e_apagar(sqs, url_fila, novas, arq, leves)
            pendentes = [m for m in novas if m["MessageId"] in (falhas_rodada or set())]
            if not pendentes:
                break

    _mostrar_contagem(sqs, url_fila, atributos)
    print(f"\nXMLs em: {os.path.join(PASTA_GRAVACAO, 'saida')}")


def _mostrar_contagem(sqs, url_fila, atributos):
    def contar(url):
        a = sqs.get_queue_attributes(QueueUrl=url, AttributeNames=[
            "ApproximateNumberOfMessages", "ApproximateNumberOfMessagesNotVisible"])["Attributes"]
        return int(a["ApproximateNumberOfMessages"]), int(a["ApproximateNumberOfMessagesNotVisible"])
    visiveis, em_uso = contar(url_fila)
    print(f"\nFila principal: {visiveis} disponível(is), {em_uso} aguardando nova tentativa (invisível)")
    if "RedrivePolicy" in atributos:
        nome_dlq = json.loads(atributos["RedrivePolicy"])["deadLetterTargetArn"].split(":")[-1]
        try:
            url_dlq = sqs.get_queue_url(QueueName=nome_dlq)["QueueUrl"]
            v, i = contar(url_dlq)
            print(f"DLQ {nome_dlq}: {v + i} mensagem(ns)  (console: SQS > {nome_dlq} > Enviar e receber mensagens > Pesquisar mensagens)")
        except Exception as e:
            print(f"DLQ {nome_dlq}: não consegui ler ({type(e).__name__})")


def _gravar_e_apagar(sqs, url_fila, recebidas, arq, leves):
    """Passa as mensagens para a Lambda de gravação (formato do gatilho) e apaga só as que deram certo."""
    # 3) gravação: mesmo formato do evento do gatilho SQS
    evento = {"Records": [{"messageId": m["MessageId"], "receiptHandle": m["ReceiptHandle"], "body": m["Body"],
                           "attributes": m.get("Attributes", {}), "eventSource": "aws:sqs"} for m in recebidas]}
    os.makedirs(SAIDA, exist_ok=True)
    arq_evento = os.path.join(SAIDA, "evento_sqs_recebido.json")
    with open(arq_evento, "w", encoding="utf-8") as f:
        json.dump(evento, f, ensure_ascii=False, indent=2)

    ambiente = dict(os.environ, LOG_JSON="false", DESTINO="local")
    ambiente.pop("FILA_CURVAS_URL", None)
    if leves:
        ambiente["TABLE_NAME"] = "local"
        ambiente["CONTROLE_LOCAL_ARQUIVO"] = os.path.join(os.path.dirname(os.path.abspath(arq)), "controle_local.json")
    else:
        ambiente.pop("TABLE_NAME", None)
    config_teste = os.path.join(SAIDA, "curvas_murex_teste.json")
    if os.path.exists(config_teste) and arq.startswith(SAIDA):
        ambiente["CURVAS_MUREX_CONFIG"] = config_teste
    codigo = ("import json, lambda_function as l; r = l.lambda_handler(json.load(open(r'%s', encoding='utf-8')), None); "
              "print('RESULTADO_JSON:' + json.dumps(r, ensure_ascii=False, default=str))" % arq_evento)
    proc = subprocess.run([sys.executable, "-c", codigo], cwd=PASTA_GRAVACAO, env=ambiente,
                          capture_output=True, text=True, encoding="utf-8", errors="replace")
    linha = next((l for l in proc.stdout.splitlines() if l.startswith("RESULTADO_JSON:")), None)
    if not linha:
        print("[3] A Lambda de gravação não retornou resultado. Saída:")
        print((proc.stdout + proc.stderr)[-2000:])
        return None
    resultado = json.loads(linha[len("RESULTADO_JSON:"):])
    falhas = {f["itemIdentifier"] for f in resultado.get("batchItemFailures", [])}
    print(f"[3] Lambda de gravação: {len(recebidas) - len(falhas)} ok, {len(falhas)} com erro")
    for r in resultado.get("resultados", []):
        detalhe = r.get("arquivo") or r.get("erro") or ""
        print(f"    {str(r.get('codigo_curva') or r.get('message_id'))[:20]:<22}{r.get('status'):<14}{str(detalhe)[:80]}")

    # 4) apagar só as que deram certo (ReportBatchItemFailures)
    apagadas = 0
    for m in recebidas:
        if m["MessageId"] not in falhas:
            sqs.delete_message(QueueUrl=url_fila, ReceiptHandle=m["ReceiptHandle"])
            apagadas += 1
    print(f"[4] {apagadas} mensagem(ns) apagada(s) da fila; {len(falhas)} continua(m) na fila para nova tentativa")
    return falhas


if __name__ == "__main__":
    main()
```

### `evento_teste_console.json`

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  }
]
```

### `evento_teste_3_curvas.json`

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6464",
        "nome_curva": "CUD_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6453",
        "nome_curva": "CUI_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "9999",
        "nome_curva": "CURVA_FORA_DO_ESCOPO_TESTE",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  }
]
```

### `evento_teste_todas_curvas.json`

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "7441",
        "nome_curva": "PYG_Klg0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2327",
        "nome_curva": "NOK_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2361",
        "nome_curva": "BRL_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2309",
        "nome_curva": "CAD_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2310",
        "nome_curva": "CHF_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6464",
        "nome_curva": "CUD_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "4540",
        "nome_curva": "USDBZG_Spm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6453",
        "nome_curva": "CUI_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2315",
        "nome_curva": "DKK_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2348",
        "nome_curva": "EUR_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2210",
        "nome_curva": "GBP_SOm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2321",
        "nome_curva": "JPY_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2368",
        "nome_curva": "USD_KLg0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2305",
        "nome_curva": "USD_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "7734",
        "nome_curva": "USDBBAS_Spm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2307",
        "nome_curva": "ARS_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2308",
        "nome_curva": "AUD_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2328",
        "nome_curva": "NZD_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2360",
        "nome_curva": "USD_BRml_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2005",
        "nome_curva": "W_CBT_USm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "1997",
        "nome_curva": "S_CBOT_USm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "1998",
        "nome_curva": "C_CBOT_USm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "8405",
        "nome_curva": "U_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "8406",
        "nome_curva": "OMR_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "8426",
        "nome_curva": "USDURU_Spm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "1300",
        "nome_curva": "CNY_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "1394",
        "nome_curva": "COP_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "1244",
        "nome_curva": "CLP_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "1310",
        "nome_curva": "MXN_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "1312",
        "nome_curva": "PEN_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2497",
        "nome_curva": "LA_LME_Usm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2003",
        "nome_curva": "SB_NYB_USm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2000",
        "nome_curva": "LP_LME_USm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2192",
        "nome_curva": "XB_KLm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2002",
        "nome_curva": "CL_NYM_USm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "3681",
        "nome_curva": "PYG_PYm0",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "8304",
        "nome_curva": "V_CUI_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  },
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "9999",
        "nome_curva": "CURVA_FORA_DO_ESCOPO_TESTE",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  }
]
```
