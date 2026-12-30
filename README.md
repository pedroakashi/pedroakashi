# Correções finais da recepção SFTP (dev): o que estava errado e como corrigir

Hoje a fila, a Lambda e o gatilho estão em dev, e o teste com mensagem manual funcionou. Mas há **2 problemas** que fariam o **primeiro arquivo real** do cliente **não ser capturado**:

| # | Problema | Onde | O que aconteceria |
|---|---|---|---|
| 1 | O filtro do SNS está com a pasta de **outra sigla** (`"VU/"`) | Repositório **da SQS**, `infra/main.tf` | A fila **nunca** receberia aviso dos arquivos da pasta `MX3/`. A Lambda não rodaria |
| 2 | A Lambda só entendia o formato de mensagem do **S3** (`"Records"`), mas o SNS do FTF (`sfg_eventbridge`) manda no formato do **EventBridge** (`"detail"`) | Repositório **da Lambda**, `app/lambda_function.py` | A Lambda rodaria, mas daria `Formato de mensagem não reconhecido` e a mensagem ficaria voltando para a fila |

Ordem: **corrija o 1 e o 2** (podem ser em paralelo, são repositórios diferentes) e **depois teste** (Passo 3).

## Valores usados (mantenha iguais)

| O quê | Valor |
|---|---|
| Repositório da SQS | `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp` |
| Repositório da Lambda | `itau-mx3-app-lambdacaptura-sftp` |
| Fila | `mx3-captura-sftp-dev` |
| Lambda | `mx3-captura-sftp-dev` |
| Bucket da Hubble | `b2b-receive-dev`, pasta `MX3/` |
| Bucket de entrada (nosso) | `mx3-sftp-entrada-dev` |
| Tópico SNS da Hubble | `arn:aws:sns:sa-east-1:645236067732:sfg_eventbridge` |

---

## Passo 1: Corrigir o filtro do SNS (repositório **da SQS**)

**O erro:** no `filter_policy` da inscrição no SNS, o prefixo dos arquivos está com a sigla do exemplo do template:

```
"object": {
  "key": [
    {"prefix": "VU/"}
  ]
}
```

**Como corrigir:**

1. VS Code → **File** → **Open Folder** → `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp`.
   Confira no topo do VS Code que é o repositório **da SQS**.
2. Abra `infra/main.tf`.
3. Vá até a linha 33 (dentro de `resource "aws_sns_topic_subscription" "user_updates_sqs_target"`) e troque:

   **De:**
   ```
             {"prefix": "VU/"}
   ```
   **Para:**
   ```
             {"prefix": "MX3/"}
   ```
4. O bloco inteiro do `filter_policy` tem que ficar assim:

```hcl
  filter_policy = <<EOF
  {
    "detail": {
      "bucket": {
        "name": [{"prefix": "b2b-receive-"}]
      },
      "object": {
        "key": [
          {"prefix": "MX3/"}
        ]
      }
    }
  }
  EOF
```

5. **Ctrl+S**.
6. Confira com **Ctrl+F**: `VU/` → *No results*.

**Subir:**

1. GitHub Desktop → **Current repository:** `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp`.
2. **Summary:**
   ```
   fix: filtro do sns para a pasta MX3
   ```
3. **Commit** → **Push origin** → **Create Pull Request** (base `develop`) → aprovação → **Merge**.
4. Aba **Actions** → esteira verde. No **Plan** deve aparecer `1 to change` (`aws_sns_topic_subscription.user_updates_sqs_target`). A fila **não** é recriada.

**Conferir:** **SQS** → `mx3-captura-sftp-dev` → aba **Assinaturas do SNS** → clique na assinatura → **Política de filtro de assinatura** → tem que aparecer `"prefix": "MX3/"`.

> Se o Danillo disser que a pasta no bucket deles é `mx3/` (minúsculo), troque aqui para `"mx3/"` **e** o `SFG_PREFIX` no `terraform.tfvars` da Lambda para `"mx3"`. O S3 diferencia maiúsculas de minúsculas.

---

## Passo 2: Lambda entender o formato EventBridge (repositório **da Lambda**)

**O erro:** o `filter_policy` acima (`"detail": {"bucket": ..., "object": ...}`) mostra que o SNS `sfg_eventbridge` publica **eventos do EventBridge**:

