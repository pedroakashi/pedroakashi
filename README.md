
Oi, Andrey! Tudo bem? Sou o Pedro, da Qaracter, e estou no projeto de captura de curvas IM8 → Murex Uruguai. O Well me indicou você para me ajudar com a parte do Kafka.

Contexto: a nossa Lambda de captura (obterdadoscurva) precisa ser acionada pelo evento do tópico ASSET CURVAS (gestao-de-riscos-informacao-calculo-curva-disponibilizada), que é publicado pelo IM8, via Connector (mesmo padrão do fluxo de preços). O código já está pronto e testado contra a API de curvas; falta só ligar no Kafka.

Pela documentação do KaaS, entendi que o processo é:
- Pré-requisito: ter o repositório do tópico configurado;
1. Criar um usuário de serviço para cada ambiente (DEV, HOM e PROD) no domínio ITAU.CORP.IHF;
2. Abrir o chamado no ServiceNow para incluir o consumidor no tópico (o formulário de acesso pede o RITM dessa solicitação);
3. Abrir o chamado para o PubSub criar o connector ligando o tópico à nossa Lambda.

Minhas dúvidas:
1. Como o ASSET CURVAS já existe e é do IM8, eu preciso criar um repositório novo pelo template do KaaS, ou o repositório do tópico já existe e só tenho que incluir nosso consumidor nele? Se for para criar, qual é o template correto? Não encontrei nenhum que se encaixe.
2. O usuário de serviço eu solicito por qual formulário? Dá para reaproveitar algum que já exista do fluxo de preços?
3. Para o Connector, os grupos de GSI (G_IM8_..._KAFKA_CONSUMER_DEV/HML/PRD) são necessários ou são só para consumo manual?

Se tiver um tempinho para uma call rápida, ou algum exemplo de como foi feito no fluxo de preços, já me ajuda muito.

Obrigado!






# gravardadosmurexuruguai — Gravar Dados Murex Uruguai (template de Lambda)

Consome a SQS de curvas, gera o XML do Murex e grava. Mesmo template da `obterdadoscurva`: código em `app/`, módulos em `app/src/` (imports `from src...`), testes em `app/tests/`, infra em Terraform (`infra/`).

**Repositório:** criar pelo StackSpot com o mesmo template de Lambda. Nome sugerido no padrão de preços: `itau-mx3-app-lambda-gravardadosmurexuruguai` (confirmar com o Well).

## 1. Onde colocar cada arquivo

**`app/`**

- `lambda_function.py`
- `requirements.txt`
- `requirements-tests.txt`

**`app/src/`**

- `controle_service.py`
- `curva_template.xml`
- `curvas_murex.json`
- `curvas_murex_dev_teste.json`
- `entrega_service.py`
- `logger_config.py`
- `mensagem_model.py`
- `template_service.py`
- `xml_curva_service.py`

**`app/tests/`**

- `conftest.py`
- `test_controle_service.py`
- `test_entrega_e_template.py`
- `test_lambda_function.py`
- `test_xml_curva_service.py`

**`app/tests/dados/`**

- `evento_teste_sqs.json`
- `itlup_referencia_alex.xml`
- `mensagem_teste.json`

**Apagar:** `app/src/utils.py`, `app/tests/test_app.py`, `app/tests/test_utils.py`.

**Manter:** os `__init__.py` vazios, `.github/`, `tests/performance/`.

Testes (35, sem AWS): `python -m pytest app\tests -q`

## 2. Infra (Terraform)

| Arquivo do repositório | O que fazer |
|---|---|
| `infra/inventories/dev/terraform.tfvars` | trocar a parte de cima pelo trecho abaixo; no `datadog_configuration`: `enable = false`, `sigla = "mx3"`, `service = "curvas-mx3-gravardadosmurexuruguai"` |
| `infra/variables.tf` | acrescentar no final as 4 variáveis do trecho |
| `infra/main.tf` | 3 linhas dentro do `module "lambda"` + o `resource` do gatilho no final |
| `infra/iamsr/policy/policy-lambda-iamsr.json` | substituir pelo JSON abaixo (mantém o bloco de logs/ec2 do template) |

Trocar `<NOME-DA-FILA>` (tfvars e policy) pelo nome da fila de curvas.

### Configuração do primeiro teste em dev (por quê)

- `TABLE_NAME` vazio: a captura também está sem DynamoDB, então a mensagem chega completa (curva + pilares).
- `DESTINO=local` + `SAIDA_DIR=/tmp/curvas_xml`: grava o XML no `/tmp` da Lambda (temporário). Serve para validar fila → XML; o nome, o tamanho e o hash do arquivo aparecem no log. O destino final (EFS/S3/API on-premises) ainda está em definição.
- `TEMPLATES_BUCKET` vazio: usa o `curva_template.xml` que vai no pacote.
- `CURVAS_MUREX_CONFIG=curvas_murex_dev_teste.json`: configuração Murex de teste (ITLUP real + `teste-BRL_BRm0` provisória), porque hoje só a BRL_BRm0 tem pontos em DEV. **Não usar em HOM/PROD** (lá fica vazia = `curvas_murex.json`).
- Gatilho com `ReportBatchItemFailures`: só a mensagem com erro volta para a fila. A fila deve ter visibilidade de 600 s (≥ 6 × timeout de 100 s) e DLQ com 3 tentativas.

### `terraform.tfvars` (trecho)

```hcl
availability_zones = ["sa-east-1a", "sa-east-1b", "sa-east-1c"]
function_name      = "gravardadosmurexuruguai"
runtime            = "python3.12"
handler            = "lambda_function.lambda_handler"
description        = "Gravar Dados Murex Uruguai: consome a SQS de curvas e gera o XML do Murex"
account_name       = "Tesourariamurex-dev"
environment_variables = {
  "ENVIRONMENT"         = "DEV",
  "VALIDATE"            = "TRUE",
  "AWS_REGION_NAME"     = "sa-east-1",
  "TABLE_NAME"          = "",
  "DESTINO"             = "local",
  "SAIDA_DIR"           = "/tmp/curvas_xml",
  "TEMPLATES_BUCKET"    = "",
  "CURVAS_MUREX_CONFIG" = "curvas_murex_dev_teste.json",
  "LOG_JSON"            = "true"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
squad_id         = "Plataforma_Offshore"
sigla            = "mx3"

timeout         = 100
memory_size     = 512
layers          = []
fila_curvas_arn = "arn:aws:sqs:sa-east-1:338890946726:<NOME-DA-FILA>"

# No bloco datadog_configuration (mais abaixo no arquivo):
#   enable  = false                               (true quando tiver a api_key do OllyUtils)
#   tags    = { "sigla" = "mx3", "condominio" = "devops" }
#   service = "curvas-mx3-gravardadosmurexuruguai"
```

### `variables.tf` (trecho)

```hcl
variable "timeout" {
  type    = number
  default = 100
}

variable "memory_size" {
  type    = number
  default = 512
}

variable "layers" {
  type    = list(string)
  default = []
}

variable "fila_curvas_arn" {
  type        = string
  description = "ARN da SQS de curvas (gatilho desta Lambda). Vazio = não cria o gatilho."
  default     = ""
}
```

### `main.tf` (trecho)

```hcl
# 1) Dentro do module "lambda" { ... }, junto com as outras linhas:
  timeout     = var.timeout
  memory_size = var.memory_size
  layers      = var.layers

# 2) No FINAL do main.tf (fora de qualquer module): gatilho fila -> Lambda (alias do deploy)
resource "aws_lambda_event_source_mapping" "fila_curvas" {
  count                              = var.fila_curvas_arn == "" ? 0 : 1
  event_source_arn                   = var.fila_curvas_arn
  function_name                      = "arn:aws:lambda:sa-east-1:${data.aws_caller_identity.current.account_id}:function:${var.function_name}:${var.deployment_alias}"
  batch_size                         = 10
  maximum_batching_window_in_seconds = 5
  function_response_types            = ["ReportBatchItemFailures"]
  enabled                            = true

  depends_on = [module.lambda]
}
```

