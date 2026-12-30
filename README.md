# SQS da captura SFTP com o template oficial da Hubble (`itau-fx2-infra-sfg-alerta-sqs`)

Repositório de destino: `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp` · Branch: `feature/sqs-captura`

O template cria **3 coisas**: uma chave **KMS**, a **fila SQS** (criptografada com essa chave) e a **inscrição da fila no SNS da Hubble** (`sfg_eventbridge`). Ou seja: com ele, a parte do SNS já sai pronta e não precisa pedir ao Danillo.

| Ambiente | Fila | ARN da fila | Conta Hubble (SNS) |
|---|---|---|---|
| dev | `mx3-captura-sftp-dev` | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` | `645236067732` |
| hom | `mx3-captura-sftp-hom` | (conta de hom) | `129200288692` |
| prod | `mx3-captura-sftp-prod` | (conta de prod) | `318452233080` |

---

## Passo 1: Copiar o template para dentro do repositório

1. Abra `Documents\GitHub\itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp\infra`.
2. **Apague tudo** que está dentro dela (`main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, pasta `inventories`).
3. Copie **todo o conteúdo** de `Área de Trabalho\itau-fx2-infra-sfg-alerta-sqs\infra\` e cole dentro da pasta `infra` do repositório.
4. Copie o `.iupipes.yml` do zip (`Área de Trabalho\itau-fx2-infra-sfg-alerta-sqs\.iupipes.yml`) para a **raiz** do repositório → **Substituir**.
5. **Não copie** `.github` nem `tests` do zip.

> Daqui pra frente, edite **os arquivos dentro do repositório**, não os da Área de Trabalho. No VS Code, confira no caminho do topo (breadcrumb) que aparece `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp`, e não `Desktop`.

---

## Passo 2: Corrigir o nome da fila dentro do `infra/main.tf` ⚠️

O template tem o nome de exemplo **escrito fixo** em dois lugares da política da fila (linhas 53 e 67):

```
"Resource": "arn:aws:sqs:sa-east-1:${var.account_id}:sfgalertaproduto"
```

Se ficar assim, a política aponta para uma fila que não existe e o **SNS da Hubble não consegue entregar mensagem** na nossa fila.

1. Abra `infra/main.tf` (do repositório).
2. **Ctrl+H**.
3. Em cima:
   ```
   sfgalertaproduto
   ```
4. Embaixo:
   ```
   ${var.sqsname}
   ```
5. **Replace All** → devem ser trocadas **2** ocorrências.
6. As duas linhas devem ficar:
   ```
   "Resource": "arn:aws:sqs:sa-east-1:${var.account_id}:${var.sqsname}",
   ```
   ```
   "Resource": "arn:aws:sqs:sa-east-1:${var.account_id}:${var.sqsname}"
   ```
   (a da linha 53 termina com vírgula, a da 67 não. Não mexa nas vírgulas)
7. **Ctrl+S**.

> **Me mande um print das linhas 24 a 37 do `main.tf`** (o bloco `filter_policy`, parte `"object"` → `"key"`). É ali que o template filtra **quais arquivos** avisam a fila (provavelmente pelo prefixo da pasta da sigla). Preciso conferir se tem algo para trocar por `MX3/`.

---

## Passo 3: `infra/inventories/dev/terraform.tfvars`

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
account_id     = 338890946726  ## Conta de desenvolvimento (Tesourariamurex)
account_id_sns = 645236067732  ## NAO ALTERAR (conta Hubble)

######################################
# TAGs necessarias
######################################


sqs_data_classification = "Interna"    # Os valores permitidos sao: "Restrita", "Interna", "Confidencial", "Publica"
```

---

## Passo 4: `infra/inventories/hom/terraform.tfvars`

```hcl
######################################
# Parametros obrigatorios NAO ALTERAR
######################################

env    = "homolog"
region = "sa-east-1"

description             = "KMS key to be used in the IFaaS"
alias                   = "alias/mx3-captura-sftp-hom"
deletion_window_in_days = 10
enable_key_rotation     = true

tags = {
    Environment         = "hom"
    Automation          = "Terraform"
    tech-team-email     = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    owner-contact-email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    FeatureName         = "mx3-captura-sftp"
    kms_type            = "internal"
}

######################################
# Parametros para o deploy do SQS
######################################

sqsname        = "mx3-captura-sftp-hom"  ## Nome do SQS na sua conta
account_id     = CONTA_HOM  ## TROCAR pela conta de homologacao (12 digitos, sem aspas)
account_id_sns = 129200288692  ## NAO ALTERAR (conta Hubble)

######################################
# TAGs necessarias
######################################


sqs_data_classification = "Interna"    # Os valores permitidos sao: "Restrita", "Interna", "Confidencial", "Publica"
```