```json
{
  "detail-type": "Object Created",
  "source": "aws.s3",
  "detail": {
    "bucket": { "name": "b2b-receive-dev" },
    "object": { "key": "MX3/arquivo-do-cliente.csv" }
  }
}
```

O código anterior só procurava `"Records": [{"s3": ...}]` (formato de notificação do S3). Com o arquivo real, o log mostraria:
```
[ERROR] mensagem ...: Formato de mensagem não reconhecido: {"version": "0", "detail-type": "Object Created", ...}
```

**O que mudou no código:** só a função `extrair_arquivos`. Agora ela aceita:
1. evento do **EventBridge** (com ou sem o envelope do SNS), que é o formato do FTF;
2. notificação do **S3** (formato antigo, continua funcionando).

O resto é igual: copia de `b2b-receive-dev/MX3/...` para `mx3-sftp-entrada-dev/MX3/...`, transformadora opcional, modo `listar`.

### 2.1 `app/lambda_function.py`

VS Code → repositório `itau-mx3-app-lambdacaptura-sftp` → `app/lambda_function.py` → **Ctrl+A** → **Delete** → cole → **Ctrl+S**:

```python
"""
Lambda de captura - recepção SFTP (FTF / Squad Hubble)

Acionada pela SQS (assíncrona). Para cada arquivo novo em
b2b-receive-<amb>/SUA-SIGLA/ :
  1. assume a role cross-account na Conta Hubble
  2. copia o arquivo para o nosso bucket de entrada
  3. (opcional) invoca a Lambda transformadora (síncrona) passando bucket/key
     -> só se a variável TRANSFORMADORA_FUNCTION estiver preenchida.
        Vazia/ausente = fase 1: só copia para o bucket de entrada.
"""
import json
import os
import urllib.parse

import boto3
from boto3.s3.transfer import TransferConfig

# ---- configuração (variáveis de ambiente - ver Passo 6) ----
HUBBLE_ROLE_ARN = os.environ["HUBBLE_ROLE_ARN"]          # role criada na Conta Hubble
SFG_BUCKET_RECEIVE = os.environ["SFG_BUCKET_RECEIVE"]    # b2b-receive-<amb>
SFG_PREFIX = os.environ["SFG_PREFIX"]                    # SUA-SIGLA
BUCKET_ENTRADA = os.environ["BUCKET_ENTRADA"]            # sua-sigla-sftp-entrada-<amb>
TRANSFORMADORA = os.environ.get("TRANSFORMADORA_FUNCTION", "").strip()  # vazio = não chama a transformadora

sts = boto3.client("sts")
ls3 = boto3.client("s3")          # S3 da nossa conta
lambda_client = boto3.client("lambda")

# cópia em partes (multipart) para arquivos grandes
transfer_config = TransferConfig(
    multipart_threshold=64 * 1024 * 1024,
    multipart_chunksize=64 * 1024 * 1024,
    max_concurrency=10,
)


def cliente_s3_hubble():
    """Assume a role da Conta Hubble e devolve um client S3 com essas credenciais."""
    login = sts.assume_role(
        RoleArn=HUBBLE_ROLE_ARN,
        RoleSessionName="captura_sftp_lambda",
    )
    cred = login["Credentials"]
    return boto3.client(
        "s3",
        aws_access_key_id=cred["AccessKeyId"],
        aws_secret_access_key=cred["SecretAccessKey"],
        aws_session_token=cred["SessionToken"],
    )


def extrair_arquivos(record):
    """
    Lê a mensagem da SQS e devolve [(bucket, key), ...].

    Formatos aceitos:
      1. FTF / Hubble (SNS "sfg_eventbridge"): evento do EventBridge
         {"detail-type": "Object Created", "source": "aws.s3",
          "detail": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/arquivo.txt"}}}
         - pode chegar dentro do envelope do SNS (Type=Notification / Message)
      2. Evento de notificação do S3 ({"Records": [{"s3": {...}}]})
    Se não reconhecer, loga o JSON bruto e devolve erro (a mensagem volta para a fila).
    """
    body = json.loads(record["body"])

    # envelope do SNS
    if isinstance(body, dict) and body.get("Type") == "Notification" and "Message" in body:
        body = json.loads(body["Message"])

    if body.get("Event") == "s3:TestEvent":
        print("[INFO] s3:TestEvent recebido - ignorando")
        return []

    arquivos = []

    # 1. formato EventBridge (o que o SNS do FTF publica)
    detail = body.get("detail")
    if isinstance(detail, dict) and "bucket" in detail and "object" in detail:
        bucket = detail["bucket"]["name"]
        key = urllib.parse.unquote_plus(detail["object"]["key"])
        arquivos.append((bucket, key))

    # 2. formato de notificação do S3
    for r in body.get("Records", []):
        if "s3" in r:
            bucket = r["s3"]["bucket"]["name"]
            key = urllib.parse.unquote_plus(r["s3"]["object"]["key"])
            arquivos.append((bucket, key))

    if not arquivos:
        raise ValueError("Formato de mensagem não reconhecido: " + json.dumps(body)[:2000])

    return arquivos


def copiar_para_entrada(rs3, bucket, key):
    """Copia o arquivo do bucket da Hubble para o nosso bucket de entrada (mesma key)."""
    response = rs3.get_object(Bucket=bucket, Key=key)
    print("[INFO] recebendo arquivo '{0}' modificado em {1} ({2} bytes)".format(
        key, response["LastModified"], response["ContentLength"]))

    ls3.upload_fileobj(
        Fileobj=response["Body"],
        Bucket=BUCKET_ENTRADA,
        Key=key,
        Config=transfer_config,
    )
    # metadados gravados pelo FTF (ex.: mailbox / product), se existirem
    return response.get("Metadata", {})


def chamar_transformadora(key, metadata):
    """Invoca a transformadora de forma SÍNCRONA (RequestResponse)."""
    resp = lambda_client.invoke(
        FunctionName=TRANSFORMADORA,
        InvocationType="RequestResponse",
        Payload=json.dumps({"bucket": BUCKET_ENTRADA, "key": key, "metadata": metadata}),
    )
    payload = json.loads(resp["Payload"].read() or "{}")
    if resp.get("FunctionError"):
        raise RuntimeError("Transformadora falhou: {0}".format(payload))
    print("[INFO] transformadora OK: {0}".format(payload))


def listar_hubble(rs3, prefixo=None):
    """
    DIAGNÓSTICO: lista o que existe no bucket da Hubble (não copia nada).
    Acionado por um evento de teste {"acao": "listar"} (opcional: "prefixo": "mx3/").
    """
    prefixo = prefixo or (SFG_PREFIX + "/")
    resultado = {"bucket": SFG_BUCKET_RECEIVE, "prefixo_consultado": prefixo}

    # pastas no primeiro nível do bucket (mostra se é MX3/ ou mx3/)
    try:
        resp = rs3.list_objects_v2(Bucket=SFG_BUCKET_RECEIVE, Delimiter="/", MaxKeys=100)
        resultado["pastas_na_raiz"] = [p["Prefix"] for p in resp.get("CommonPrefixes", [])]
    except Exception as e:
        resultado["pastas_na_raiz"] = "erro: {0}".format(e)

    # arquivos dentro do prefixo da sigla
    try:
        resp = rs3.list_objects_v2(Bucket=SFG_BUCKET_RECEIVE, Prefix=prefixo, MaxKeys=50)
        arquivos = [
            {"key": o["Key"], "tamanho_bytes": o["Size"], "modificado": str(o["LastModified"])}
            for o in resp.get("Contents", [])
        ]
        resultado["quantidade_arquivos"] = len(arquivos)
        resultado["arquivos"] = arquivos
    except Exception as e:
        resultado["arquivos"] = "erro: {0}".format(e)

    print("[INFO] listagem: " + json.dumps(resultado, ensure_ascii=False))
    return resultado


def lambda_handler(event, context):
    rs3 = cliente_s3_hubble()

    if event.get("acao") == "listar":
        return listar_hubble(rs3, event.get("prefixo"))
    falhas = []

    for record in event.get("Records", []):
        try:
            for bucket, key in extrair_arquivos(record):
                if bucket != SFG_BUCKET_RECEIVE:
                    print("[WARN] bucket inesperado '{0}' - ignorando".format(bucket))
                    continue
                if not key.startswith(SFG_PREFIX + "/") or key.endswith("/"):
                    print("[WARN] key fora da pasta da sigla ou é pasta: '{0}' - ignorando".format(key))
                    continue

                metadata = copiar_para_entrada(rs3, bucket, key)
                print("[INFO] arquivo copiado para s3://{0}/{1}".format(BUCKET_ENTRADA, key))

                if TRANSFORMADORA:
                    chamar_transformadora(key, metadata)
                else:
                    print("[INFO] TRANSFORMADORA_FUNCTION vazia - transformadora nao chamada (fase 1)")

        except Exception as e:
            print("[ERROR] mensagem {0}: {1}".format(record.get("messageId"), e))
            falhas.append({"itemIdentifier": record["messageId"]})

    # só as mensagens com erro voltam para a fila (ReportBatchItemFailures)
    return {"batchItemFailures": falhas}
```

