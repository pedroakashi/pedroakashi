######################################
# Parametros obrigatorios NAO ALTERAR
######################################

env    = "dev"
region = "sa-east-1"

description             = "KMS key to be used in the IFaaS"
alias                   = "alias/mx3-captura-sftp-dev"
deletion_window_in_days = 10
enable_key_rotation     = true

tags = {
    Environment         = "dev"
    Automation          = "Terraform"
    tech-team-email     = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    owner-contact-email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    FeatureName         = "mx3-captura-sftp"
    kms_type            = "internal"
}

######################################
# Parametros para o deploy do SQS
######################################

sqsname                        = "mx3-captura-sftp-dev"  ## Nome do SQS na sua conta
account_id                     = 338890946726            ## Conta de desenvolvimento (Tesourariamurex)
account_id_sns                 = 645236067732            ## NAO ALTERAR (conta Hubble dev)

######################################
# TAGs necessarias
######################################


sqs_data_classification = "Interna"    # Os valores permitidos sao: "Restrita", "Interna", "Confidencial", "Publica"

























# SQS da captura SFTP no repositório criado pelo IU Pipes

Repositório: `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp` · Branch: `feature/sqs-captura` · Conta dev: `338890946726`

O template do IU Pipes veio com um **exemplo** (um parâmetro do SSM `/terraform/teste`). Vamos trocar esse exemplo pela fila, **aproveitando** o que o template já tem:

| Arquivo do template | O que fazer |
|---|---|
| `infra/versions.tf` | **Não mexer** (tem o `terraform {}` e o `provider "aws"` com as tags padrão) |
| `infra/main.tf` | **Substituir tudo** pelo conteúdo do Passo 2 |
| `infra/variables.tf` | **Acrescentar no final** o bloco do Passo 3 (não apagar o que já tem) |
| `infra/outputs.tf` | **Substituir tudo** pelo conteúdo do Passo 4 |
| `infra/inventories/dev/terraform.tfvars` | **Acrescentar no final** o bloco do Passo 5 |
| `infra/inventories/hom/terraform.tfvars` e `prod/terraform.tfvars` | **Acrescentar no final** os blocos do Passo 5 |
| `.iupipes.yml` | Conferir no Passo 6 |
| `.github/`, `tests/`, `.gitignore` | **Não mexer** |

> **Por que não apagar o `variables.tf` do template?** O `versions.tf` e a pipeline usam variáveis que estão lá (ex.: `tech_team_email`, `owner_contact_email`, `github_repo_id`). Apagar quebra o deploy.

---

## Passo 1: Preparar o VS Code e a branch

1. No topo do VS Code, na faixa azul *Restricted Mode*, clique em **Manage** → **Trust**.
2. GitHub Desktop → **Current repository:** `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp`.
3. **Current branch** → **New branch** →
   ```
   feature/sqs-captura
   ```
   → **Create branch**.
4. No VS Code: **File** → **Auto Save** (fica com ✓).

---

## Passo 2: `infra/main.tf` (substituir tudo)

1. Abra `infra/main.tf`.
2. **Ctrl+A** → **Delete**.
3. Cole:

```hcl
# Data sources for current AWS account
data "aws_caller_identity" "current" {}

###################################
# Fila SQS que aciona a Lambda de captura (mx3-captura-sftp-<amb>)
###################################
resource "aws_sqs_queue" "captura_sftp" {
  name                       = var.queue_name
  visibility_timeout_seconds = var.visibility_timeout_seconds # >= timeout da Lambda (900 s)
  message_retention_seconds  = var.message_retention_seconds
  receive_wait_time_seconds  = 20
  sqs_managed_sse_enabled    = true

  # Additional tags specific to this resource (default tags applied by provider)
  tags = {
    name                = var.queue_name
    purpose             = "captura-sftp-ftf"
    tech_team_email     = var.tech_team_email
    owner_contact_email = var.owner_contact_email
    github_repo_id      = var.github_repo_id
  }
}

###################################
# Política da fila: dono da conta + (opcional) SNS da Hubble
###################################
data "aws_iam_policy_document" "fila" {
  statement {
    sid       = "DonoDaFila"
    effect    = "Allow"
    actions   = ["sqs:*"]
    resources = [aws_sqs_queue.captura_sftp.arn]

    principals {
      type        = "AWS"
      identifiers = ["arn:aws:iam::${data.aws_caller_identity.current.account_id}:root"]
    }
  }

  dynamic "statement" {
    for_each = var.hubble_sns_topic_arn == "" ? [] : [var.hubble_sns_topic_arn]
    content {
      sid       = "PermitirSnsHubble"
      effect    = "Allow"
      actions   = ["sqs:SendMessage"]
      resources = [aws_sqs_queue.captura_sftp.arn]

      principals {
        type        = "Service"
        identifiers = ["sns.amazonaws.com"]
      }

      condition {
        test     = "ArnEquals"
        variable = "aws:SourceArn"
        values   = [statement.value]
      }
    }
  }
}

resource "aws_sqs_queue_policy" "captura_sftp" {
  queue_url = aws_sqs_queue.captura_sftp.id
  policy    = data.aws_iam_policy_document.fila.json
}

###################################
# (Opcional) Inscrição da fila no SNS da Hubble
###################################
resource "aws_sns_topic_subscription" "hubble" {
  count = var.hubble_sns_topic_arn != "" && var.subscribe_hubble_sns ? 1 : 0

  topic_arn = var.hubble_sns_topic_arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.captura_sftp.arn
}
```