### `policy-lambda-iamsr.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ConsumirFilaDeCurvas",
            "Effect": "Allow",
            "Action": [
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage",
                "sqs:GetQueueAttributes",
                "sqs:ChangeMessageVisibility"
            ],
            "Resource": "arn:aws:sqs:sa-east-1:338890946726:<NOME-DA-FILA>"
        },
        {
            "Sid": "ControleCurvasDynamoDB",
            "Effect": "Allow",
            "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
            "Resource": "*"
        },
        {
            "Sid": "LerTemplatesEGravarXml",
            "Effect": "Allow",
            "Action": ["s3:GetObject", "s3:PutObject"],
            "Resource": "*"
        },
        {
            "Sid": "DecifrarFilaETabela",
            "Effect": "Allow",
            "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "ec2:CreateNetworkInterface",
                "ec2:DescribeNetworkInterfaces",
                "ec2:DeleteNetworkInterface",
                "ec2:AssignPrivateIpAddresses",
                "ec2:UnassignPrivateIpAddresses"
            ],
            "Resource": "*"
        }
    ]
}
```

## 3. Teste depois do deploy das duas Lambdas

1. Console da AWS > Lambda `obterdadoscurva` > **Testar** com o evento da BRL_BRm0 (`codigo_curva: "teste-BRL_BRm0"`, `nome_curva: "BRL_BRm0"`, `data_liberacao: "20261202"`).
2. A captura publica na fila → o gatilho chama a `gravardadosmurexuruguai` sozinho.
3. CloudWatch da `gravardadosmurexuruguai`: procurar `XML entregue` com o nome `BRL_BRm0_20261202_v1_...xml`.
4. Fila vazia e DLQ vazia = fluxo ponta a ponta funcionando. Mensagem na DLQ = ver o `erro` no log.

## 4. Código

### `app/lambda_function.py`

```python
"""
gravardadosmurex — Lambda "Gravar Dados Murex Uruguai" para curvas (Guia de Implementação v1.0, seção 3, passos 9 a 12).

Fluxo: mensagem da SQS -> recupera a curva no DynamoDB pelas chaves (PK/SK)                [TRANSFORMING]
       -> template XML (S3 ou local) -> PU -> taxa, rótulos de vencimento, 'dadoslambda' -> valida o XML
       -> grava de forma atômica no destino (local / S3 / EFS)                              [DELIVERED]
       Erro: status ERROR com lastError/attempts e a mensagem volta para a fila (DLQ ao esgotar).
Sem DynamoDB (TABLE_NAME vazio), a mensagem traz a curva e os pilares completos.
Bibliotecas no mesmo padrão da enviardadospreco: loguru (logs) e boto3 (S3/DynamoDB).
"""
import json
import os

from src import controle_service as controle
from src.entrega_service import ErroEntrega, entregar, nome_arquivo
from src.logger_config import logger
from src.mensagem_model import MensagemInvalida, ler_mensagem
from src.template_service import obter_template
from src.xml_curva_service import ErroTransformacao, gerar_xml


def _carregar(body):
    """Devolve (correlation_id, curva, pilares, pk, sk). Mensagem leve (pk/sk) -> lê o registro no DynamoDB."""
    try:
        mensagem = json.loads(body) if isinstance(body, str) else body
    except ValueError:
        raise MensagemInvalida("corpo da mensagem não é JSON")
    if not (isinstance(mensagem, dict) and mensagem.get("pk") and mensagem.get("sk")):
        correlation_id, curva, pilares = ler_mensagem(mensagem)          # modo sem DynamoDB: mensagem completa
        return correlation_id, curva, pilares, None, None

    pk, sk, correlation_id = mensagem["pk"], mensagem["sk"], mensagem.get("correlation_id") or "sem-correlation-id"
    if not controle.habilitado():
        raise MensagemInvalida("mensagem com chaves do DynamoDB, mas TABLE_NAME não está configurada")
    item = controle.obter(pk, sk)
    if not item:
        raise MensagemInvalida(f"registro não encontrado no DynamoDB: {pk} / {sk}")
    evento = item.get("sourceEvent") or {}
    curva = {"codigo_curva": str(item.get("curveCode") or evento.get("codigo_curva") or ""),
             "nome_curva": item.get("curveName") or evento.get("nome_curva"),
             "tipo_curva": item.get("curveType") or evento.get("tipo_curva"),
             "data_liberacao": str(item.get("releaseDate") or evento.get("data_liberacao") or item.get("executionDate") or ""),
             "data_execucao": str(item.get("executionDate") or evento.get("data_execucao") or evento.get("data_liberacao") or ""),
             "data_inclusao": evento.get("data_inclusao"),
             "convencao_prazo": item.get("conventionPrazo") or evento.get("convencao_prazo"),
             "status_atual": item.get("status")}
    _, curva, pilares = ler_mensagem({"correlation_id": correlation_id, "curva": curva, "pilares": item.get("pillars")})
    return correlation_id, curva, pilares, pk, sk


def processar(body):
    correlation_id, curva, pilares, pk, sk = _carregar(body)
    if curva.get("status_atual") == controle.DELIVERED:
        logger.info("Curva já entregue: mensagem repetida ignorada.", pk=pk, sk=sk)
        return {"codigo_curva": curva["codigo_curva"], "status": "JA_ENTREGUE", "pk": pk, "sk": sk}
    if pk:
        controle.atualizar(pk, sk, controle.TRANSFORMING, correlation_id, contar_tentativa=True)
    try:
        template, origem = obter_template()
        conteudo = gerar_xml(template, curva, pilares)
        caminho, tamanho, hash_arquivo = entregar(nome_arquivo(curva), conteudo)
    except Exception as e:
        if pk:
            controle.atualizar(pk, sk, controle.ERROR, correlation_id, erro=f"{type(e).__name__}: {e}")
        raise
    if pk:
        controle.atualizar(pk, sk, controle.DELIVERED, correlation_id, campos={
            "templateVersion": os.getenv("TEMPLATE_VERSAO", "v1"), "templateSource": origem,
            "deliveredFile": caminho, "deliveredFileHash": hash_arquivo, "deliveredBytes": tamanho})
    logger.info("XML da curva entregue.", correlation_id=correlation_id, codigo_curva=curva["codigo_curva"],
                nome_curva=curva["nome_curva"], total_pilares=len(pilares), template=origem,
                arquivo=caminho, tamanho_bytes=tamanho, hash=hash_arquivo)
    return {"codigo_curva": curva["codigo_curva"], "status": "ENTREGUE", "arquivo": caminho,
            "tamanho_bytes": tamanho, "hash": hash_arquivo, "pk": pk, "sk": sk}


def _registros(event):
    """Gatilho SQS: event["Records"]. Para teste no console da AWS também aceita a mensagem direta
    (o mesmo JSON que a captura publica) ou uma lista delas."""
    if isinstance(event, dict) and isinstance(event.get("Records"), list):
        return event["Records"]
    mensagens = event if isinstance(event, list) else [event]
    return [{"messageId": f"console-{i}", "body": m} for i, m in enumerate(mensagens, 1)]


def _tipo_da_mensagem(body):
    try:
        mensagem = json.loads(body) if isinstance(body, str) else body
        return str((mensagem or {}).get("tipo") or "CURVA").upper()
    except (ValueError, AttributeError):
        return "CURVA"                                # corpo inválido: o processar() trata e devolve o erro