### 2.2 `app/tests/test_lambda_function.py`

`app/tests/test_lambda_function.py` → **Ctrl+A** → **Delete** → cole → **Ctrl+S**:

```python
"""
Testes da Lambda de captura - rodam no seu computador, sem AWS.
Todos os acessos à AWS (STS, S3, Lambda) são simulados com mock.

Rodar:  pytest -v
"""
import io
import json
import os
import sys
from datetime import datetime
from unittest import mock

import pytest

# variáveis de ambiente que a Lambda lê ao ser importada
os.environ.update({
    "AWS_DEFAULT_REGION": "sa-east-1",
    "HUBBLE_ROLE_ARN": "arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role",
    "SFG_BUCKET_RECEIVE": "b2b-receive-dev",
    "SFG_PREFIX": "MX3",
    "BUCKET_ENTRADA": "mx3-sftp-entrada-dev",
    "TRANSFORMADORA_FUNCTION": "MX3-transformadora-dev",
})

sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
import lambda_function as lf  # noqa: E402


# ---------- helpers ----------

def evento_s3(key, bucket="b2b-receive-dev"):
    return {"Records": [{"s3": {"bucket": {"name": bucket}, "object": {"key": key}}}]}


def mensagem_sqs(body, message_id="msg-1"):
    return {"messageId": message_id, "body": json.dumps(body)}


def envelope_sns(evento):
    return {"Type": "Notification", "Message": json.dumps(evento)}


@pytest.fixture
def aws():
    """Substitui todos os clients AWS da Lambda por mocks."""
    hubble_s3 = mock.MagicMock()
    hubble_s3.get_object.return_value = {
        "Body": io.BytesIO(b"conteudo"),
        "LastModified": datetime(2026, 12, 21, 10, 0, 0),
        "ContentLength": 8,
        "Metadata": {"product": "PRODUTO-X"},
    }

    sts = mock.MagicMock()
    sts.assume_role.return_value = {"Credentials": {
        "AccessKeyId": "AKIA...", "SecretAccessKey": "segredo", "SessionToken": "token"}}

    ls3 = mock.MagicMock()

    lam = mock.MagicMock()
    lam.invoke.return_value = {"Payload": io.BytesIO(b'{"status": "ok"}')}

    with mock.patch.object(lf, "sts", sts), \
         mock.patch.object(lf, "ls3", ls3), \
         mock.patch.object(lf, "lambda_client", lam), \
         mock.patch.object(lf.boto3, "client", return_value=hubble_s3):
        yield {"sts": sts, "ls3": ls3, "lambda": lam, "hubble_s3": hubble_s3}


# ---------- testes ----------

def test_mensagem_sns_copia_e_chama_transformadora(aws):
    body = envelope_sns(evento_s3("MX3/curvas/arquivo+1.txt"))
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)

    assert resultado == {"batchItemFailures": []}
    aws["sts"].assume_role.assert_called_once()
    # key com "+" vem codificada do S3 e precisa virar espaço
    aws["hubble_s3"].get_object.assert_called_once_with(
        Bucket="b2b-receive-dev", Key="MX3/curvas/arquivo 1.txt")
    assert aws["ls3"].upload_fileobj.call_args.kwargs["Bucket"] == "mx3-sftp-entrada-dev"
    assert aws["ls3"].upload_fileobj.call_args.kwargs["Key"] == "MX3/curvas/arquivo 1.txt"

    payload = json.loads(aws["lambda"].invoke.call_args.kwargs["Payload"])
    assert payload == {"bucket": "mx3-sftp-entrada-dev",
                       "key": "MX3/curvas/arquivo 1.txt",
                       "metadata": {"product": "PRODUTO-X"}}
    assert aws["lambda"].invoke.call_args.kwargs["InvocationType"] == "RequestResponse"


def test_evento_s3_direto_tambem_funciona(aws):
    body = evento_s3("MX3/arquivo.csv")
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)

    assert resultado == {"batchItemFailures": []}
    aws["lambda"].invoke.assert_called_once()


def test_arquivo_fora_da_pasta_da_sigla_e_ignorado(aws):
    body = evento_s3("OUTRA-SIGLA/arquivo.csv")
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)

    assert resultado == {"batchItemFailures": []}
    aws["hubble_s3"].get_object.assert_not_called()
    aws["lambda"].invoke.assert_not_called()


def test_s3_test_event_e_ignorado(aws):
    resultado = lf.lambda_handler(
        {"Records": [mensagem_sqs({"Event": "s3:TestEvent"})]}, None)

    assert resultado == {"batchItemFailures": []}
    aws["hubble_s3"].get_object.assert_not_called()


def test_formato_desconhecido_volta_para_a_fila(aws):
    resultado = lf.lambda_handler(
        {"Records": [mensagem_sqs({"qualquer": "coisa"}, "msg-ruim")]}, None)

    assert resultado == {"batchItemFailures": [{"itemIdentifier": "msg-ruim"}]}


def test_erro_na_transformadora_volta_para_a_fila(aws):
    aws["lambda"].invoke.return_value = {
        "FunctionError": "Unhandled",
        "Payload": io.BytesIO(b'{"errorMessage": "deu ruim"}'),
    }
    body = evento_s3("MX3/arquivo.csv")
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body, "msg-2")]}, None)

    assert resultado == {"batchItemFailures": [{"itemIdentifier": "msg-2"}]}


def test_so_a_mensagem_com_erro_volta(aws):
    ok = mensagem_sqs(evento_s3("MX3/ok.csv"), "msg-ok")
    ruim = mensagem_sqs({"qualquer": "coisa"}, "msg-ruim")
    resultado = lf.lambda_handler({"Records": [ok, ruim]}, None)

    assert resultado == {"batchItemFailures": [{"itemIdentifier": "msg-ruim"}]}


def evento_eventbridge(key, bucket="b2b-receive-dev"):
    return {
        "version": "0",
        "detail-type": "Object Created",
        "source": "aws.s3",
        "detail": {"bucket": {"name": bucket}, "object": {"key": key, "size": 10}},
    }


def test_eventbridge_via_sns_copia_arquivo(aws):
    body = envelope_sns(evento_eventbridge("MX3/pasta/arq+1.csv"))
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)

    assert resultado == {"batchItemFailures": []}
    aws["hubble_s3"].get_object.assert_called_once_with(
        Bucket="b2b-receive-dev", Key="MX3/pasta/arq 1.csv")
    aws["ls3"].upload_fileobj.assert_called_once()


def test_eventbridge_direto_tambem_funciona(aws):
    body = evento_eventbridge("MX3/arquivo.csv")
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)
    assert resultado == {"batchItemFailures": []}
    aws["ls3"].upload_fileobj.assert_called_once()


def test_eventbridge_de_outra_sigla_e_ignorado(aws):
    body = envelope_sns(evento_eventbridge("O0/arquivo.csv"))
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)
    assert resultado == {"batchItemFailures": []}
    aws["hubble_s3"].get_object.assert_not_called()


def test_sem_transformadora_so_copia(aws):
    with mock.patch.object(lf, "TRANSFORMADORA", ""):
        body = evento_s3("MX3/arquivo.csv")
        resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)

    assert resultado == {"batchItemFailures": []}
    aws["ls3"].upload_fileobj.assert_called_once()
    aws["lambda"].invoke.assert_not_called()
```

