# Eventos de teste e escopo de curvas — arquivos alterados (pasta `obterdadoscurva`)

Todos ficam na pasta `obterdadoscurva`. Substitua cada arquivo; os demais não mudaram.

| Arquivo | O que mudou |
|---|---|
| `curvas_escopo.py` | Lista das curvas do escopo (todas do guia, seção 14). |
| `teste_local.py` | Agora escolhe o evento pelo argumento: `python teste_local.py` (3 curvas), `python teste_local.py todas` (todas as curvas), `python teste_local.py console` (só a ITLUP) ou o nome de um `.json`. |
| `evento_teste_todas_curvas.json` | Novo. |
| `evento_teste_3_curvas.json` | CUD, CUI e ITLUP + 1 curva fora do escopo (`9999`). |
| `evento_teste_console.json` | Só a ITLUP: o mesmo evento para usar no console da AWS (teste da Lambda). |

**Como testar:**
- `python teste_local.py todas` → 38 curvas capturadas, a `9999` ignorada, `mensagens_sqs.json` com 38 mensagens.
- Depois, na pasta `gravardadosmurex`: `python teste_local.py ..\obterdadoscurva\mensagens_sqs.json` → a ITLUP gera o XML; as outras 37 dão "configuração Murex pendente" (status `ERROR` no controle), porque ainda não têm currency/type/generator no `curvas_murex.json`.

## `obterdadoscurva/curvas_escopo.py`

Lista das curvas do escopo (todas do guia, seção 14). Conferida contra as fotos das páginas 9 e 10: 38 curvas batem. A 39ª (entre JPY_KLm0_RM01 e USD_KLg0_RM01) estava cortada na foto e ficou como linha comentada para preencher.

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

## `obterdadoscurva/teste_local.py`

Agora escolhe o evento pelo argumento: `python teste_local.py` (3 curvas), `python teste_local.py todas` (todas as curvas), `python teste_local.py console` (só a ITLUP) ou o nome de um `.json`. O cadastro simulado devolve `DU - 252` para BRL, USD_KLg0 e USD_BRml (como no guia) e `DC - 360` para as demais.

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

## `obterdadoscurva/evento_teste_todas_curvas.json`

Novo. Um evento para cada curva do `curvas_escopo.py` (38) + 1 curva fora do escopo (`9999`), para conferir o filtro.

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

## `obterdadoscurva/evento_teste_3_curvas.json`

CUD, CUI e ITLUP + 1 curva fora do escopo (`9999`). O tipo da curva não vem no evento: a Lambda busca no cadastro.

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

## `obterdadoscurva/evento_teste_console.json`

Só a ITLUP: o mesmo evento para usar no console da AWS (teste da Lambda).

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