def lambda_handler(event, context):
    """Gatilho SQS com ReportBatchItemFailures: só as mensagens com erro voltam para a fila
    (e vão para a DLQ quando esgotarem as tentativas da redrive policy)."""
    logger.configure(extra={"aws_request_id": getattr(context, "aws_request_id", "local")})
    registros = _registros(event)
    logger.info("Início da lambda GravarDadosCurvas.", total_mensagens=len(registros))

    falhas, resultados = [], []
    for registro in registros:
        message_id = registro.get("messageId")
        tentativa = (registro.get("attributes") or {}).get("ApproximateReceiveCount")
        body = registro.get("body")
        if _tipo_da_mensagem(body) != "CURVA":
            logger.warning("Mensagem que não é de curva ignorada.", message_id=message_id, tipo=_tipo_da_mensagem(body))
            resultados.append({"message_id": message_id, "status": "IGNORADA"})
            continue
        try:
            resultados.append(processar(body))
        except (MensagemInvalida, ErroTransformacao, ErroEntrega) as e:
            logger.error("Falha ao gravar curva.", message_id=message_id, tentativa_sqs=tentativa,
                         tipo_erro=type(e).__name__, erro=str(e))
            falhas.append({"itemIdentifier": message_id})
            resultados.append({"message_id": message_id, "status": "ERRO", "erro": str(e)})
        except Exception as e:
            logger.error("Erro inesperado ao gravar curva.", message_id=message_id, tentativa_sqs=tentativa,
                         erro=repr(e)[:300])
            falhas.append({"itemIdentifier": message_id})
            resultados.append({"message_id": message_id, "status": "ERRO", "erro": repr(e)[:300]})

    logger.info("Término.", total_ok=len(registros) - len(falhas), total_erro=len(falhas))
    return {"batchItemFailures": falhas, "resultados": resultados}
```

### `app/requirements.txt`

```text
# Lambda de gravar dados de curvas (gravardadosmurex) — mesmo padrão da enviardadospreco
loguru>=0.7
# boto3 já vem no runtime Python da AWS Lambda (não precisa empacotar).
# Para testar fora da AWS lendo templates / gravando no S3, instale também:
# boto3>=1.28
```

### `app/requirements-tests.txt`

```text
pytest>=7
pytest-cov>=4
loguru>=0.7
boto3>=1.28
```

### `app/src/controle_service.py`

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

from src.logger_config import logger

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

### `app/src/curva_template.xml`

```xml
<xc:XmlCache xmlns:xc="XmlCache">
<xc:XmlCacheArea xc:value="MarketParameters">
<mp:nickName xmlns:mp="mx.MarketParameters" xc:value="MXDEFAULT">
<mp:date xc:value="TODAY">
<rt:rate xmlns:rt="mx.MarketParameters.Rates">
<rtsh:sheet xmlns:rtsh="mx.MarketParameters.Rates.Sheet">
dadoslambda
</rtsh:sheet>
</rt:rate>
</mp:date>
</mp:nickName>
</xc:XmlCacheArea>
</xc:XmlCache>
```

### `app/src/curvas_murex.json`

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

### `app/src/curvas_murex_dev_teste.json`

```json
{
  "_comentario": "SÓ PARA TESTE EM DEV (CURVAS_MUREX_CONFIG=curvas_murex_dev_teste.json). ITLUP com a configuração real; teste-BRL_BRm0 com valores provisórios, para validar o fluxo SQS -> XML com a única curva que tem pontos em DEV. Não usar em HOM/PROD.",
  "6475": {
    "nome_curva": "ITLUP_KLm0_RM01",
    "currency": "UYU",
    "type": "Dep.Gen.",
    "generator": "UYU ITLUP CURVE"
  },
  "teste-BRL_BRm0": {
    "nome_curva": "BRL_BRm0",
    "currency": "BRL",
    "type": "TESTE",
    "generator": "TESTE BRL_BRm0"
  }
}
```

### `app/src/entrega_service.py`

```python
import errno
import hashlib
import os
import re
import uuid
from datetime import datetime

import boto3

from src.logger_config import logger


class ErroEntrega(Exception):
    pass


def nome_arquivo(curva):
    """Guia, seção 8: {nomeCurva}_{dataExecucao}_{versao}_{timestampUTC}.xml.
    O timestamp vem da data_inclusao do evento, então reprocessar gera o MESMO nome (não duplica)."""
    versao = os.getenv("TEMPLATE_VERSAO", "v1")
    inclusao = datetime.fromisoformat(curva["data_inclusao"].replace("Z", "+00:00"))
    carimbo = inclusao.strftime("%Y%m%dT%H%M%SZ")
    data_execucao = curva.get("data_execucao") or curva["data_liberacao"]
    nome = f"{curva['nome_curva']}_{data_execucao}_{versao}_{carimbo}.xml"
    if not re.fullmatch(r"[A-Za-z0-9_.\-]+", nome):
        raise ErroEntrega(f"nome de arquivo inválido: {nome}")
    return nome


def entregar(nome, conteudo):
    """DESTINO = local | s3 | efs. O destino final (EFS do guia ou API on-premises como em preços) está em definição."""
    destino = os.getenv("DESTINO", "local").lower()
    dados = conteudo.encode("utf-8")
    hash_arquivo = hashlib.sha256(dados).hexdigest()

    if destino == "s3":
        bucket = os.getenv("SAIDA_BUCKET")
        chave = os.getenv("SAIDA_PREFIX", "curvas_xml/") + nome
        boto3.client("s3", region_name=os.getenv("AWS_REGION_NAME", "sa-east-1")).put_object(
            Bucket=bucket, Key=chave, Body=dados, ContentType="application/xml")
        logger.info("XML gravado no S3.", bucket=bucket, chave=chave)
        return f"s3://{bucket}/{chave}", len(dados), hash_arquivo

    pasta = os.getenv("SAIDA_DIR") or os.path.join(os.path.dirname(os.path.abspath(__file__)), "saida")
    if destino == "local":
        os.makedirs(pasta, exist_ok=True)
    return _gravar_atomico(pasta, nome, dados, hash_arquivo)


def _gravar_atomico(pasta, nome, dados, hash_arquivo):
    """Guia, seção 8: grava em arquivo temporário e só depois publica o nome final.
    Nunca sobrescreve: se o arquivo já existe igual, é reprocessamento (ok); se é diferente, é erro."""
    final = os.path.join(pasta, nome)
    temporario = os.path.join(pasta, f".{nome}.{uuid.uuid4().hex}.tmp")
    try:
        if os.path.exists(final):
            return _ja_existe(final, len(dados), hash_arquivo)
        with open(temporario, "xb") as f:
            f.write(dados)
            f.flush()
            os.fsync(f.fileno())
        try:
            os.link(temporario, final)            # atômico e falha se o final já existir
        except FileExistsError:
            return _ja_existe(final, len(dados), hash_arquivo)
        except OSError as e:
            if e.errno not in (errno.EPERM, errno.ENOTSUP, errno.EXDEV):
                raise
            if os.path.exists(final):
                return _ja_existe(final, len(dados), hash_arquivo)
            os.replace(temporario, final)          # sistema sem hard link (ex.: Windows local)
        return final, len(dados), hash_arquivo
    except ErroEntrega:
        raise
    except OSError as e:
        raise ErroEntrega(f"falha ao gravar em {pasta}: {e.strerror or e}")
    finally:
        if os.path.exists(temporario):
            os.remove(temporario)


def _ja_existe(final, tamanho, hash_arquivo):
    with open(final, "rb") as f:
        if hashlib.sha256(f.read()).hexdigest() == hash_arquivo:
            return final, tamanho, hash_arquivo
    raise ErroEntrega(f"arquivo já existe com conteúdo diferente: {os.path.basename(final)}")
```

### `app/src/logger_config.py`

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

### `app/src/mensagem_model.py`

```python
import json


class MensagemInvalida(Exception):
    pass


