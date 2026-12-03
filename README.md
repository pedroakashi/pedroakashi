Olá, Mathias, tudo bem?

Estou com um problema no acesso às APIs de curvas e falei com o João Paulo, que me orientou a falar com você, já que foi você quem atendeu o meu chamado (RITM8326604).

O client ID appid-48cdb519-172e-4285-9129-db4c4b7013dd (aplicação lambdacurva, sigla MX3; client ID de DEV b0dfd2ba-166c-4dde-864d-52fbc654824e) já foi associado ao produto/consumer da API curvas-v1-distribuiprecoscorporativos em DEV? Estamos recebendo HTTP 403 mesmo com token válido emitido pelo STS.




Sim! Estou autenticando no STS de DEV com o client ID e o secret da aplicação lambdacurva (o token é gerado normalmente) e passando o token no header Authorization: Bearer <token>. Os headers que estou enviando são:

Authorization: Bearer <token>
x-itau-apikey: b0dfd2ba-166c-4dde-864d-52fbc654824e (client ID de DEV)
x-itau-correlationID: GUID gerado a cada chamada
Accept-Encoding: gzip

{
  "PK": {"S": "CURVE#6475#20261202"},
  "SK": {"S": "EVENT#2026-12-02T18:05:00Z"},
  "curveCode": {"S": "6475"},
  "curveName": {"S": "ITLUP_KLm0_RM01"},
  "executionDate": {"S": "20261202"},
  "status": {"S": "RECEIVED"},
  "correlationId": {"S": "teste-manual-pedro"},
  "attempts": {"N": "1"}
}










{"PK": "CURVE#6475#20261202", "SK": "EVENT#2026-12-02T18:05:00Z", "status": "RECEIVED"}

{
  "PK": "CURVE#6475#20261202",
  "SK": "EVENT#2026-12-02T18:05:00Z",
  "curveCode": "6475",
  "curveName": "ITLUP_KLm0_RM01",
  "executionDate": "20261202",
  "status": "RECEIVED",
  "correlationId": "teste-manual-pedro",
  "attempts": 1
}












# Alteração do escopo de curvas — arquivos alterados

O escopo deixou de ser só CUD, CUI e ITLUP e passou a ser **todas as curvas da tabela do Guia de Implementação v1.0 (seção 14)**.

> **Atenção:** a lista tem **38 das 39 curvas** do guia (transcrita de fotos; a linha entre `JPY_KLm0_RM01` e `USD_KLg0_RM01` estava cortada). Conferir os códigos no documento original e incluir a que falta no `curvas_escopo.py` e no `curvas_murex.json`.

**Impacto:** a captura funciona para todas as curvas do escopo. A gravação só gera o XML das curvas com `currency`, `type` e `generator` preenchidos no `curvas_murex.json` (hoje, só a ITLUP); as demais ficam com status `ERROR` ("configuração Murex pendente"), sem quebrar o fluxo.

| Pasta | Arquivo | O que mudou |
|---|---|---|
| `obterdadoscurva` | `curvas_escopo.py` | Lista das curvas do escopo: todas as curvas da tabela do guia (seção 14), código IM8 → nome. |
| `obterdadoscurva` | `lambda_function.py` | Handler da captura. |
| `obterdadoscurva` | `teste_real.py` | Teste real contra a API de DEV. |
| `obterdadoscurva` | `evento_teste_3_curvas.json` | Evento de teste. |
| `gravardadosmurex` | `curvas_murex.json` | Configuração Murex (currency/type/generator) de cada curva do escopo. |

Substitua cada arquivo na pasta indicada. Os demais arquivos das Lambdas não mudaram.

## `obterdadoscurva/curvas_escopo.py`

Lista das curvas do escopo: todas as curvas da tabela do guia (seção 14), código IM8 → nome. A variável `CURVAS_PERMITIDAS` continua podendo substituir a lista (`6464;6453;6475`), e agora aceita `*` para não filtrar nada.

