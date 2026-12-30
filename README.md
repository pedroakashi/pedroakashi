# SQS da captura SFTP: todas as alterações (template Hubble, ambiente DEV)

Repositório: `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp` · Branch: `feature/sqs-captura`
Base: template da Hubble `itau-fx2-infra-sfg-alerta-sqs` (de `itau-o0-doc-portalhubble/static`)

| O quê | Valor |
|---|---|
| Conta dev | `338890946726` (Tesourariamurex) |
| Conta Hubble dev (SNS) | `645236067732` (não alterar) |
| Fila | `mx3-captura-sftp-dev` |
| ARN da fila | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` |
| Tópico SNS da Hubble | `arn:aws:sns:sa-east-1:645236067732:sfg_eventbridge` |
| Alias da chave KMS | `alias/mx3-captura-sftp-dev` |

Resumo do que muda:

| # | Arquivo | Alteração |
|---|---|---|
| 1 | pasta `infra/` | Igual à do zip (sem `outputs.tf`) |
| 2 | `infra/main.tf` | Trocar o bloco `locals` (tira os `##` do JSON e o nome fixo `sfgalertaproduto`) |
| 3 | `infra/inventories/dev/terraform.tfvars` | Arquivo completo abaixo |
| 4 | `.iupipes.yml` | Arquivo completo abaixo (trocar contas de hom/prod) |
| 5 | Console AWS | Apagar fila e gatilho criados à mão |
| 6 | GitHub Desktop | Commit, push, PR |
| 7 | Repositório **da Lambda** | Gatilho `aws_lambda_event_source_mapping` |

---

## 1. Estrutura da pasta `infra/`

A pasta `infra` do repositório tem que ficar **igual** à do zip:

```
itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp/
├── .github/                 ← do IU Pipes (não mexer)
├── tests/                   ← do IU Pipes (não mexer)
├── infra/
│   ├── iamsr/               ← do zip
│   ├── inventories/
│   │   ├── dev/terraform.tfvars
│   │   ├── hom/terraform.tfvars
│   │   └── prod/terraform.tfvars
│   ├── .gitignore           ← do zip
│   ├── kms.tf               ← do zip
│   ├── main.tf              ← do zip (com a alteração do passo 2)
│   ├── user_data.sh         ← do zip
│   ├── variables.tf         ← do zip
│   └── versions.tf          ← do zip
├── .iupipes.yml             ← passo 4
└── README.md
```

Confira:
- **Não** pode existir `infra/outputs.tf`. Se existir: botão direito → **Delete**.
- Só existe **um** `versions.tf` (o do zip).

---

## 2. `infra/main.tf`: substituir o bloco `locals`

O template tem **comentários `##` dentro do JSON** da política da fila (JSON não aceita comentário) e o **nome fixo** `sfgalertaproduto`. Isso derruba o Plan com:
`Error: "policy" contains an invalid JSON: invalid character '#'`.

1. Abra `infra/main.tf`.
2. Selecione **da linha `locals {` até o último `}` do arquivo** (≈ linhas 40 a 72) → **Delete**.
3. Cole no lugar:

```hcl
locals {
  sqs_policy = <<EOF
{
  "Version": "2012-10-17",
  "Id": "__default_policy_ID",
  "Statement": [
    {
      "Sid": "Stmt1234",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:sa-east-1:${var.account_id}:${var.sqsname}",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:sa-east-1:${var.account_id_sns}:sfg_eventbridge"
        }
      }
    },
    {
      "Sid": "__owner_statement",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::${var.account_id}:root"
      },
      "Action": "SQS:*",
      "Resource": "arn:aws:sqs:sa-east-1:${var.account_id}:${var.sqsname}"
    }
  ]
}
EOF
}
```

4. O `EOF` de baixo tem que ficar **sozinho na linha, encostado na margem esquerda** (sem espaço antes).
5. **Ctrl+S**.
6. Confira com **Ctrl+F**:
   - `sfgalertaproduto` → *No results*
   - `##` → não pode aparecer **entre** `<<EOF` e `EOF`