def ler_mensagem(body):
    """Mensagem que a captura publica na SQS de curvas:
    {"correlation_id": "...", "curva": {codigo_curva, nome_curva, tipo_curva, data_liberacao, data_inclusao},
     "pilares": [ {...}, ... ]}
    """
    try:
        mensagem = json.loads(body) if isinstance(body, str) else body
    except ValueError:
        raise MensagemInvalida("corpo da mensagem não é JSON")
    if not isinstance(mensagem, dict):
        raise MensagemInvalida("mensagem não é um objeto JSON")

    curva = mensagem.get("curva")
    if not isinstance(curva, dict):
        raise MensagemInvalida("mensagem sem o bloco 'curva'")
    for campo in ("codigo_curva", "nome_curva", "data_liberacao", "data_inclusao"):
        if not str(curva.get(campo) or "").strip():
            raise MensagemInvalida(f"curva sem o campo obrigatório: {campo}")

    pilares = mensagem.get("pilares")
    if not isinstance(pilares, list) or not pilares:
        raise MensagemInvalida("mensagem sem pilares")
    return mensagem.get("correlation_id") or "sem-correlation-id", curva, pilares
```

### `app/src/template_service.py`

```python
import os

import boto3

from src.logger_config import logger

PALAVRA_CHAVE = "dadoslambda"   # mesma convenção dos templates de preço (enviardadospreco)
_cache = {}


def obter_template():
    """Lê o template XML da curva.
    - Na AWS: bucket TEMPLATES_BUCKET, chave TEMPLATES_PREFIX + TEMPLATE_CURVA
      (como TEMPLATES_MUREX_S3_KEY = templates-xml-murex/ na enviardadospreco).
    - Local: arquivo TEMPLATE_LOCAL (padrão curva_template.xml nesta pasta).
    """
    bucket = os.getenv("TEMPLATES_BUCKET")
    if bucket:
        chave = os.getenv("TEMPLATES_PREFIX", "templates-xml-murex/") + os.getenv("TEMPLATE_CURVA", "curva_template.xml")
        if chave not in _cache:
            try:
                s3 = boto3.client("s3", region_name=os.getenv("AWS_REGION_NAME", "sa-east-1"))
                _cache[chave] = s3.get_object(Bucket=bucket, Key=chave)["Body"].read().decode("utf-8")
            except Exception as e:
                logger.exception("Erro ao ler o template no S3.", bucket=bucket, chave=chave)
                raise e
        return _cache[chave], f"s3://{bucket}/{chave}"

    caminho = os.getenv("TEMPLATE_LOCAL") or os.path.join(os.path.dirname(os.path.abspath(__file__)), "curva_template.xml")
    with open(caminho, encoding="utf-8") as f:
        return f.read(), caminho
```

### `app/src/xml_curva_service.py`

```python
"""Monta o XML de curva no formato do Murex (exemplo enviado pelo Alex):

<rtsh:sheet>                                  <- fica no template (curva_template.xml)
  <rtsh:currency xc:value="UYU">              <- daqui para baixo é montado aqui e entra no lugar de 'dadoslambda'
    <rtsh:type xc:value="Dep.Gen.">
      <rtsh:generator xc:value="UYU ITLUP CURVE">
        <rtsh:market>
          <rtsh:maturity xc:type="Fields" xc:value="O/N">
            <mp:ask xc:type="Field" xc:keyFormat="N">6.0</mp:ask>
            <mp:bid xc:type="Field" xc:keyFormat="N">6.0</mp:bid>
          </rtsh:maturity>
          ...
"""
import json
import os
import re
import xml.dom.minidom
from decimal import Decimal, InvalidOperation, localcontext
from xml.sax.saxutils import escape, quoteattr

from src.template_service import PALAVRA_CHAVE


class ErroTransformacao(Exception):
    pass


_config_cache = {}


def _numero(valor, nome):
    try:
        return Decimal(str(valor).strip().replace(",", "."))
    except (InvalidOperation, ValueError):
        raise ErroTransformacao(f"valor não numérico em '{nome}': {valor!r}")


def obter_config_murex(codigo_curva):
    """currency / type / generator do Murex para a curva (arquivo curvas_murex.json)."""
    pasta = os.path.dirname(os.path.abspath(__file__))
    caminho = os.getenv("CURVAS_MUREX_CONFIG") or "curvas_murex.json"
    if not os.path.isabs(caminho):
        caminho = os.path.join(pasta, caminho)      # nome simples = arquivo dentro de src/ (funciona igual na AWS)
    if caminho not in _config_cache:
        with open(caminho, encoding="utf-8") as f:
            _config_cache[caminho] = json.load(f)
    config = _config_cache[caminho].get(str(codigo_curva))
    if not config:
        raise ErroTransformacao(f"curva {codigo_curva} sem configuração Murex (currency/type/generator) em curvas_murex.json")
    pendentes = [c for c in ("currency", "type", "generator") if not config.get(c)]
    if pendentes:
        raise ErroTransformacao(f"configuração Murex pendente para a curva {codigo_curva}: {', '.join(pendentes)}")
    return config


# Rótulo do vencimento (convenção de mercado, conforme o Alex): o pilar ganha o nome do prazo-padrão
# mais próximo, mesmo que em dias corridos ele caia um pouco antes ou depois.
# Ex.: 28, 30 ou 31 dias -> "1M" (e não "30D"); 360 ou 365 dias -> "1Y".
DIAS_MES = Decimal("30.4375")          # 365,25 / 12
TOLERANCIA_ON = 3                      # O/N pode cair numa sexta e vencer na segunda (3 dias)
TOLERANCIA_MES = 4                     # dias de folga para chamar de nM
TOLERANCIA_ANO = 7                     # dias de folga para chamar de nY (base 360 ou 365)


def rotulo_por_dias(dias):
    if dias <= TOLERANCIA_ON:
        return "O/N"
    anos = round(dias / Decimal("362.625"))
    if anos >= 1 and min(abs(dias - 360 * anos), abs(dias - Decimal("365.25") * anos)) <= TOLERANCIA_ANO:
        return f"{anos}Y"
    meses = round(dias / DIAS_MES)
    if 1 <= meses <= 11 and abs(dias - DIAS_MES * meses) <= TOLERANCIA_MES:
        return f"{meses}M"
    return f"{dias}D"                  # prazo fora do padrão: mantém em dias (ex.: 45D)


def rotulo_vencimento(pilar, campo_prazo, campo_vertice):
    """Rótulo do vencimento no padrão do Murex: O/N, 1M, 2M, 3M, 6M, 1Y, 2Y...
    Se o IM8 mandar o rótulo (campo CAMPO_VERTICE), ele é normalizado: "30D" vira "1M", "12M" vira "1Y", "ON" vira "O/N".
    Se não mandar, o rótulo sai do prazo em dias (campo CAMPO_PRAZO)."""
    original = str(pilar.get(campo_vertice) or "").strip()
    rotulo = original.upper().replace(" ", "")
    if rotulo:
        if rotulo in ("ON", "O/N", "O-N"):
            return "O/N"
        m = re.fullmatch(r"(\d+)([DWMY])", rotulo)
        if not m:
            return original                                # formato desconhecido: usa como veio
        n, unidade = int(m.group(1)), m.group(2)
        if unidade == "D":
            return rotulo_por_dias(n)
        if unidade == "M" and n % 12 == 0:
            return f"{n // 12}Y"
        return f"{n}{unidade}"
    return rotulo_por_dias(int(_numero(pilar.get(campo_prazo), campo_prazo)))


# ------------------------------------------------------------------------------------------------
# Taxa a partir do PU (a API de pontos devolve PU; o XML do Murex recebe taxa em %).
# Documentação IM8: Fator = 100000 / PU. A taxa sai do fator pela convenção de prazo da curva
# (cadastrocurvas -> curvaBase.prazo.nome, ex.: "DC - 360", "DU - 252").
# PENDENTE (confirmar com o Alex): capitalização exponencial x linear e a base de cada curva.
# ------------------------------------------------------------------------------------------------
FATOR_BASE = Decimal(100000)


def _convencao(curva):
    """'DC - 360' -> ('dias_corridos', 360); 'DU - 252' -> ('dias_uteis', 252)."""
    texto = str(curva.get("convencao_prazo") or os.getenv("CONVENCAO_PADRAO", "DC - 360")).upper()
    m = re.search(r"(DC|DU)\D*(\d{3})", texto)
    if not m:
        raise ErroTransformacao(f"convenção de prazo desconhecida: {texto!r}")
    return ("dias_uteis" if m.group(1) == "DU" else "dias_corridos"), Decimal(m.group(2))