> Já usa `MX3` / `mx3`, igual ao seu `app/tests/conftest.py`. Não precisa mexer no `conftest.py`.

### 2.3 Rodar os testes no seu computador

Terminal do VS Code, na **raiz** do repositório da Lambda:

```
.venv\Scripts\activate
cd app
python -m pytest tests -v
```

Esperado: **todos `PASSED`** (11 do `test_lambda_function.py` + os do `test_utils.py`). Os novos são:

```
test_eventbridge_via_sns_copia_arquivo PASSED
test_eventbridge_direto_tambem_funciona PASSED
test_eventbridge_de_outra_sigla_e_ignorado PASSED
```

Se algum falhar, me mande o print.

### 2.4 Subir

1. `cd ..` (volta para a raiz).
2. GitHub Desktop → **Current repository:** `itau-mx3-app-lambdacaptura-sftp`.
3. Aba **Changes**: `app/lambda_function.py` e `app/tests/test_lambda_function.py`.
4. **Summary:**
   ```
   feat: aceita mensagem eventbridge do ftf
   ```
5. **Commit** → **Push origin** → PR → aprovação → **Merge** → esteira verde.

**Conferir:** **Lambda** → `mx3-captura-sftp-dev` → aba **Código** → no `lambda_function.py`, a função `extrair_arquivos` tem o trecho `# 1. formato EventBridge`.

