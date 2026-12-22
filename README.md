
import os

os.environ.setdefault("AWS_DEFAULT_REGION", "sa-east-1")
os.environ.setdefault("HUBBLE_ROLE_ARN", "arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role")
os.environ.setdefault("SFG_BUCKET_RECEIVE", "b2b-receive-dev")
os.environ.setdefault("SFG_PREFIX", "SUA-SIGLA")
os.environ.setdefault("BUCKET_ENTRADA", "sua-sigla-sftp-entrada-dev")
os.environ.setdefault("TRANSFORMADORA_FUNCTION", "SUA-SIGLA-transformadora-dev")


# Etapa 1: Lambda de captura (recepção SFTP)

Objetivo desta etapa: deixar a **Lambda de captura** pronta, testada no seu computador e rodando em **dev**, e já descobrir se o acesso à Conta Hubble funciona.

Valores usados aqui (os mesmos do `README_recepcao_sftp.md`):

| Placeholder | Valor |
|---|---|
| Repositório | `itau-<sigla>-lambda-captura-sftp` (nome definido no IU Pipes) |
| `SUA-SIGLA` | Sigla do sistema, **como a Hubble usa** (pasta no bucket). Ex.: `AB1` |
| `sua-sigla` | Mesma sigla em minúsculas (nomes de bucket). Ex.: `ab1` |
| Lambda | `SUA-SIGLA-captura-sftp-dev` |
| Bucket da Hubble | `b2b-receive-dev` (Conta Hubble dev `645236067732`) |
| Bucket de entrada | `sua-sigla-sftp-entrada-dev` |
| Transformadora | `SUA-SIGLA-transformadora-dev` (ainda não precisa existir nesta etapa) |

---

## 1. Estrutura do repositório

O IU Pipes cria a parte de infra (`.iupipes.yml`, `.github/`, `infra/`). Nesta etapa você **acrescenta** só o que está marcado com ⬅:

```
itau-<sigla>-lambda-captura-sftp/
├── .github/                       (criado pelo IU Pipes)
├── infra/                         (criado pelo IU Pipes)
│   ├── main.tf
│   └── inventories/dev|hom|prod/
├── .iupipes.yml                   (criado pelo IU Pipes)
├── app/
│   └── lambda_function.py         ⬅ código da Lambda
├── tests/
│   └── test_lambda_function.py    ⬅ testes (rodam sem AWS)
├── events/
│   └── teste-acesso-hubble.json   ⬅ evento para testar no console
├── requirements-dev.txt           ⬅ dependências só para rodar os testes
└── .gitignore                     ⬅ (se o template já tiver um, só acrescente as linhas)
```

> Se o template do IU Pipes já tiver uma pasta própria para o código (ex.: `src/` em vez de `app/`), use a dele. Nesse caso, troque `"app"` na linha `sys.path.insert(...)` do arquivo de testes.

---

## 2. Preparar o ambiente no seu computador (Windows)

Faça tudo no terminal do VS Code (**Terminal → Novo Terminal**), **dentro da pasta do repositório clonado**.

1. Confira o Python:
   ```
   python --version
   ```
   Deve aparecer `Python 3.12.x` (ou mais novo). Se der erro, instale o Python pela loja de software da empresa.

2. Crie e ative um ambiente virtual:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```
   O começo da linha do terminal passa a mostrar `(.venv)`.
   > Se o PowerShell bloquear com erro de *execution policy*, troque o terminal para **Command Prompt** (seta ao lado do **+** no terminal do VS Code → **Command Prompt**) e rode o `activate` de novo.

3. Instale as dependências de teste:
   ```
   pip install -r requirements-dev.txt
   ```
   > Se der erro de conexão/SSL, a rede do banco exige o repositório interno de pacotes (Artifactory). Pergunte ao time qual `index-url` usar no pip.

---

## 3. Criar os arquivos

Crie cada arquivo no caminho indicado e cole o conteúdo inteiro.

### `app/lambda_function.py`

```python
"""
Lambda de captura - recepção SFTP (FTF / Squad Hubble)

Acionada pela SQS (assíncrona). Para cada arquivo novo em
b2b-receive-<amb>/SUA-SIGLA/ :
  1. assume a role cross-account na Conta Hubble
  2. copia o arquivo para o nosso bucket de entrada
  3. invoca a Lambda transformadora (síncrona) passando bucket/key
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
TRANSFORMADORA = os.environ["TRANSFORMADORA_FUNCTION"]   # SUA-SIGLA-transformadora-<amb>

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

    A mensagem pode chegar como:
      - envelope do SNS (Type=Notification) com o evento do S3 dentro de "Message"
      - evento do S3 direto
    O formato exato do SNS da Hubble deve ser confirmado no 1º teste
    (o JSON bruto é logado quando não for reconhecido).
    """
    body = json.loads(record["body"])

    if body.get("Type") == "Notification" and "Message" in body:
        body = json.loads(body["Message"])

    if body.get("Event") == "s3:TestEvent":
        print("[INFO] s3:TestEvent recebido - ignorando")
        return []

    arquivos = []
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