def taxa_do_pilar(pilar, curva):
    """Taxa em % do pilar. Se o pilar já trouxer 'taxa' (CAMPO_TAXA), usa direto."""
    campo_taxa = os.getenv("CAMPO_TAXA", "taxa")
    if pilar.get(campo_taxa) not in (None, ""):
        return _numero(pilar[campo_taxa], campo_taxa)
    if pilar.get("pu") in (None, ""):
        raise ErroTransformacao(f"pilar sem PU nem taxa: {pilar}")
    campo_dias, base = _convencao(curva)
    pu, dias = _numero(pilar["pu"], "pu"), _numero(pilar.get(campo_dias), campo_dias)
    if pu <= 0 or dias <= 0:
        raise ErroTransformacao(f"pilar com PU ou {campo_dias} inválido: {pilar}")
    with localcontext() as ctx:
        ctx.prec = 34
        fator = FATOR_BASE / pu
        if os.getenv("CAPITALIZACAO", "exponencial").lower() == "linear":
            return (fator - 1) * base / dias * 100
        return (fator ** (base / dias) - 1) * 100


def formatar_taxa(taxa):
    """Arredonda (CASAS_DECIMAIS, padrão 6), tira zeros à direita e mantém ao menos 1 casa: 6 -> '6.0'."""
    casas = int(os.getenv("CASAS_DECIMAIS", "6"))
    texto = f"{taxa:.{casas}f}".rstrip("0")
    return texto + "0" if texto.endswith(".") else texto


def montar_bloco_curva(curva, pilares):
    campo_prazo = os.getenv("CAMPO_PRAZO", "dias_corridos")
    campo_vertice = os.getenv("CAMPO_VERTICE", "vertice_rotulo")
    config = obter_config_murex(curva["codigo_curva"])

    def chave_ordem(p):
        return _numero(p.get(campo_prazo), campo_prazo) if p.get(campo_prazo) not in (None, "") else Decimal(0)

    linhas = [f"<rtsh:currency xc:value={quoteattr(config['currency'])}>",
              f"<rtsh:type xc:value={quoteattr(config['type'])}>",
              f"<rtsh:generator xc:value={quoteattr(config['generator'])}>",
              "<rtsh:market>"]
    vistos = set()
    for p in sorted(pilares, key=chave_ordem):
        rotulo = rotulo_vencimento(p, campo_prazo, campo_vertice)
        if rotulo in vistos:
            raise ErroTransformacao(f"vencimento repetido na curva {curva['codigo_curva']}: {rotulo}")
        vistos.add(rotulo)
        valor = escape(formatar_taxa(taxa_do_pilar(p, curva)))
        linhas += [f"<rtsh:maturity xc:type=\"Fields\" xc:value={quoteattr(rotulo)}>",
                   f"<mp:ask xc:type=\"Field\" xc:keyFormat=\"N\">{valor}</mp:ask>",
                   f"<mp:bid xc:type=\"Field\" xc:keyFormat=\"N\">{valor}</mp:bid>",
                   "</rtsh:maturity>"]
    linhas += ["</rtsh:market>", "</rtsh:generator>", "</rtsh:type>", "</rtsh:currency>"]
    return "\n".join(linhas)


def gerar_xml(template, curva, pilares):
    if template.count(PALAVRA_CHAVE) != 1:
        raise ErroTransformacao("o template deve ter exatamente uma palavra-chave 'dadoslambda'")
    conteudo = template.replace(PALAVRA_CHAVE, montar_bloco_curva(curva, pilares))
    try:
        xml.dom.minidom.parseString(conteudo.encode("utf-8"))   # garante XML bem-formado
    except Exception as e:
        raise ErroTransformacao(f"XML gerado é inválido: {e}")
    return conteudo
```

### `app/tests/conftest.py`

```python
"""Configuração comum dos testes da Lambda de gravação. Nenhum teste acessa a AWS."""
import json
import os
import sys

APP = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
DADOS = os.path.join(os.path.dirname(os.path.abspath(__file__)), "dados")
if APP not in sys.path:
    sys.path.insert(0, APP)

os.environ.setdefault("LOG_JSON", "false")
os.environ.setdefault("AWS_REGION_NAME", "sa-east-1")
os.environ.setdefault("AWS_DEFAULT_REGION", "sa-east-1")

import pytest  # noqa: E402


def dados(nome):
    with open(os.path.join(DADOS, nome), encoding="utf-8") as f:
        return f.read() if nome.endswith(".xml") else json.load(f)


def mensagem(codigo):
    return next(m for m in dados("mensagem_teste.json") if m["curva"]["codigo_curva"] == codigo)


@pytest.fixture(autouse=True)
def saida_local(tmp_path, monkeypatch):
    """XML gravado numa pasta temporária; sem DynamoDB, sem bucket de template, config Murex padrão."""
    pasta = tmp_path / "saida"
    monkeypatch.setenv("DESTINO", "local")
    monkeypatch.setenv("SAIDA_DIR", str(pasta))
    for var in ("TABLE_NAME", "TEMPLATES_BUCKET", "CURVAS_MUREX_CONFIG", "CAPITALIZACAO", "CAMPO_TAXA"):
        monkeypatch.delenv(var, raising=False)
    return pasta


@pytest.fixture
def controle_local(tmp_path, monkeypatch):
    monkeypatch.setenv("TABLE_NAME", "local")
    monkeypatch.setenv("CONTROLE_LOCAL_ARQUIVO", str(tmp_path / "controle_local.json"))
```

### `app/tests/test_controle_service.py`

```python
from src import controle_service as controle


def test_desligado_sem_table_name():
    assert not controle.habilitado()
    assert controle.obter("pk", "sk") is None


def test_chave_do_guia():
    pk, sk = controle.chave("6475", "20261126", "2026-11-26T18:05:00Z")
    assert pk == "CURVE#6475#20261126"
    assert sk == "EVENT#2026-11-26T18:05:00Z"


def test_ciclo_de_status_local(controle_local):
    pk, sk = controle.chave("6475", "20261126", "2026-11-26T18:05:00Z")
    controle.atualizar(pk, sk, controle.RECEIVED, "cid-1", campos={"curveCode": "6475"}, contar_tentativa=True)
    controle.atualizar(pk, sk, controle.ERROR, "cid-1", erro="falhou")
    item = controle.obter(pk, sk)
    assert item["status"] == controle.ERROR
    assert item["lastError"] == "falhou"
    assert item["curveCode"] == "6475"
    controle.atualizar(pk, sk, controle.QUEUED, "cid-1")
    assert controle.obter(pk, sk)["status"] in controle.JA_ENFILEIRADA


def test_hash_e_payload():
    assert controle.hash_payload({"a": 1}) == controle.hash_payload({"a": 1})
    assert controle.hash_payload({"a": 1}) != controle.hash_payload({"a": 2})


class _TabelaFalsa:
    """Imita a Table do boto3 (get_item / update_item / query) para testar o caminho do DynamoDB real."""

    def __init__(self, condicional_falha=False):
        self.atualizacoes, self.itens, self.condicional_falha = [], {}, condicional_falha

    def get_item(self, Key):
        return {"Item": self.itens.get((Key["PK"], Key["SK"]))}

    def update_item(self, **parametros):
        self.atualizacoes.append(parametros)
        if self.condicional_falha:
            raise type("ConditionalCheckFailedException", (Exception,), {})("ConditionalCheckFailed")

    def query(self, KeyConditionExpression):
        return {"Items": list(self.itens.values())}


def _usar_tabela(monkeypatch, tabela):
    monkeypatch.setenv("TABLE_NAME", "murex-curves-capture-dev")
    monkeypatch.setattr(controle, "_tabela", lambda: tabela)


