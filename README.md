# Obter Dados Curvas (`obterdadoscurva`)

Lambda que captura as curvas do IM8 e envia para a Lambda de gravar dados Murex. Segue o *Guia de Captura de Curvas IM8 v1.0* e o padrão da `obterdadospreco`: `requests` (com retry), `loguru` (logs em JSON), `boto3` (Secrets Manager e SQS), credencial no `InfraSecretsMX3` e token no STS.

**Escopo (definido com o Alex):** CUD `CUD_KLm0_RM01` (6464), CUI `CUI_KLm0_RM01` (6453) e ITLUP `ITLUP_KLm0_RM01` (6475). Outras curvas que chegarem são marcadas como `IGNORADA`, sem chamar a API.

**Fluxo:** evento do Connector (Kafka) → valida e filtra as 3 curvas → credenciais (`InfraSecretsMX3`) → token (STS) → `cadastrocurvas` (tipo e convenção de prazo, ex.: `DC - 360`) → pontos (`pontoscurvas` com `filtro_vertices=true`, ou `pontotransferencias`) → mantém só os vértices (`indicadorVertice = 1`), calcula o Fator = 100000 / PU → guarda JSON bruto, hash e pilares no DynamoDB → publica na SQS uma mensagem leve com as chaves do registro (PK/SK).

**Formato dos pontos (documentação IM8):** a API devolve **PU** (`valorPonto`), não taxa. Cada pilar enviado para a gravação tem `data_vencimento`, `dias_corridos`, `dias_uteis`, `pu` e `fator`. A conversão para taxa (%) é feita na Lambda de gravação.

## Como testar (dentro da pasta da Lambda)

- `python teste_local.py`: simulado, sem rede e sem credencial. Gera `mensagens_sqs.json` para a Lambda de gravar.
- `python teste_local.py rede`: só testa se a máquina alcança o STS e a API de curvas.
- `python teste_real.py`: chama o STS e a API de curvas **de verdade** em DEV, com o código da Lambda (só funciona na VDI). Pede o client secret na hora (não salva) e grava as respostas em `respostas_reais`.

Se o pip estiver bloqueado, os testes usam substitutos locais. Instalar: `pip install -r requirements.txt`.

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
| `CURVAS_PERMITIDAS` | opcional; padrão `6464,6453,6475` (no StackSpot use `;`) |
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
AWS_REGION_NAME=sa-east-1,SECRET_MANAGER_NAME=InfraSecretsMX3,AWS_LAMBDA_CLIENT_ID=<PENDENTE>,AWS_LAMBDA_SECRET_ID=<PENDENTE>,URLSts=https://des-sts-int.mbi.cloud.ihf,URL_IM8_CURVAS=https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf,CA_CERT_PATH=/opt/certs/ca_bundle.crt,CURVAS_PERMITIDAS=6464;6453;6475,FILTRO_VERTICES=true,ACCEPT_ENCODING=gzip,FILA_CURVAS_URL=<PENDENTE>,TABLE_NAME=murex-curves-capture-dev,LOG_JSON=true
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
  evento do Connector -> valida e filtra as curvas do escopo (CUD, CUI, ITLUP)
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

# Curvas do escopo Murex Uruguai (definidas com o Alex em 27/11/2026). Pode ser sobrescrito pela variável CURVAS_PERMITIDAS.
CURVAS_PADRAO = {
    "6464": "CUD_KLm0_RM01",
    "6453": "CUI_KLm0_RM01",
    "6475": "ITLUP_KLm0_RM01",
}


def curvas_permitidas():
    valor = os.getenv("CURVAS_PERMITIDAS")
    if valor:
        # aceita vírgula, ponto e vírgula ou barra: 6464;6453;6475 (a linha de variáveis do StackSpot já usa vírgula)
        return {c.strip() for c in valor.replace(";", ",").replace("|", ",").split(",") if c.strip()}
    return set(CURVAS_PADRAO)


def esta_no_escopo(codigo_curva):
    return str(codigo_curva).strip() in curvas_permitidas()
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
    """Mantém só os vértices (indicadorVertice = 1), com prazo > 0 e PU > 0, e calcula o Fator = 100000 / PU.
    Devolve (pontos_normalizados, pilares)."""
    pontos = extrair_pontos(resposta)
    pilares = []
    for p in pontos:
        if not p["vertice"]:
            continue                                               # ponto interpolado
        try:
            pu, dias = float(p["pu"]), int(p["dias_corridos"])
        except (TypeError, ValueError):
            logger.warning("Vértice com PU/prazo inválido, descartado.", ponto=p)
            continue
        if pu <= 0 or dias <= 0:
            logger.warning("Vértice com PU ou prazo zerado, descartado.", ponto=p)
            continue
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


def publicar_mensagem(mensagem):
    """Envia a mensagem para a SQS de curvas, que aciona a Lambda de gravar dados.
    Com DynamoDB: mensagem leve (correlation_id + PK/SK). Sem DynamoDB: curva + pilares completos.
    Se FILA_CURVAS_URL não estiver configurada (teste local / fila ainda não criada), só registra no log.
    Erro no envio é propagado para quem chamou (a captura marca a curva como ERROR)."""
    url_fila = os.getenv("FILA_CURVAS_URL")
    if not url_fila:
        logger.info("Fila de curvas não configurada: mensagem não enviada.",
                    codigo_curva=mensagem["curva"]["codigo_curva"])
        return False

    sqs = boto3.client("sqs", region_name=os.getenv("AWS_REGION_NAME", "sa-east-1"))
    sqs.send_message(QueueUrl=url_fila, MessageBody=json.dumps(mensagem, ensure_ascii=False, default=str),
                     MessageAttributes={"correlationId": {"DataType": "String",
                                                          "StringValue": mensagem["correlation_id"]}})
    logger.info("Mensagem enviada para a fila de curvas.", codigo_curva=mensagem["curva"]["codigo_curva"],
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

  python teste_local.py            -> SIMULADO: roda o código inteiro com STS e IM8 de mentira
                                      e salva mensagens_sqs.json para a Lambda de gravar dados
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
def modo_simulado():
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
                                                 "prazo": {"codigo": 2, "nome": "DC - 360"}}}]}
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

    evento_arq = next((f for f in ("evento_teste_3_curvas.json", "evento_teste_console.json")
                       if os.path.exists(os.path.join(PASTA, f))), None)
    if not evento_arq:
        print("Coloque evento_teste_3_curvas.json ou evento_teste_console.json nesta pasta.")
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
        modo_simulado()
```

### `teste_real.py`

```python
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
    for codigo, nome in CURVAS_PADRAO.items():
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
        "codigo_curva": "2361",
        "nome_curva": "BRL_KLm0_RM01",
        "data_liberacao": "20261126",
        "data_inclusao": "2026-11-26T18:05:00Z"
      }
    }
  }
]
```