def lambda_handler(event, context):
    rs3 = cliente_s3_hubble()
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
                chamar_transformadora(key, metadata)

        except Exception as e:
            print("[ERROR] mensagem {0}: {1}".format(record.get("messageId"), e))
            falhas.append({"itemIdentifier": record["messageId"]})

    # só as mensagens com erro voltam para a fila (ReportBatchItemFailures)
    return {"batchItemFailures": falhas}
```

### `tests/test_lambda_function.py`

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
    "HUBBLE_ROLE_ARN": "arn:aws:iam::645236067732:role/sfg-connect-direct-SUA-SIGLA-x-account-role",
    "SFG_BUCKET_RECEIVE": "b2b-receive-dev",
    "SFG_PREFIX": "SUA-SIGLA",
    "BUCKET_ENTRADA": "sua-sigla-sftp-entrada-dev",
    "TRANSFORMADORA_FUNCTION": "SUA-SIGLA-transformadora-dev",
})

sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "app"))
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
    body = envelope_sns(evento_s3("SUA-SIGLA/curvas/arquivo+1.txt"))
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body)]}, None)

    assert resultado == {"batchItemFailures": []}
    aws["sts"].assume_role.assert_called_once()
    # key com "+" vem codificada do S3 e precisa virar espaço
    aws["hubble_s3"].get_object.assert_called_once_with(
        Bucket="b2b-receive-dev", Key="SUA-SIGLA/curvas/arquivo 1.txt")
    assert aws["ls3"].upload_fileobj.call_args.kwargs["Bucket"] == "sua-sigla-sftp-entrada-dev"
    assert aws["ls3"].upload_fileobj.call_args.kwargs["Key"] == "SUA-SIGLA/curvas/arquivo 1.txt"

    payload = json.loads(aws["lambda"].invoke.call_args.kwargs["Payload"])
    assert payload == {"bucket": "sua-sigla-sftp-entrada-dev",
                       "key": "SUA-SIGLA/curvas/arquivo 1.txt",
                       "metadata": {"product": "PRODUTO-X"}}
    assert aws["lambda"].invoke.call_args.kwargs["InvocationType"] == "RequestResponse"


def test_evento_s3_direto_tambem_funciona(aws):
    body = evento_s3("SUA-SIGLA/arquivo.csv")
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
    body = evento_s3("SUA-SIGLA/arquivo.csv")
    resultado = lf.lambda_handler({"Records": [mensagem_sqs(body, "msg-2")]}, None)

    assert resultado == {"batchItemFailures": [{"itemIdentifier": "msg-2"}]}


def test_so_a_mensagem_com_erro_volta(aws):
    ok = mensagem_sqs(evento_s3("SUA-SIGLA/ok.csv"), "msg-ok")
    ruim = mensagem_sqs({"qualquer": "coisa"}, "msg-ruim")
    resultado = lf.lambda_handler({"Records": [ok, ruim]}, None)

    assert resultado == {"batchItemFailures": [{"itemIdentifier": "msg-ruim"}]}
```

### `events/teste-acesso-hubble.json`

Troque `SUA-SIGLA` pela sigla real antes de usar.

```json
{
  "Records": [
    {
      "messageId": "teste-acesso-hubble",
      "body": "{\"Records\": [{\"s3\": {\"bucket\": {\"name\": \"b2b-receive-dev\"}, \"object\": {\"key\": \"SUA-SIGLA/teste-inexistente.txt\"}}}]}"
    }
  ]
}
```

### `requirements-dev.txt`

```
boto3
pytest
```

> O `boto3` já vem dentro do runtime da Lambda. Esse arquivo serve **só para os testes locais** e não vai no pacote da Lambda.

### `.gitignore`

```
.venv/
__pycache__/
.pytest_cache/
*.pyc
```

---

## 4. Rodar os testes no seu computador

Com o `(.venv)` ativo, na raiz do repositório:

```
pytest -v
```

Resultado esperado:

```
tests/test_lambda_function.py::test_mensagem_sns_copia_e_chama_transformadora PASSED
tests/test_lambda_function.py::test_evento_s3_direto_tambem_funciona PASSED
tests/test_lambda_function.py::test_arquivo_fora_da_pasta_da_sigla_e_ignorado PASSED
tests/test_lambda_function.py::test_s3_test_event_e_ignorado PASSED
tests/test_lambda_function.py::test_formato_desconhecido_volta_para_a_fila PASSED
tests/test_lambda_function.py::test_erro_na_transformadora_volta_para_a_fila PASSED
tests/test_lambda_function.py::test_so_a_mensagem_com_erro_volta PASSED
========== 7 passed ==========
```