def test_dynamodb_update_item(monkeypatch):
    from decimal import Decimal
    tabela = _TabelaFalsa()
    _usar_tabela(monkeypatch, tabela)
    monkeypatch.setenv("TTL_DIAS", "30")
    assert controle.atualizar("P", "S", controle.CAPTURED, "cid", campos={"pillars": [{"pu": 99.5}], "nada": None},
                              erro="x", contar_tentativa=True)
    p = tabela.atualizacoes[0]
    assert p["Key"] == {"PK": "P", "SK": "S"}
    assert "#at = if_not_exists(#at, :zero) + :um" in p["UpdateExpression"]
    assert "ConditionExpression" in p
    assert Decimal("99.5") in [v[0]["pu"] for v in p["ExpressionAttributeValues"].values() if isinstance(v, list)]


def test_dynamodb_status_entregue_nao_volta(monkeypatch):
    _usar_tabela(monkeypatch, _TabelaFalsa(condicional_falha=True))
    assert controle.atualizar("P", "S", controle.ERROR, "cid") is False


def test_dynamodb_obter_e_versao_entregue(monkeypatch):
    from decimal import Decimal
    tabela = _TabelaFalsa()
    tabela.itens[("P", "S1")] = {"PK": "P", "SK": "S1", "status": "DELIVERED", "payloadHash": "h",
                                 "totalPillars": Decimal("3"), "fator": Decimal("1.5")}
    _usar_tabela(monkeypatch, tabela)
    item = controle.obter("P", "S1")
    assert item["totalPillars"] == 3 and item["fator"] == 1.5
    assert controle.versao_entregue_com_hash("P", "h", "S2") == "S1"
    assert controle.versao_entregue_com_hash("P", "outro", "S2") is None


def test_dynamodb_fora_do_ar_nao_derruba(monkeypatch):
    class _Quebrada:
        def __getattr__(self, nome):
            raise RuntimeError("dynamo fora")
    _usar_tabela(monkeypatch, _Quebrada())
    assert controle.obter("P", "S") is None
    assert controle.atualizar("P", "S", controle.RECEIVED, "cid") is False
    assert controle.versao_entregue_com_hash("P", "h", "S") is None


def test_payload_grande_nao_e_guardado(monkeypatch):
    monkeypatch.setattr(controle, "LIMITE_RAW_PAYLOAD", 10)
    assert controle.payload_para_item({"a": "x" * 50}) is None
    assert controle.payload_para_item({}) == "{}"
```

### `app/tests/test_entrega_e_template.py`

```python
import os

import pytest

from src import entrega_service, template_service
from src.entrega_service import ErroEntrega, entregar, nome_arquivo

CURVA = {"nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261126", "data_inclusao": "2026-11-26T18:05:00Z"}


def test_nome_do_arquivo_usa_data_de_execucao():
    assert nome_arquivo(CURVA) == "ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml"
    assert nome_arquivo(dict(CURVA, data_execucao="20261125")).startswith("ITLUP_KLm0_RM01_20261125_")
    with pytest.raises(ErroEntrega):
        nome_arquivo(dict(CURVA, nome_curva="nome/invalido"))


def test_gravacao_atomica_e_reprocessamento(saida_local):
    caminho, tamanho, h = entregar("a.xml", "<x/>")
    assert os.path.exists(caminho) and tamanho == 4
    assert entregar("a.xml", "<x/>")[2] == h                 # mesmo conteúdo: reprocessamento ok
    with pytest.raises(ErroEntrega):
        entregar("a.xml", "<y/>")                           # nunca sobrescreve com conteúdo diferente
    assert not [f for f in os.listdir(saida_local) if f.endswith(".tmp")]


def test_entrega_no_s3(monkeypatch):
    enviados = []

    class _S3:
        def put_object(self, **kwargs):
            enviados.append(kwargs)

    monkeypatch.setenv("DESTINO", "s3")
    monkeypatch.setenv("SAIDA_BUCKET", "bucket-murex")
    monkeypatch.setattr(entrega_service.boto3, "client", lambda *a, **k: _S3())
    caminho, _, _ = entregar("a.xml", "<x/>")
    assert caminho == "s3://bucket-murex/curvas_xml/a.xml" and enviados[0]["Body"] == b"<x/>"


def test_template_local_e_s3(monkeypatch):
    texto, origem = template_service.obter_template()
    assert template_service.PALAVRA_CHAVE in texto and origem.endswith("curva_template.xml")

    class _Corpo:
        def read(self):
            return b"<t>dadoslambda</t>"

    class _S3:
        def get_object(self, Bucket, Key):
            return {"Body": _Corpo()}

    monkeypatch.setenv("TEMPLATES_BUCKET", "bucket-templates")
    monkeypatch.setattr(template_service.boto3, "client", lambda *a, **k: _S3())
    template_service._cache.clear()
    texto, origem = template_service.obter_template()
    assert texto == "<t>dadoslambda</t>" and origem.startswith("s3://bucket-templates/")
```

### `app/tests/test_lambda_function.py`

```python
import json

import lambda_function
from src import controle_service as controle
from tests.conftest import dados, mensagem


def test_gatilho_sqs_entrega_itlup(saida_local):
    resultado = lambda_function.lambda_handler(dados("evento_teste_sqs.json"), None)
    assert resultado["batchItemFailures"] == []
    assert resultado["resultados"][0]["status"] == "ENTREGUE"
    assert len(list(saida_local.iterdir())) == 1


def test_so_as_mensagens_com_erro_voltam_para_a_fila():
    todas = dados("mensagem_teste.json")
    registros = [{"messageId": f"{i}-{m['curva']['codigo_curva']}", "body": json.dumps(m)} for i, m in enumerate(todas)]
    resultado = lambda_function.lambda_handler({"Records": registros}, None)
    falhas = {f["itemIdentifier"] for f in resultado["batchItemFailures"]}
    # mensagem_teste.json: 0 = ITLUP completa (entrega), 1 = CUD sem generator, 2 = ITLUP sem pilares (inválida)
    assert falhas == {"1-6464", "2-6475"}
    assert resultado["resultados"][0]["status"] == "ENTREGUE"


def test_mensagem_de_outro_fluxo_e_ignorada_e_json_invalido_falha():
    resultado = lambda_function.lambda_handler({"Records": [
        {"messageId": "p1", "body": json.dumps({"tipo": "PRECO"})},
        {"messageId": "x1", "body": "isto não é json"},
        {"messageId": "x2", "body": json.dumps({"curva": {"codigo_curva": "1"}})}]}, None)
    assert resultado["resultados"][0]["status"] == "IGNORADA"
    assert {f["itemIdentifier"] for f in resultado["batchItemFailures"]} == {"x1", "x2"}


def test_teste_pelo_console_mensagem_direta():
    resultado = lambda_function.lambda_handler(mensagem("6475"), None)
    assert resultado["resultados"][0]["status"] == "ENTREGUE"


def test_mensagem_leve_le_do_dynamodb_e_marca_delivered(controle_local):
    m = mensagem("6475")
    pk, sk = controle.chave("6475", "20261126", m["curva"]["data_inclusao"])
    controle.atualizar(pk, sk, controle.QUEUED, "cid-1", campos={
        "curveCode": "6475", "curveName": "ITLUP_KLm0_RM01", "executionDate": "20261126", "releaseDate": "20261126",
        "curveType": "BASE", "conventionPrazo": "DC - 360", "sourceEvent": m["curva"], "pillars": m["pilares"]})
    leve = {"tipo": "CURVA", "correlation_id": "cid-1", "pk": pk, "sk": sk, "curva": {"codigo_curva": "6475"}}
    primeiro = lambda_function.lambda_handler({"Records": [{"messageId": "1", "body": json.dumps(leve)}]}, None)
    assert primeiro["resultados"][0]["status"] == "ENTREGUE"
    item = controle.obter(pk, sk)
    assert item["status"] == controle.DELIVERED and item["deliveredFileHash"]
    segundo = lambda_function.lambda_handler({"Records": [{"messageId": "2", "body": json.dumps(leve)}]}, None)
    assert segundo["resultados"][0]["status"] == "JA_ENTREGUE"