```python
import os

# Escopo: todas as curvas da tabela do Guia de Implementação v1.0 (seção 14), código IM8 -> nome da curva.
# Transcrito de fotos do guia: o guia lista 39 curvas, e 1 linha (entre JPY_KLm0_RM01 e USD_KLg0_RM01) ficou
# cortada na foto. Conferir os códigos/nomes contra o documento original e incluir a que falta.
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

## `obterdadoscurva/lambda_function.py`

Handler da captura. Só mudou o comentário do fluxo (o escopo agora vem do `curvas_escopo.py`); a lógica é a mesma.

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
            resultados.append({"codigo_curva": curva.codigo_curva, "status": "ERRO", "erro": str(e), "pk": pk, "sk": sk})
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

## `obterdadoscurva/teste_real.py`

Teste real contra a API de DEV. Agora pergunta quais curvas testar: Enter = CUD, CUI e ITLUP; `todas` = escopo inteiro; ou códigos separados por vírgula (ex.: `6475,2361`).

```python
r"""
Teste REAL da captura de curvas, na sua máquina (sem AWS).

Usa o código de verdade da Lambda (sts_service.py, im8_curvas_service.py, pilares_service.py) para:
  1. gerar o token no STS de DEV com o client ID e o secret da aplicação de curvas (lambdacurva);
  2. chamar o cadastrocurvas e o pontoscurvas das curvas escolhidas (Enter = CUD, CUI e ITLUP; 'todas' = escopo inteiro);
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
    escolha = _perguntar("Curvas: códigos separados por vírgula, 'todas' ou Enter", "6464,6453,6475")
    if escolha.strip().lower() == "todas":
        selecionadas = dict(CURVAS_PADRAO)
    else:
        codigos = [c.strip() for c in escolha.replace(";", ",").split(",") if c.strip()]
        selecionadas = {c: CURVAS_PADRAO.get(c) for c in codigos}
        desconhecidas = [c for c, n in selecionadas.items() if not n]
        if desconhecidas:
            print(f"Códigos fora do escopo (curvas_escopo.py): {desconhecidas}")
            return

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
    resultado = []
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
        except HttpRequestError as e:
            etapa = "cadastro" if linha["cadastro"] == "-" else "pontos"
            linha[etapa] = str(e.status_code)
            print(f"    {etapa} FALHOU: HTTP {e.status_code}. {DICAS.get(e.status_code, '')}")
            for chave, valor in (getattr(e, "detalhe", None) or {}).items():
                if valor:
                    print(f"      {chave}: {valor}")
        except ValueError as e:
            linha["cadastro"] = "200*"
            _salvar(f"{nome}_cadastro.json", respostas.get((nome, "cadastrocurvas")))
            print(f"    cadastro respondeu, mas: {e}. Resposta salva em respostas_reais.")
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


if __name__ == "__main__":
    main()
```

## `obterdadoscurva/evento_teste_3_curvas.json`

Evento de teste. A BRL (2361) entrou no escopo, então o exemplo de curva fora do escopo passou a ser um código fictício (`9999`).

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

## `gravardadosmurex/curvas_murex.json`

Configuração Murex (currency/type/generator) de cada curva do escopo. Só a ITLUP está completa; CUD e CUI têm currency/type supostos e falta o generator; as demais estão pendentes (`null`).

```json
{
  "_comentario": "Configuração Murex por código da curva (IM8): currency/type/generator vão no XML (rtsh:currency, rtsh:type, rtsh:generator). Uma entrada por curva do escopo (curvas_escopo.py da captura). Só a ITLUP está completa (exemplo do Alex). null = pendente: a curva dá erro 'configuração Murex pendente' até ser preenchida. CUD e CUI: currency/type supostos iguais à ITLUP (Alex: 'só o generator muda'), confirmar.",
  "7441": {
    "nome_curva": "PYG_Klg0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2327": {
    "nome_curva": "NOK_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2361": {
    "nome_curva": "BRL_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2309": {
    "nome_curva": "CAD_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2310": {
    "nome_curva": "CHF_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "6464": {
    "nome_curva": "CUD_KLm0_RM01",
    "currency": "UYU",
    "type": "Dep.Gen.",
    "generator": null
  },
  "4540": {
    "nome_curva": "USDBZG_Spm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "6453": {
    "nome_curva": "CUI_KLm0_RM01",
    "currency": "UYU",
    "type": "Dep.Gen.",
    "generator": null
  },
  "2315": {
    "nome_curva": "DKK_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2348": {
    "nome_curva": "EUR_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2210": {
    "nome_curva": "GBP_SOm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "6475": {
    "nome_curva": "ITLUP_KLm0_RM01",
    "currency": "UYU",
    "type": "Dep.Gen.",
    "generator": "UYU ITLUP CURVE"
  },
  "2321": {
    "nome_curva": "JPY_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2368": {
    "nome_curva": "USD_KLg0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2305": {
    "nome_curva": "USD_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "7734": {
    "nome_curva": "USDBBAS_Spm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2307": {
    "nome_curva": "ARS_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2308": {
    "nome_curva": "AUD_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2328": {
    "nome_curva": "NZD_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2360": {
    "nome_curva": "USD_BRml_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2005": {
    "nome_curva": "W_CBT_USm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "1997": {
    "nome_curva": "S_CBOT_USm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "1998": {
    "nome_curva": "C_CBOT_USm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "8405": {
    "nome_curva": "U_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "8406": {
    "nome_curva": "OMR_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "8426": {
    "nome_curva": "USDURU_Spm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "1300": {
    "nome_curva": "CNY_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "1394": {
    "nome_curva": "COP_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "1244": {
    "nome_curva": "CLP_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "1310": {
    "nome_curva": "MXN_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "1312": {
    "nome_curva": "PEN_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2497": {
    "nome_curva": "LA_LME_Usm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2003": {
    "nome_curva": "SB_NYB_USm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2000": {
    "nome_curva": "LP_LME_USm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2192": {
    "nome_curva": "XB_KLm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "2002": {
    "nome_curva": "CL_NYM_USm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "3681": {
    "nome_curva": "PYG_PYm0",
    "currency": null,
    "type": null,
    "generator": null
  },
  "8304": {
    "nome_curva": "V_CUI_KLm0_RM01",
    "currency": null,
    "type": null,
    "generator": null
  }
}
```