4. **Ctrl+S**.

---

## Passo 3: `infra/variables.tf` (acrescentar no final)

1. Abra `infra/variables.tf`.
2. **Ctrl+End** (vai para a última linha) → aperte **Enter** duas vezes.
3. Cole:

```hcl
###################################
# Variáveis da SQS da captura SFTP
###################################
variable "queue_name" {
  description = "Nome da fila SQS (mx3-captura-sftp-<amb>)"
  type        = string
}

variable "visibility_timeout_seconds" {
  description = "Tempo de visibilidade da fila (>= timeout da Lambda de 900 s)"
  type        = number
  default     = 5400
}

variable "message_retention_seconds" {
  description = "Retenção das mensagens (4 dias)"
  type        = number
  default     = 345600
}

variable "hubble_sns_topic_arn" {
  description = "ARN do tópico SNS do FTF (Hubble). Vazio = ainda não conectado"
  type        = string
  default     = ""
}

variable "subscribe_hubble_sns" {
  description = "Se true, a inscrição da fila no SNS é criada por este repositório"
  type        = bool
  default     = false
}
```

4. **Ctrl+S**.

> Se o template já tiver alguma variável com o **mesmo nome** de uma destas (ex.: `queue_name`), o Terraform dá erro `Duplicate variable declaration`. Nesse caso, apague a **minha** e me avise.

---

## Passo 4: `infra/outputs.tf` (substituir tudo)

O `outputs.tf` do template provavelmente aponta para o parâmetro do SSM de exemplo, que deixou de existir.

1. Abra `infra/outputs.tf` → **Ctrl+A** → **Delete**.
2. Cole:

```hcl
output "queue_name" {
  description = "Nome da fila SQS"
  value       = aws_sqs_queue.captura_sftp.name
}

output "queue_arn" {
  description = "ARN da fila SQS (vai no gatilho da Lambda e para a Hubble)"
  value       = aws_sqs_queue.captura_sftp.arn
}

output "queue_url" {
  description = "URL da fila SQS"
  value       = aws_sqs_queue.captura_sftp.id
}
```

3. **Ctrl+S**.

---

## Passo 5: `terraform.tfvars` dos 3 ambientes (acrescentar no final)

Em cada arquivo: abra → **Ctrl+End** → **Enter** → cole o bloco do ambiente → **Ctrl+S**.
**Não apague** o que já está no arquivo.

### `infra/inventories/dev/terraform.tfvars`

```hcl
###########################################################################
# SQS da captura SFTP
###########################################################################
queue_name                 = "mx3-captura-sftp-dev"
visibility_timeout_seconds = 5400   # 90 min (6x o timeout de 900 s da Lambda)
message_retention_seconds  = 345600 # 4 dias
hubble_sns_topic_arn       = ""     # preencher com o ARN do SNS do FTF (dev) quando a Hubble passar
subscribe_hubble_sns       = false
```

### `infra/inventories/hom/terraform.tfvars`

(clique na setinha de `hom` no Explorer para abrir a pasta)

```hcl
###########################################################################
# SQS da captura SFTP
###########################################################################
queue_name                 = "mx3-captura-sftp-hom"
visibility_timeout_seconds = 5400   # 90 min (6x o timeout de 900 s da Lambda)
message_retention_seconds  = 345600 # 4 dias
hubble_sns_topic_arn       = ""     # preencher com o ARN do SNS do FTF (hom) quando a Hubble passar
subscribe_hubble_sns       = false
```

### `infra/inventories/prod/terraform.tfvars`