---

## Passo 3: Testar com uma mensagem no formato do FTF

Só depois dos Passos 1 e 2 com esteira verde.

1. **SQS** → `mx3-captura-sftp-dev` → **Enviar e receber mensagens**.
2. Em **Corpo da mensagem**, cole:
   ```json
   {"version": "0", "detail-type": "Object Created", "source": "aws.s3", "detail": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-eventbridge.txt"}}}
   ```
3. **Enviar mensagem**.
4. **CloudWatch** → **Logs** → **Logs Insights**:
   - **Classe de log:** `Essentials (Formerly Infrequent Access)`
   - **Grupo de logs:** `/aws/lambda/mx3-captura-sftp-dev`
   - **Período:** `1h`
   ```
   fields @timestamp, @message
   | sort @timestamp desc
   | limit 50
   ```
5. Resultado:

| O que aparece no log | Significado |
|---|---|
| `[ERROR] mensagem ...: An error occurred (NoSuchKey) when calling the GetObject operation` | ✅ A Lambda **entendeu o formato do FTF**, assumiu a role da Hubble e foi buscar `MX3/teste-eventbridge.txt` (que não existe mesmo) |
| `Formato de mensagem não reconhecido` | ❌ O código novo ainda não subiu (confira o Passo 2.4) |
| `key fora da pasta da sigla` | ❌ O `SFG_PREFIX` não é `MX3` (confira as variáveis de ambiente da Lambda) |
| Nada no log | ❌ O gatilho não está habilitado (**Lambda** → **Configuração** → **Gatilhos**) |

