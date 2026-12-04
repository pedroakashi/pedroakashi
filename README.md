{"tipo": "CURVA", "correlation_id": "teste-manual-pedro", "pk": "CURVE#6475#20261202", "sk": "EVENT#2026-12-02T18:05:00Z", "curva": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01"}}





# Gravar Dados Murex — Curvas (`gravardadosmurex`)

Lambda que transforma as curvas capturadas no XML de curvas do Murex, **no formato enviado pelo Alex**. Segue o padrão da `enviardadospreco`: template com a palavra-chave `dadoslambda` (no S3 `templates-xml-murex/` ou no pacote), `loguru` e `boto3`.

**Fluxo:** mensagem da SQS (enviada pela captura, com as chaves PK/SK) → lê a curva e os pilares no DynamoDB → valida → configuração Murex da curva (`curvas_murex.json`) → template → converte o PU de cada pilar em taxa (%) → troca o `dadoslambda` pelo bloco `currency / type / generator / market / maturity` (`mp:ask` e `mp:bid`) → valida o XML → grava de forma atômica, sem sobrescrever. Erros voltam em `batchItemFailures` (só a mensagem com erro volta para a fila).

## Configuração das curvas (`curvas_murex.json`)

Uma entrada por curva do escopo (38 curvas, as mesmas do `curvas_escopo.py` da captura), com o `currency`, o `type` e o `generator` que vão no XML.

| Situação | Curvas |
|---|---|
| ✅ completa | 6475 `ITLUP_KLm0_RM01` (UYU / Dep.Gen. / `UYU ITLUP CURVE`, do exemplo do Alex) |
| ⚠️ currency/type supostos, falta o generator | 6464 `CUD_KLm0_RM01` e 6453 `CUI_KLm0_RM01` (Alex: "só o generator muda") |
| ⏳ pendente (tudo `null`) | as demais |

Enquanto uma curva estiver pendente, ela é capturada normalmente, mas a gravação dá erro "configuração Murex pendente" (status `ERROR` no DynamoDB) e não gera arquivo. Quando o Alex passar os valores, é só preencher o JSON, sem mudar código.

**Taxa a partir do PU:** a API de curvas devolve PU. Pela documentação IM8, `Fator = 100000 / PU`. A taxa sai do fator pela convenção de prazo da curva (vem do cadastro, ex.: `DC - 360` usa dias corridos e base 360; `DU - 252` usa dias úteis e base 252):

- exponencial (padrão): `taxa % = (Fator ^ (base / dias) − 1) × 100`
- linear (`CAPITALIZACAO=linear`): `taxa % = (Fator − 1) × base / dias × 100`

**Pendente com o Alex:** confirmar a capitalização (exponencial ou linear) e se a taxa do XML segue a convenção da própria curva. Com as taxas do exemplo dele convertidas em PU (exponencial, DC-360), o XML gerado é idêntico ao dele.

**Vencimento:** usa a convenção de mercado (prazo-padrão mais próximo): até 3 dias = `O/N`; ≈30,4 dias × n (folga de 4) = `nM`; 360 a 365 por ano (folga de 7) = `nY`; fora do padrão = `nD`. Se o pilar trouxer um rótulo pronto (`vertice_rotulo`), ele é normalizado (`30D` → `1M`, `12M` → `1Y`, `ON` → `O/N`).

## Como testar (dentro da pasta da Lambda)

- `python teste_local.py`: usa `mensagem_teste.json` (ITLUP gera o XML igual ao do Alex; CUD dá erro de configuração pendente; a 3ª, sem pilares, dá erro proposital).
- `python teste_local.py ..\obterdadoscurva\mensagens_sqs.json`: fluxo completo com as mensagens geradas pela captura.

Os XMLs saem na pasta `saida`. Se o pip estiver bloqueado, o teste usa substitutos locais.

- **Teste no console da AWS:** use o `evento_teste_sqs.json` (formato do gatilho SQS, com a ITLUP completa). A Lambda também aceita a mensagem direta (o mesmo JSON que a captura publica).

## Variáveis de ambiente

| Chave | Valor |
|---|---|
| `DESTINO` | `local` (teste), `s3` ou `efs` |
| `SAIDA_DIR` | pasta de saída para `local`/`efs` (padrão: `saida`) |
| `SAIDA_BUCKET` / `SAIDA_PREFIX` | bucket e prefixo quando `DESTINO=s3` (prefixo padrão `curvas_xml/`) |
| `TEMPLATES_BUCKET` | bucket dos templates (vazio = usa o `curva_template.xml` da pasta) |
| `TEMPLATES_PREFIX` / `TEMPLATE_CURVA` | padrão `templates-xml-murex/` e `curva_template.xml` |
| `TEMPLATE_VERSAO` | versão no nome do arquivo (padrão `v1`) |
| `CURVAS_MUREX_CONFIG` | opcional: caminho de outro arquivo de configuração |
| `CAMPO_PRAZO` | campo do prazo usado no rótulo do vencimento (padrão `dias_corridos`) |
| `CAMPO_TAXA` | se o pilar já trouxer a taxa nesse campo (padrão `taxa`), ela é usada direto, sem converter o PU |
| `CONVENCAO_PADRAO` | convenção quando a mensagem não trouxer (padrão `DC - 360`) |
| `CAPITALIZACAO` | `exponencial` (padrão) ou `linear` |
| `CASAS_DECIMAIS` | casas da taxa no XML (padrão 6, sem zeros à direita) |
| `AWS_REGION_NAME` | `sa-east-1` |
| `TABLE_NAME` | tabela do DynamoDB (`murex-curves-capture-dev`); vazio = desligado; `local` = arquivo JSON (só teste) |
| `TABLE_PK` / `TABLE_SK` | nomes das chaves da tabela (padrão `PK` e `SK`) |
| `RAW_PAYLOAD_MAX_BYTES` | tamanho máximo do `rawPayload` guardado no item (padrão 300000) |
| `TTL_DIAS` | opcional: grava `ttl` = agora + N dias (só se aprovado) |
| `LOG_JSON` | `true` na AWS; `false` deixa o log legível no teste local |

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

| Input | Valor |
|---|---|
| function_name | `lambdagravardadosmurex` (sugestão) |
| runtime / handler | igual à captura / `lambda_function.lambda_handler` |
| memory_size / timeout | `256` / `100` |
| layers | nenhuma obrigatória (só Datadog, se o time usar) |
| VPC | `vpc-product-mx3` (se o destino for EFS, precisa alcançar o EFS) |
| role | `<PENDENTE>` (ver Permissões) |
| bibliotecas | `loguru` do `requirements.txt` (a mesma da `enviardadospreco`) |

**environment_variables (desenvolvimento):**
```
AWS_REGION_NAME=sa-east-1,DESTINO=<PENDENTE: efs ou s3>,SAIDA_DIR=<PENDENTE: pasta do EFS>,TEMPLATES_BUCKET=,TEMPLATES_PREFIX=templates-xml-murex/,TEMPLATE_CURVA=curva_template.xml,TEMPLATE_VERSAO=v1,CAMPO_PRAZO=dias_corridos,CONVENCAO_PADRAO=DC - 360,CAPITALIZACAO=exponencial,CASAS_DECIMAIS=6,TABLE_NAME=murex-curves-capture-dev,LOG_JSON=true
```
- `TEMPLATES_BUCKET` vazio = usa o `curva_template.xml` que vai junto no pacote. Para o primeiro deploy, não precisa do bucket.
- Se o destino for S3 em vez de EFS: `DESTINO=s3,SAIDA_BUCKET=<bucket>,SAIDA_PREFIX=curvas_xml/` (sem `SAIDA_DIR`).

**Gatilho:** SQS de curvas → esta Lambda (`<PENDENTE>`: SQS do Uruguai ou fila própria). Configuração do gatilho:
- **Report batch item failures** ligado (o código devolve `batchItemFailures`: só a mensagem com erro volta para a fila);
- batch size `10`;
- visibility timeout da fila ≥ 6 × timeout da Lambda (600 s);
- DLQ na fila (redrive) para mensagens que falham várias vezes.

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
# Lambda de gravar dados de curvas (gravardadosmurex) — mesmo padrão da enviardadospreco
loguru>=0.7
# boto3 já vem no runtime Python da AWS Lambda (não precisa empacotar).
# Para testar fora da AWS lendo templates / gravando no S3, instale também:
# boto3>=1.28
```

### `lambda_function.py`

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

import controle_service as controle
from entrega_service import ErroEntrega, entregar, nome_arquivo
from logger_config import logger
from mensagem_model import MensagemInvalida, ler_mensagem
from template_service import obter_template
from xml_curva_service import ErroTransformacao, gerar_xml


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
             "data_liberacao": str(item.get("executionDate") or evento.get("data_liberacao") or ""),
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

### `curvas_murex.json`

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

### `mensagem_model.py`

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

### `template_service.py`

```python
import os

import boto3

from logger_config import logger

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

### `xml_curva_service.py`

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

from template_service import PALAVRA_CHAVE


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
    caminho = os.getenv("CURVAS_MUREX_CONFIG") or os.path.join(os.path.dirname(os.path.abspath(__file__)), "curvas_murex.json")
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

### `entrega_service.py`

```python
import errno
import hashlib
import os
import re
import uuid
from datetime import datetime

import boto3

from logger_config import logger


class ErroEntrega(Exception):
    pass


def nome_arquivo(curva):
    """Guia, seção 8: {nomeCurva}_{dataExecucao}_{versao}_{timestampUTC}.xml.
    O timestamp vem da data_inclusao do evento, então reprocessar gera o MESMO nome (não duplica)."""
    versao = os.getenv("TEMPLATE_VERSAO", "v1")
    inclusao = datetime.fromisoformat(curva["data_inclusao"].replace("Z", "+00:00"))
    carimbo = inclusao.strftime("%Y%m%dT%H%M%SZ")
    nome = f"{curva['nome_curva']}_{curva['data_liberacao']}_{versao}_{carimbo}.xml"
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

### `curva_template.xml`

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

### `teste_local.py`

```python
r"""
Teste local da Lambda de gravar dados Murex (curvas), sem AWS.

  python teste_local.py                                         -> usa mensagem_teste.json
  python teste_local.py ..\obterdadoscurva\mensagens_sqs.json             -> usa as mensagens geradas pela captura (fluxo completo)

Gera os XMLs na pasta 'saida'. mensagem_teste.json: 1ª = curva ITLUP (exemplo do Alex), 2ª = CUD, configuração Murex ainda pendente (erro esperado),
3ª = sem pilares (erro proposital).
Rodar duas vezes mostra a idempotência: o mesmo arquivo não é duplicado nem sobrescrito.

Instale as bibliotecas com:  pip install -r requirements.txt
Se o pip estiver bloqueado, o teste roda mesmo assim usando substitutos locais.
"""
import json
import os
import sys

PASTA = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, PASTA)
os.environ.setdefault("LOG_JSON", "false")
os.environ.setdefault("DESTINO", "local")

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