```hcl
###########################################################################
# SQS da captura SFTP
###########################################################################
queue_name                 = "mx3-captura-sftp-prod"
visibility_timeout_seconds = 5400   # 90 min (6x o timeout de 900 s da Lambda)
message_retention_seconds  = 345600 # 4 dias
hubble_sns_topic_arn       = ""     # preencher com o ARN do SNS do FTF (prod) quando a Hubble passar
subscribe_hubble_sns       = false
```

> Se os tfvars do template tiverem linhas `parameter_description`, `parameter_type` e `parameter_value` (do exemplo do SSM), pode deixar: são só avisos de variável sem uso, não quebram nada.

---

## Passo 6: Conferir o `.iupipes.yml`

1. Abra o `.iupipes.yml`.
2. Confira em `deploy` → `aws`:
   ```yaml
   dev:
     account: "338890946726"
     region: "sa-east-1"
   ```
   e as contas de **hom** e **prod** (as mesmas do repositório da Lambda).
3. Busque com **Ctrl+Shift+F** e veja se sobrou algum texto de exemplo:
   ```
   ACCOUNT_ID
   ```
   ```
   EMAIL@
   ```
   Cada um tem que dar *No results*. Se aparecer, **me mande um print do `.iupipes.yml` inteiro** que eu te devolvo preenchido.

---

## Passo 7: Apagar a fila e o gatilho do console

A pipeline vai criar a fila com o mesmo nome; se a do console existir, dá `QueueAlreadyExists`.

1. Console → **Lambda** → `mx3-captura-sftp-dev` → **Configuração** → **Gatilhos** → marque a **SQS** → **Excluir**.
2. Console → **SQS** → **Filas** → marque `mx3-captura-sftp-dev` → **Excluir** → digite `confirmar` → **Excluir**.
3. **Espere 60 segundos.**

---

## Passo 8: Commit, push e Pull Request

1. GitHub Desktop → aba **Changes**: devem aparecer `main.tf`, `variables.tf`, `outputs.tf` e os 3 `terraform.tfvars` (e o `.iupipes.yml`, se mexeu).
2. **Summary:**
   ```
   feat: fila sqs da captura sftp
   ```
3. **Commit to feature/sqs-captura** → **Publish branch** → **Create Pull Request**.
4. No navegador: **base** `develop` (se não existir, `main`) · **compare** `feature/sqs-captura` → **Create pull request**.

---

## Passo 9: Acompanhar a pipeline

Aba **Actions** do repositório. Tem que ficar verde:

- **Terraform Init**
- **Terraform Fmt**
- **Terraform Validate**
- **Terraform Plan**: deve mostrar `Plan: 2 to add` (fila + política da fila). Se aparecer `1 to destroy`, é o parâmetro do SSM de exemplo, caso a pipeline já tenha rodado antes. Pode seguir.
- **Terraform Apply**

Se algum ficar vermelho: clique → **Search logs** → `Error:` → me mande o print.

---

## Passo 10: Verificar, religar o gatilho e testar

1. **SQS** → `mx3-captura-sftp-dev`:
   - **ARN:** `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev`
   - **Tempo limite de visibilidade:** `1 hora 30 minutos`
2. **Lambda** → `mx3-captura-sftp-dev` → **+ Adicionar gatilho**:

   | Campo | Valor |
   |---|---|
   | **Origem** | `SQS` |
   | **Fila SQS** | `mx3-captura-sftp-dev` |
   | **Tamanho do lote** | `1` |
   | **Relatar falhas de itens em lote** | marcado |

   → **Adicionar**.
3. **SQS** → **Enviar e receber mensagens** → corpo:
   ```json
   {"Records": [{"s3": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-gatilho-sqs.txt"}}}]}
   ```
   → **Enviar mensagem**.
4. **CloudWatch** → **Logs Insights** → grupo `/aws/lambda/mx3-captura-sftp-dev` → **1h** → consulta:
   ```
   fields @timestamp, @message
   | sort @timestamp desc
   | limit 50
   ```
   Deve aparecer `NoSuchKey` no `GetObject` = a fila acionou a Lambda ✅
5. **SQS** → **Limpar** → digite `limpar` → **Limpar**.

---

## Passo 11: SNS da Hubble (quando o Danillo passar o ARN)

Em `infra/inventories/dev/terraform.tfvars`, troque:

```hcl
hubble_sns_topic_arn       = "COLE-AQUI-O-ARN-QUE-O-DANILLO-PASSAR"
subscribe_hubble_sns       = false
```

`true` só se a Hubble disser que a inscrição é feita do nosso lado. Commit → Push → pipeline verde → **SQS** → aba **Assinaturas do SNS** → tópico da conta `645236067732` **Confirmado**.