Os testes simulam a AWS inteira. Eles conferem que a Lambda:

- entende a mensagem tanto no envelope do SNS quanto no evento S3 direto;
- converte o `+` do nome do arquivo de volta em espaço;
- ignora o que estiver fora da pasta `SUA-SIGLA/`;
- devolve para a fila **só** a mensagem que falhou.

---

## 5. Subir para o repositório

```
git checkout -b feature/lambda-captura
git add .
git commit -m "feat: lambda de captura da recepcao SFTP (FTF)"
git push -u origin feature/lambda-captura
```

Depois abra o PR no GitHub e rode a pipeline do IU Pipes para **dev**.

> Nesta etapa, **não** coloque ainda o `aws_lambda_event_source_mapping` no `main.tf`. Ele depende da SQS, que é a próxima etapa. Primeiro valide o acesso à Hubble (Passo 7).

---

## 6. Configurar a Lambda em dev (console)

Confira ou ajuste no console depois que a pipeline rodar. Se o template do IU Pipes define essas configurações no `infra/`, coloque os mesmos valores lá.

1. Barra de busca do console → **Lambda** → menu da esquerda **Funções** → clique em `SUA-SIGLA-captura-sftp-dev`.
2. Aba **Configuração** → **Configuração geral** → **Editar**:
   - **Memória:** `1024` MB
   - **Tempo limite:** `15` min `0` s
   - **Salvar**
3. Aba **Configuração** → **Variáveis de ambiente** → **Editar** → **Adicionar variável de ambiente** (uma linha para cada):

| Chave | Valor |
|---|---|
| `HUBBLE_ROLE_ARN` | `arn:aws:iam::645236067732:role/sfg-connect-direct-SUA-SIGLA-x-account-role` |
| `SFG_BUCKET_RECEIVE` | `b2b-receive-dev` |
| `SFG_PREFIX` | `SUA-SIGLA` |
| `BUCKET_ENTRADA` | `sua-sigla-sftp-entrada-dev` |
| `TRANSFORMADORA_FUNCTION` | `SUA-SIGLA-transformadora-dev` |

   → **Salvar**.
4. Aba **Configuração** → **Permissões**: o **Nome da função** (role) deve ser `SUA-SIGLA-captura-sftp-role-dev`, com a policy do Passo 3 do `README_recepcao_sftp.md`.

---

## 7. Teste de acesso à Hubble (descobre se precisa pedir algo)

1. Na Lambda `SUA-SIGLA-captura-sftp-dev` → aba **Testar**.
2. Marque **Criar novo evento**.
3. **Nome do evento:** `teste-acesso-hubble`
4. No campo **JSON do evento**, apague tudo e cole o conteúdo de `events/teste-acesso-hubble.json`, já com a sigla trocada.
5. Clique em **Salvar** e depois em **Testar**.

Leia o resultado:

| O que aparece | Significado | Próximo passo |
|---|---|---|
| **Resultado da execução: falha**, com `...is not authorized to perform: sts:AssumeRole on resource: arn:aws:iam::645236067732:role/sfg-connect-direct-...` | O AssumeRole foi negado. A AWS usa a mesma mensagem para dois motivos: falta permissão na **sua** policy, ou a role da Hubble não existe ou **não confia** na sua role | ① Confira se a policy da sua role tem o bloco `AssumeRoleHubble` com o ARN certo. ② Se tiver, abra o pedido para a Squad Hubble (Passo 4 do `README_recepcao_sftp.md`) com o ARN `arn:aws:iam::SUA-CONTA-AWS:role/SUA-SIGLA-captura-sftp-role-dev` |
| **Resultado da execução: êxito**, com `batchItemFailures: [teste-acesso-hubble]`, e no log `[ERROR] ... GetObject operation: ... NoSuchKey` **ou** `Access Denied` | ✅ O **AssumeRole funcionou**. A Lambda entrou na Conta Hubble e só não achou o arquivo de teste, que não existe mesmo | Nada a pedir para a role. Seguir para a Etapa 2 (SQS) |

> Para ver o log completo: aba **Monitorar** → **Visualizar logs do CloudWatch** → clique no stream mais recente.

---

## Próximas etapas

- **Etapa 2:** SQS pelo IU Pipes + `aws_lambda_event_source_mapping` no `main.tf` + pedido de inscrição no SNS da Hubble.
- **Etapa 3:** Lambda transformadora + bucket de templates + EFS.