args = sys.argv[1:]
arquivos = [a for a in args if a.lower().endswith(".json")]
ARQUIVO_MENSAGENS = arquivos[0] if arquivos else os.path.join(PASTA, "mensagem_teste.json")

os.environ.setdefault("TABLE_NAME", "local")                        # controle em arquivo (não usa AWS)
os.environ.setdefault("CONTROLE_LOCAL_ARQUIVO",                      # mesmo arquivo da captura no fluxo completo
                      os.path.join(os.path.dirname(os.path.abspath(ARQUIVO_MENSAGENS)), "controle_local.json"))

import lambda_function  # noqa: E402

print(f"Mensagens de entrada: {ARQUIVO_MENSAGENS}")
with open(ARQUIVO_MENSAGENS, encoding="utf-8") as f:
    mensagens = json.load(f)

evento = {"Records": [{"messageId": f"msg-{i}", "body": json.dumps(m)} for i, m in enumerate(mensagens, 1)]}
resultado = lambda_function.lambda_handler(evento, None)

print("\n=== RESULTADO ===")
print(json.dumps(resultado, indent=2, ensure_ascii=False))

if os.getenv("TABLE_NAME") == "local":
    print(f"\nControle (simulando o DynamoDB) em: {os.environ['CONTROLE_LOCAL_ARQUIVO']}")

for r in resultado["resultados"]:
    if r.get("status") == "ENTREGUE":
        with open(r["arquivo"], encoding="utf-8") as f:
            print(f"\n===== {os.path.basename(r['arquivo'])} =====\n{f.read()}")
```

### `mensagem_teste.json`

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

### `evento_teste_sqs.json`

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