Troque `CONTA_HOM` pelos 12 dígitos da conta de homologação (**sem aspas**). O `env = "homolog"` é do template e fica assim mesmo.

---

## Passo 5: `infra/inventories/prod/terraform.tfvars`

```hcl
######################################
# Parametros obrigatorios NAO ALTERAR
######################################

env    = "prod"
region = "sa-east-1"

description             = "KMS key to be used in the IFaaS"
alias                   = "alias/mx3-captura-sftp-prod"
deletion_window_in_days = 10
enable_key_rotation     = true

tags = {
    Environment         = "prod"
    Automation          = "Terraform"
    tech-team-email     = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    owner-contact-email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    FeatureName         = "mx3-captura-sftp"
    kms_type            = "internal"
}

######################################
# Parametros para o deploy do SQS
######################################

sqsname        = "mx3-captura-sftp-prod"  ## Nome do SQS na sua conta
account_id     = CONTA_PROD  ## TROCAR pela conta de producao (12 digitos, sem aspas)
account_id_sns = 318452233080  ## NAO ALTERAR (conta Hubble)

######################################
# TAGs necessarias
######################################


sqs_data_classification = "Interna"    # Os valores permitidos sao: "Restrita", "Interna", "Confidencial", "Publica"
```

Troque `CONTA_PROD` pelos 12 dígitos da conta de produção (**sem aspas**).

> Os números de hom e prod estão no `.iupipes.yml` do repositório `itau-mx3-app-lambdacaptura-sftp`.

---

## Passo 6: `.iupipes.yml` (raiz do repositório)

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

Troque `CONTA_HOM` e `CONTA_PROD` (aqui **com** aspas).
Depois: **Ctrl+Shift+F** → busque `CONTA_` e `EMAIL@` → os dois têm que dar *No results*.

---

## Passo 7: Apagar a fila e o gatilho do console

1. **Lambda** → `mx3-captura-sftp-dev` → **Configuração** → **Gatilhos** → marque a **SQS** → **Excluir**.
2. **SQS** → `mx3-captura-sftp-dev` → **Excluir** → `confirmar` → **Excluir**.
3. Espere **60 segundos**.

---

## Passo 8: Commit, push, PR e pipeline (só até dev)

1. GitHub Desktop → **Current repository:** `itau-mx3-infra-itau-mx3-infra-sqscaptura-sftp` · **Branch:** `feature/sqs-captura`.
2. **Summary:** `feat: fila sqs da captura sftp (template hubble)` → **Commit** → **Publish branch** → **Create Pull Request** para `develop`.
3. **Actions** → no **Plan** deve aparecer `Plan: 5 to add` (chave KMS, alias, fila, política da fila, inscrição no SNS). Pode variar 1 a mais/menos conforme o template.
4. Se ficar vermelho: **Search logs** → `Error:` → me mande o print.

---

## Passo 9: Conferir

1. **SQS** → `mx3-captura-sftp-dev`:
   - **ARN:** `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev`
   - Aba **Assinaturas do SNS** → tópico `arn:aws:sns:sa-east-1:645236067732:sfg_eventbridge` com status **Confirmado**
   - Aba **Política de acesso** → o `Resource` termina em `:mx3-captura-sftp-dev` (não `sfgalertaproduto`)
2. **KMS** → **Chaves gerenciadas pelo cliente** → alias `mx3-captura-sftp-dev`.

---

## Passo 10: Gatilho na Lambda (passo 6 da doc)

Repositório **da Lambda** (`itau-mx3-app-lambdacaptura-sftp`) → `infra/main.tf` → **Ctrl+End** → **Enter** duas vezes → cole:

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

**Ctrl+S** → Commit `feat: gatilho sqs via terraform` → **Push origin** → pipeline verde → **Lambda** → **Configuração** → **Gatilhos**: SQS **Habilitado**.

---

## Checklist

- [ ] Template copiado para `infra/` do repositório (sem `.github`/`tests` do zip)
- [ ] `sfgalertaproduto` trocado por `${var.sqsname}` no `main.tf` (2 ocorrências)
- [ ] Print do `filter_policy` (linhas 24-37) enviado
- [ ] tfvars de dev, hom e prod colados; `CONTA_HOM`/`CONTA_PROD` trocados
- [ ] `.iupipes.yml` colado; busca por `CONTA_` e `EMAIL@` sem resultados
- [ ] Fila e gatilho do console apagados (+60 s)
- [ ] Pipeline da SQS verde em dev; assinatura do SNS **Confirmado**
- [ ] Gatilho na Lambda via Terraform, **Habilitado**