> As linhas 1 a 38 do `main.tf` (fila, `aws_sqs_queue_policy` e inscrição no SNS) **não mudam**.

---

## 3. `infra/inventories/dev/terraform.tfvars`

**Ctrl+A** → **Delete** → cole → **Ctrl+S**

```hcl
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

sqsname        = "mx3-captura-sftp-dev"  ## Nome do SQS na sua conta
account_id     = 338890946726            ## Conta de desenvolvimento (Tesourariamurex)
account_id_sns = 645236067732            ## NAO ALTERAR (conta Hubble dev)

######################################
# TAGs necessarias
######################################

tech_team_email         = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"  ## usado na tag da fila (main.tf)
sqs_data_classification = "Interna"    # Os valores permitidos sao: "Restrita", "Interna", "Confidencial", "Publica"
```

> Os `tfvars` de **hom** e **prod** ficam como vieram do zip por enquanto (só são lidos quando promover). Antes de promover, eles vão precisar das mesmas trocas, inclusive a linha `tech_team_email`.

---

## 4. `.iupipes.yml` (raiz do repositório)

**Ctrl+A** → **Delete** → cole → **Ctrl+S**

```yaml
project:
  language: terraform

deploy:
  aws:
    dev:
      account: "338890946726" ## Conta de desenvolvimento (Tesourariamurex)
      region: "sa-east-1"
    hom:
      account: "CONTA_HOM"    ## TROCAR pela conta de homologacao (mesma do .iupipes.yml da Lambda)
      region: "sa-east-1"
    prod:
      account: "CONTA_PROD"   ## TROCAR pela conta de producao (mesma do .iupipes.yml da Lambda)
      region: "sa-east-1"

infra:
  terraform:
    working-directory: "./infra"
    node-version: "16"
    version:  "1.1.7"
    log-trace: "false"
    destroy: "false"
    aws-statefile-acl: "private"
    aws-s3-data-retention: 0
    aws-s3-data-classification: "Interna"
    aws-tech-team-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    aws-owner-contact-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"

taac:
  dev:
    failOnError: false ##Em caso de teste com falha, o step do taac apresenta erro(fica vermelho)
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL" ##Tipo de maquina codebuild provisionado para executar o teste
  hom:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
```

- Troque `CONTA_HOM` e `CONTA_PROD` pelos números do `.iupipes.yml` do repositório `itau-mx3-app-lambdacaptura-sftp` (mantenha as aspas).
- Confira com **Ctrl+Shift+F**: `CONTA_`, `XXXX` e `EMAIL@` → *No results*.
- Se a esteira reclamar da **versão do Terraform**, troque `"1.1.7"` por `"1.5.7"`.

> Se a esteira já estava passando no Init com o `.iupipes.yml` atual do repositório, pode manter o atual e só conferir que `dev` → `account: "338890946726"` e que não sobrou `EMAIL@` nem `XXXX`.

---

## 5. Console AWS: apagar o que foi criado à mão (antes do Apply)

Senão dá `QueueAlreadyExists` / `ResourceConflictException`.

1. **Lambda** → `mx3-captura-sftp-dev` → **Configuração** → **Gatilhos** → marque a **SQS** → **Excluir**.
2. **SQS** → **Filas** → marque `mx3-captura-sftp-dev` → **Excluir** → digite `confirmar` → **Excluir**.
3. Espere **60 segundos**.

---

## 6. Subir (GitHub Desktop)

1. **Current repository:** `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp` · **Current branch:** `feature/sqs-captura`.
2. Aba **Changes**: `infra/main.tf`, `infra/inventories/dev/terraform.tfvars`, `.iupipes.yml` (e `outputs.tf` apagado, se ainda não tinha subido).
3. **Summary:**
   ```
   fix: sqs policy sem comentarios, tfvars e iupipes de dev
   ```
4. **Commit to feature/sqs-captura** → **Push origin**.
5. Acompanhe a esteira (aba **Actions**):