6. **Limpe a fila:** **SQS** → `mx3-captura-sftp-dev` → **Limpar** → digite `limpar` → **Limpar**.

---

## Passo 4: Primeiro arquivo real (quando o cliente enviar)

O log da Lambda deve mostrar:

```
[INFO] recebendo arquivo 'MX3/...' modificado em ... (N bytes)
[INFO] arquivo copiado para s3://mx3-sftp-entrada-dev/MX3/...
[INFO] TRANSFORMADORA_FUNCTION vazia - transformadora nao chamada (fase 1)
```

E o arquivo aparece em **S3** → `mx3-sftp-entrada-dev` → pasta `MX3/`.

| Se acontecer | O que fazer |
|---|---|
| Arquivo chegou no SFG, mas nada no log da Lambda | Confira o filtro do Passo 1 (`MX3/`) e a assinatura do SNS **Confirmado** |
| `Formato de mensagem não reconhecido: {...}` | Me mande o JSON que aparece junto: é o formato real do FTF, e eu ajusto |
| `AccessDenied` no `GetObject` | A role da Hubble não dá leitura nessa pasta: avisar o Danillo |
| `AccessDenied` no `PutObject` ou `KMS` | Policy da Lambda (`BucketEntrada` / `KmsContaDev`) |

---

## Checklist

- [ ] Passo 1: `"VU/"` → `"MX3/"` no `main.tf` da SQS, esteira verde (`1 to change`), filtro conferido
- [ ] Passo 2: `lambda_function.py` e `test_lambda_function.py` colados, testes passando, esteira verde
- [ ] Passo 3: mensagem no formato EventBridge → `NoSuchKey` no log → fila limpa
- [ ] Passo 4: primeiro arquivo real em `mx3-sftp-entrada-dev/MX3/`