def test_mensagem_leve_sem_registro_ou_sem_tabela(controle_local, monkeypatch):
    leve = json.dumps({"correlation_id": "c", "pk": "CURVE#1#2", "sk": "EVENT#x", "curva": {"codigo_curva": "1"}})
    assert lambda_function.lambda_handler({"Records": [{"messageId": "1", "body": leve}]}, None)["batchItemFailures"]
    monkeypatch.delenv("TABLE_NAME")
    assert lambda_function.lambda_handler({"Records": [{"messageId": "1", "body": leve}]}, None)["batchItemFailures"]


def test_erro_na_geracao_marca_error_no_dynamodb(controle_local):
    m = mensagem("6464")                                   # generator pendente
    pk, sk = controle.chave("6464", "20261126", m["curva"]["data_inclusao"])
    controle.atualizar(pk, sk, controle.QUEUED, "c", campos={"curveCode": "6464", "curveName": "CUD_KLm0_RM01",
                                                             "executionDate": "20261126", "sourceEvent": m["curva"],
                                                             "pillars": m["pilares"]})
    leve = json.dumps({"correlation_id": "c", "pk": pk, "sk": sk, "curva": {"codigo_curva": "6464"}})
    resultado = lambda_function.lambda_handler({"Records": [{"messageId": "1", "body": leve}]}, None)
    assert resultado["batchItemFailures"]
    assert controle.obter(pk, sk)["status"] == controle.ERROR


def test_brl_de_teste_em_dev_com_saida_em_tmp(monkeypatch, tmp_path):
    """Simula o primeiro teste na AWS: mensagem completa da captura (BRL_BRm0), config de teste, saída em /tmp."""
    from src import xml_curva_service
    monkeypatch.setenv("CURVAS_MUREX_CONFIG", "curvas_murex_dev_teste.json")
    monkeypatch.setenv("SAIDA_DIR", str(tmp_path / "curvas_xml"))
    xml_curva_service._config_cache.clear()
    m = mensagem("6475")
    m["curva"] = dict(m["curva"], codigo_curva="teste-BRL_BRm0", nome_curva="BRL_BRm0")
    resultado = lambda_function.lambda_handler({"Records": [{"messageId": "1", "body": json.dumps(m)}]}, None)
    assert resultado["batchItemFailures"] == []
    assert list((tmp_path / "curvas_xml").iterdir())[0].name.startswith("BRL_BRm0_")
    xml_curva_service._config_cache.clear()
```

### `app/tests/test_xml_curva_service.py`

```python
from decimal import Decimal

import pytest

from src.template_service import obter_template
from src.xml_curva_service import (ErroTransformacao, formatar_taxa, gerar_xml, obter_config_murex,
                                   rotulo_por_dias, taxa_do_pilar)
from tests.conftest import dados, mensagem


def test_itlup_igual_ao_xml_de_referencia_do_alex():
    m = mensagem("6475")
    xml = gerar_xml(obter_template()[0], m["curva"], m["pilares"])
    assert xml.strip() == dados("itlup_referencia_alex.xml").strip()


@pytest.mark.parametrize("dias,rotulo", [(1, "O/N"), (3, "O/N"), (30, "1M"), (91, "3M"), (365, "1Y"),
                                         (730, "2Y"), (45, "45D")])
def test_rotulos_de_vencimento(dias, rotulo):
    assert rotulo_por_dias(dias) == rotulo


def test_taxa_exponencial_dc360_e_du252():
    pilar = {"pu": 90000, "dias_corridos": 360, "dias_uteis": 252}
    assert float(taxa_do_pilar(pilar, {"convencao_prazo": "DC - 360"})) == pytest.approx(11.1111111, rel=1e-6)
    assert float(taxa_do_pilar(pilar, {"convencao_prazo": "DU - 252"})) == pytest.approx(11.1111111, rel=1e-6)


def test_taxa_linear_e_taxa_pronta(monkeypatch):
    monkeypatch.setenv("CAPITALIZACAO", "linear")
    assert float(taxa_do_pilar({"pu": 90000, "dias_corridos": 180}, {"convencao_prazo": "DC - 360"})) == \
        pytest.approx(22.2222222, rel=1e-6)
    assert taxa_do_pilar({"taxa": "10.5"}, {}) == Decimal("10.5")


def test_taxa_invalida():
    with pytest.raises(ErroTransformacao):
        taxa_do_pilar({"pu": 0, "dias_corridos": 30}, {"convencao_prazo": "DC - 360"})
    with pytest.raises(ErroTransformacao):
        taxa_do_pilar({"dias_corridos": 30}, {})
    with pytest.raises(ErroTransformacao):
        taxa_do_pilar({"pu": 99000, "dias_corridos": 30}, {"convencao_prazo": "XX"})


def test_formatar_taxa():
    assert formatar_taxa(Decimal("6")) == "6.0"
    assert formatar_taxa(Decimal("14.1234567")) == "14.123457"


def test_config_murex():
    assert obter_config_murex("6475")["generator"] == "UYU ITLUP CURVE"
    with pytest.raises(ErroTransformacao):
        obter_config_murex("6464")           # generator ainda pendente (Alex)
    with pytest.raises(ErroTransformacao):
        obter_config_murex("0000")


def test_config_de_teste_dev_por_nome_relativo(monkeypatch):
    from src import xml_curva_service
    monkeypatch.setenv("CURVAS_MUREX_CONFIG", "curvas_murex_dev_teste.json")
    xml_curva_service._config_cache.clear()
    assert obter_config_murex("teste-BRL_BRm0")["type"] == "TESTE"
    assert obter_config_murex("6475")["generator"] == "UYU ITLUP CURVE"
    xml_curva_service._config_cache.clear()