| Passo | Esperado |
|---|---|
| Terraform Init | ✅ (já passava) |
| Terraform Validate | ✅ `Success! The configuration is valid.` (já passava) |
| Terraform Plan | ✅ deve listar `aws_kms_key`, `aws_kms_alias`, `aws_sqs_queue.terraform_queue`, `aws_sqs_queue_policy.terraform_policy` e `aws_sns_topic_subscription.user_updates_sqs_target` |
| Validate IUConfia | ✅ |
| Terraform Apply | ✅ |

- **Warnings** amarelos de *undeclared variable* (`region`, `github_repo_id`, `github_repo_name`, `iupipes_environment`…) **não derrubam** a esteira. Pode ignorar.
- Se aparecer `Error: No value for required variable "X"`: falta a variável `X` no `tfvars` de dev. Me mande o nome.
- Qualquer outro `Error:`: **Search logs** → `Error:` → print.

---

## 7. Conferir no console

1. **SQS** → `mx3-captura-sftp-dev`:
   - **ARN:** `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev`
   - **Criptografia:** SSE-KMS (alias `mx3-captura-sftp-dev`)
   - Aba **Assinaturas do SNS:** `arn:aws:sns:sa-east-1:645236067732:sfg_eventbridge` → **Confirmado**
   - Aba **Política de acesso:** os `Resource` terminam em `:mx3-captura-sftp-dev`
2. **KMS** → **Chaves gerenciadas pelo cliente** → alias `mx3-captura-sftp-dev`.

---

## 8. Gatilho na Lambda (repositório **da Lambda**)

Só depois do passo 7 OK (a fila precisa existir).

Repositório `itau-mx3-app-lambdacaptura-sftp` → `infra/main.tf` → **Ctrl+End** → **Enter** duas vezes → cole:

```hcl

###################################
# Gatilho: SQS da captura SFTP -> Lambda (passo 6 da doc da Hubble)
###################################
resource "aws_lambda_event_source_mapping" "sqs_captura_sftp" {
  event_source_arn        = "arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev"
  function_name           = module.lambda.lambda_function_arn
  batch_size              = 1
  function_response_types = ["ReportBatchItemFailures"]
}
```

**Ctrl+S** → GitHub Desktop (repositório da Lambda) → **Summary:** `feat: gatilho sqs via terraform` → **Commit** → **Push origin** → esteira verde.

Conferir: **Lambda** → `mx3-captura-sftp-dev` → **Configuração** → **Gatilhos** → SQS **Habilitado**.

> A policy da Lambda já tem `ConsumirSqs` para `mx3-captura-sftp-dev` e `kms:Decrypt` em `key/*` da conta, então ela consegue ler a fila criptografada.

---

## 9. Teste do gatilho

1. **SQS** → `mx3-captura-sftp-dev` → **Enviar e receber mensagens** → corpo:
   ```json
   {"Records": [{"s3": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-gatilho-sqs.txt"}}}]}
   ```
   → **Enviar mensagem**.
2. **CloudWatch** → **Logs Insights** → classe **Essentials (Formerly Infrequent Access)** → grupo `/aws/lambda/mx3-captura-sftp-dev` → **1h**:
   ```
   fields @timestamp, @message
   | sort @timestamp desc
   | limit 50
   ```
3. Esperado: `NoSuchKey` no `GetObject` = **a fila acionou a Lambda** ✅
4. **SQS** → **Limpar** → `limpar` → **Limpar**.

---

## Checklist

- [ ] 1. `infra/` igual ao zip, sem `outputs.tf`
- [ ] 2. Bloco `locals` do `main.tf` substituído (sem `##` e sem `sfgalertaproduto`)
- [ ] 3. `tfvars` de dev colado (com `tech_team_email`)
- [ ] 4. `.iupipes.yml` conferido, `CONTA_HOM`/`CONTA_PROD` trocados
- [ ] 5. Fila e gatilho do console apagados + 60 s
- [ ] 6. Push e esteira verde até o Apply
- [ ] 7. Fila, KMS e assinatura do SNS conferidos
- [ ] 8. Gatilho na Lambda via Terraform, **Habilitado**
- [ ] 9. Teste com `NoSuchKey` + fila limpa
