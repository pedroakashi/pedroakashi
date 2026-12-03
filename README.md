r"""
Teste REAL da captura de curvas, na sua máquina (sem AWS).

Usa o código de verdade da Lambda (sts_service.py, im8_curvas_service.py, pilares_service.py) para:
  1. gerar o token no STS de DEV com o client ID e o secret da aplicação de curvas (lambdacurva);
  2. chamar o cadastrocurvas e o pontoscurvas das 3 curvas do escopo (CUD, CUI, ITLUP);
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
            _init_original = requests.Session.__init__

            def _init_sem_ssl(self, *a, **k):               # só neste teste local
                _init_original(self, *a, **k)
                self.verify = False
            requests.Session.__init__ = _init_sem_ssl
            return
        except ImportError:
            pass

    class Response:
        def __init__(self, status_code, reason, url, content, headers):
            self.status_code, self.reason, self.url = status_code, reason, url
            self.content, self.headers = content, headers

        def json(self):
            return json.loads(self.content.decode("utf-8"))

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
            return Response(resposta.status, resposta.reason, resposta.geturl(), conteudo, dict(resposta.headers))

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

    os.environ["URLSts"] = os.getenv("URLSts") or URL_STS_DEV
    os.environ["URL_IM8_CURVAS"] = os.getenv("URL_IM8_CURVAS") or URL_CURVAS_DEV
    os.environ.pop("CA_CERT_PATH", None)
    if apigw:
        os.environ["X_APIGW_API_ID"] = apigw
    else:
        os.environ.pop("X_APIGW_API_ID", None)

    # 1) Token
    print("\n[1] Token no STS ...")
    try:
        token = StsService().obtain_sts_token(CredentialsModel(client_id=client_id, client_secret=secret))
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
    resultado = []
    for codigo, nome in CURVAS_PADRAO.items():
        print(f"\n[2] {nome} ({codigo}) ...")
        curva = CurvaEventModel(codigo_curva=codigo, nome_curva=nome, tipo_curva=None,
                                data_liberacao=data_execucao, data_inclusao=datetime.now(timezone.utc).isoformat())
        linha = {"curva": nome, "cadastro": "-", "tipo": "-", "pontos": "-", "pilares": "-"}
        try:
            curva.tipo_curva = servico.obter_tipo_cadastro(token, curva)
            linha.update(cadastro="200", tipo=curva.tipo_curva)
            print(f"    cadastro OK: tipo {curva.tipo_curva} -> "
                  f"{_salvar(f'{nome}_cadastro.json', respostas.get((nome, 'cadastrocurvas')))}")

            resposta, url = servico.obter_pontos(token, curva)
            pontos, pilares, campo = filtrar_pilares(resposta)
            linha.update(pontos=str(len(pontos)), pilares=str(len(pilares)))
            print(f"    pontos OK: {len(pontos)} pontos, {len(pilares)} pilares -> "
                  f"{_salvar(f'{nome}_pontos_{data_execucao}.json', resposta)}")
            if pontos and isinstance(pontos[0], dict):
                print(f"    campos de cada ponto: {list(pontos[0].keys())}")
                print(f"    campo de interpolação '{campo}' existe? {'sim' if campo in pontos[0] else 'NÃO'}")
        except HttpRequestError as e:
            etapa = "cadastro" if linha["cadastro"] == "-" else "pontos"
            linha[etapa] = str(e.status_code)
            print(f"    {etapa} FALHOU: HTTP {e.status_code}. {DICAS.get(e.status_code, '')}")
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