```

### `app/tests/dados/evento_teste_sqs.json`

```json
{
  "Records": [
    {
      "messageId": "teste-console-0001",
      "receiptHandle": "teste",
      "body": "{\"tipo\": \"CURVA\", \"correlation_id\": \"teste-0001\", \"curva\": {\"codigo_curva\": \"6475\", \"nome_curva\": \"ITLUP_KLm0_RM01\", \"tipo_curva\": \"BASE\", \"data_liberacao\": \"20261126\", \"data_inclusao\": \"2026-11-26T18:05:00Z\", \"convencao_prazo\": \"DC - 360\"}, \"pilares\": [{\"data_vencimento\": \"2034-10-15\", \"dias_corridos\": 2880, \"dias_uteis\": 1988, \"pu\": 55119.68427016047, \"fator\": 1.8142339043501359}, {\"data_vencimento\": \"2033-10-20\", \"dias_corridos\": 2520, \"dias_uteis\": 1740, \"pu\": 60079.60890766986, \"fator\": 1.664458238296452}, {\"data_vencimento\": \"2032-10-25\", \"dias_corridos\": 2160, \"dias_uteis\": 1491, \"pu\": 65341.29046434689, \"fator\": 1.5304258500153811}, {\"data_vencimento\": \"2031-10-31\", \"dias_corridos\": 1800, \"dias_uteis\": 1243, \"pu\": 70800.95620512792, \"fator\": 1.4124103029099666}, {\"data_vencimento\": \"2030-11-05\", \"dias_corridos\": 1440, \"dias_uteis\": 994, \"pu\": 76575.38326630939, \"fator\": 1.3059027031209998}, {\"data_vencimento\": \"2029-11-10\", \"dias_corridos\": 1080, \"dias_uteis\": 746, \"pu\": 82320.26157249945, \"fator\": 1.2147677629999998}, {\"data_vencimento\": \"2028-11-15\", \"dias_corridos\": 720, \"dias_uteis\": 497, \"pu\": 88165.92827701736, \"fator\": 1.1342249999999998}, {\"data_vencimento\": \"2027-11-21\", \"dias_corridos\": 360, \"dias_uteis\": 249, \"pu\": 94117.64705882352, \"fator\": 1.0625}, {\"data_vencimento\": \"2027-05-25\", \"dias_corridos\": 180, \"dias_uteis\": 124, \"pu\": 97059.93603072905, \"fator\": 1.0302912209661887}, {\"data_vencimento\": \"2027-02-24\", \"dias_corridos\": 90, \"dias_uteis\": 62, \"pu\": 98523.64233097389, \"fator\": 1.014984806023173}, {\"data_vencimento\": \"2027-01-25\", \"dias_corridos\": 60, \"dias_uteis\": 41, \"pu\": 99014.87870330039, \"fator\": 1.0099492249003459}, {\"data_vencimento\": \"2026-12-26\", \"dias_corridos\": 30, \"dias_uteis\": 21, \"pu\": 99507.78321306016, \"fator\": 1.004946515448806}, {\"data_vencimento\": \"2026-11-27\", \"dias_corridos\": 1, \"dias_uteis\": 1, \"pu\": 99983.81550201897, \"fator\": 1.0001618711778477}]}",
      "attributes": {
        "ApproximateReceiveCount": "1",
        "SentTimestamp": "1764180300000"
      },
      "messageAttributes": {
        "tipo": {
          "stringValue": "CURVA",
          "dataType": "String"
        }
      },
      "eventSource": "aws:sqs",
      "eventSourceARN": "arn:aws:sqs:sa-east-1:338890946726:murex-curves-queue-dev",
      "awsRegion": "sa-east-1"
    }
  ]
}
```

### `app/tests/dados/itlup_referencia_alex.xml`

```xml
<xc:XmlCache xmlns:xc="XmlCache">
<xc:XmlCacheArea xc:value="MarketParameters">
<mp:nickName xmlns:mp="mx.MarketParameters" xc:value="MXDEFAULT">
<mp:date xc:value="TODAY">
<rt:rate xmlns:rt="mx.MarketParameters.Rates">
<rtsh:sheet xmlns:rtsh="mx.MarketParameters.Rates.Sheet">
<rtsh:currency xc:value="UYU">
<rtsh:type xc:value="Dep.Gen.">
<rtsh:generator xc:value="UYU ITLUP CURVE">
<rtsh:market>
<rtsh:maturity xc:type="Fields" xc:value="O/N">
<mp:ask xc:type="Field" xc:keyFormat="N">6.0</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.0</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="1M">
<mp:ask xc:type="Field" xc:keyFormat="N">6.1</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.1</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="2M">
<mp:ask xc:type="Field" xc:keyFormat="N">6.12</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.12</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="3M">
<mp:ask xc:type="Field" xc:keyFormat="N">6.13</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.13</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="6M">
<mp:ask xc:type="Field" xc:keyFormat="N">6.15</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.15</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="1Y">
<mp:ask xc:type="Field" xc:keyFormat="N">6.25</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.25</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="2Y">
<mp:ask xc:type="Field" xc:keyFormat="N">6.5</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.5</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="3Y">
<mp:ask xc:type="Field" xc:keyFormat="N">6.7</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.7</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="4Y">
<mp:ask xc:type="Field" xc:keyFormat="N">6.9</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">6.9</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="5Y">
<mp:ask xc:type="Field" xc:keyFormat="N">7.15</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">7.15</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="6Y">
<mp:ask xc:type="Field" xc:keyFormat="N">7.35</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">7.35</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="7Y">
<mp:ask xc:type="Field" xc:keyFormat="N">7.55</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">7.55</mp:bid>
</rtsh:maturity>
<rtsh:maturity xc:type="Fields" xc:value="8Y">
<mp:ask xc:type="Field" xc:keyFormat="N">7.73</mp:ask>
<mp:bid xc:type="Field" xc:keyFormat="N">7.73</mp:bid>
</rtsh:maturity>
</rtsh:market>
</rtsh:generator>
</rtsh:type>
</rtsh:currency>
</rtsh:sheet>
</rt:rate>
</mp:date>
</mp:nickName>
</xc:XmlCacheArea>
</xc:XmlCache>
```

### `app/tests/dados/mensagem_teste.json`

```json
[
  {
    "correlation_id": "teste-0001",
    "curva": {
      "codigo_curva": "6475",
      "nome_curva": "ITLUP_KLm0_RM01",
      "tipo_curva": "BASE",
      "data_liberacao": "20261126",
      "data_inclusao": "2026-11-26T18:05:00Z",
      "convencao_prazo": "DC - 360"
    },
    "pilares": [
      {
        "data_vencimento": "2034-10-15",
        "dias_corridos": 2880,
        "dias_uteis": 1988,
        "pu": 55119.68427016047,
        "fator": 1.8142339043501359
      },
      {
        "data_vencimento": "2033-10-20",
        "dias_corridos": 2520,
        "dias_uteis": 1740,
        "pu": 60079.60890766986,
        "fator": 1.664458238296452
      },
      {
        "data_vencimento": "2032-10-25",
        "dias_corridos": 2160,
        "dias_uteis": 1491,
        "pu": 65341.29046434689,
        "fator": 1.5304258500153811
      },
      {
        "data_vencimento": "2031-10-31",
        "dias_corridos": 1800,
        "dias_uteis": 1243,
        "pu": 70800.95620512792,
        "fator": 1.4124103029099666
      },
      {
        "data_vencimento": "2030-11-05",
        "dias_corridos": 1440,
        "dias_uteis": 994,
        "pu": 76575.38326630939,
        "fator": 1.3059027031209998
      },
      {
        "data_vencimento": "2029-11-10",
        "dias_corridos": 1080,
        "dias_uteis": 746,
        "pu": 82320.26157249945,
        "fator": 1.2147677629999998
      },
      {
        "data_vencimento": "2028-11-15",
        "dias_corridos": 720,
        "dias_uteis": 497,
        "pu": 88165.92827701736,
        "fator": 1.1342249999999998
      },
      {
        "data_vencimento": "2027-11-21",
        "dias_corridos": 360,
        "dias_uteis": 249,
        "pu": 94117.64705882352,
        "fator": 1.0625
      },
      {
        "data_vencimento": "2027-05-25",
        "dias_corridos": 180,
        "dias_uteis": 124,
        "pu": 97059.93603072905,
        "fator": 1.0302912209661887
      },
      {
        "data_vencimento": "2027-02-24",
        "dias_corridos": 90,
        "dias_uteis": 62,
        "pu": 98523.64233097389,
        "fator": 1.014984806023173
      },
      {
        "data_vencimento": "2027-01-25",
        "dias_corridos": 60,
        "dias_uteis": 41,
        "pu": 99014.87870330039,
        "fator": 1.0099492249003459
      },
      {
        "data_vencimento": "2026-12-26",
        "dias_corridos": 30,
        "dias_uteis": 21,
        "pu": 99507.78321306016,
        "fator": 1.004946515448806
      },
      {
        "data_vencimento": "2026-11-27",
        "dias_corridos": 1,
        "dias_uteis": 1,
        "pu": 99983.81550201897,
        "fator": 1.0001618711778477
      }
    ]
  },
  {
    "correlation_id": "teste-0002",
    "curva": {
      "codigo_curva": "6464",
      "nome_curva": "CUD_KLm0_RM01",
      "tipo_curva": "BASE",
      "data_liberacao": "20261126",
      "data_inclusao": "2026-11-26T18:06:00Z",
      "convencao_prazo": "DC - 360"
    },
    "pilares": [
      {
        "data_vencimento": "2026-12-26",
        "dias_corridos": 30,
        "dias_uteis": 21,
        "pu": 99160.19720749077,
        "fator": 1.008469152100938
      }
    ]
  },
  {
    "correlation_id": "teste-0003",
    "curva": {
      "codigo_curva": "6475",
      "nome_curva": "ITLUP_KLm0_RM01",
      "tipo_curva": "BASE",
      "data_liberacao": "20261126",
      "data_inclusao": "2026-11-26T18:07:00Z",
      "convencao_prazo": "DC - 360"
    },
    "pilares": []
  }
]
```
