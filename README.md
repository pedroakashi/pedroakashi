# SQS da captura SFTP: passo a passo completo (do zero)

Objetivo: criar, **pela pipeline**, a fila SQS que aciona a Lambda de captura, seguindo o tutorial **Guia de Início Rápido – Infra Terraform** do IU Pipes 2.0 e a seção **"Criação do SQS – Opcional"** da doc da Hubble.

## Valores usados (mantenha iguais em tudo)

| O quê | Valor |
|---|---|
| Repositório novo (SQS) | `itau-mx3-infra-sqscaptura-sftp` |
| Branch | `feature/sqs-captura` |
| Conta dev | `338890946726` (Tesourariamurex) |
| Contas hom / prod | as mesmas do `.iupipes.yml` do repositório `itau-mx3-app-lambdacaptura-sftp` |
| Fila | `mx3-captura-sftp-dev` |
| ARN da fila | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` |
| Lambda que a fila aciona | `mx3-captura-sftp-dev` |
| E-mail do time | `CRTRTProdOpsNovosProdutos@correio.itau.com.br` |
| Squad | `Plataforma Offshore` |

> O nome da fila tem que ser **exatamente** `mx3-captura-sftp-dev`: é o que está no bloco `ConsumirSqs` da policy da Lambda.

---

## Passo 1: Criar o repositório pelo IU Pipes 2.0

1. Abra o **Setup do IU Pipes 2.0** (link que o Well mandou).
2. Selecione **[Cloud Pública] Criação de repositório de infra**.
3. Preencha:

   | Campo | O que colocar |
   |---|---|
   | **Nome do repositório** | `itau-mx3-infra-sqscaptura-sftp` |
   | **Descrição** | `Fila SQS que aciona a Lambda de captura do fluxo SFTP (FTF / Squad Hubble)` |
   | **Template** | `itau-up2-template-infra-terraform` |
   | **Módulo** | `com-módulo-infra-terraform-padrão` |
   | **Contas AWS** | dev `338890946726` + hom e prod (copie do `.iupipes.yml` do repositório da Lambda) |

4. Envie e **aguarde a criação automática** do repositório.

> Se o formulário recusar o nome (ex.: exigir o prefixo `itau-up2-infra-`), use o padrão que ele pedir e anote o nome final. Se aparecer algum campo que não está na tabela, tire print e me mande antes de enviar.

---

## Passo 2: Clonar o repositório novo e criar a branch

1. Abra o **GitHub Desktop**.
2. **File** → **Clone repository** → aba **GitHub.com** (ou **URL**).
3. Procure `itau-mx3-infra-sqscaptura-sftp` e selecione.
4. **Local path:** confira que termina em
   ```
   Documents\GitHub\itau-mx3-infra-sqscaptura-sftp
   ```
   (pasta própria, **fora** da pasta da Lambda).
5. **Clone**.
6. No topo, **Current branch** → **New branch** → digite:
   ```
   feature/sqs-captura
   ```
   → **Create branch**.
7. Abra no VS Code: **Repository** → **Open in Visual Studio Code** (ou no VS Code: **File** → **Open Folder** → a pasta acima).

**Deve aparecer** algo parecido com isto no Explorer do VS Code:

```
itau-mx3-infra-sqscaptura-sftp/
├── .github/
│   └── workflows/
├── infra/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.tf
├── iamsr/
│   ├── policy/
│   └── trust/
├── .iupipes.yml
└── README.md
```

> **Não mexa** no `infra/backend.tf`, na pasta `.github/` nem na pasta `iamsr/` (a fila não cria role).

---

## Passo 3: Pegar o template da Hubble (`sqsSFG.zip`)

O download direto do zip veio corrompido. Clonando o repositório da doc, ele vem completo.

1. GitHub Desktop → **File** → **Clone repository** → aba **URL**.
2. Cole:
   ```
   https://github.com/itau-corp-commons/itau-o0-doc-portalhubble
   ```
3. **Local path:** deixe numa pasta própria:
   ```
   Documents\GitHub\itau-o0-doc-portalhubble
   ```
4. **Clone** (pode demorar alguns minutos).
5. No Explorador de Arquivos, abra `Documents\GitHub\itau-o0-doc-portalhubble\static`.
6. **Copie** o `sqsSFG.zip` para a **Área de Trabalho** e abra por lá.

> **Não altere nada e não faça commit** no `itau-o0-doc-portalhubble`. Ele é só para pegar o zip.

Agora siga **um** dos caminhos:

| O zip abriu? | Caminho |
|---|---|
| **Sim**, e dentro tem `infra/`, `.iupipes.yml` etc. | **Passo 4A** (template oficial da Hubble) |
| **Não**, continua "pasta compactada inválida" | **Passo 4B** (arquivos prontos abaixo) |

---

## Passo 4A: Usar o template da Hubble (se o zip abriu)

1. Selecione **tudo** que está dentro do zip → **Ctrl+C**.
2. Cole dentro de `Documents\GitHub\itau-mx3-infra-sqscaptura-sftp` → quando o Windows perguntar, **Substituir os arquivos no destino**.
3. No VS Code, abra e me mande (print ou **Ctrl+A** / **Ctrl+C** e cole no chat):
   - todos os arquivos de `infra/inventories/dev/`
   - `infra/main.tf`
   - `.iupipes.yml`
4. Eu te devolvo os arquivos preenchidos com os valores da MX3. Depois pule para o **Passo 5**.

---

## Passo 4B: Colar os arquivos prontos (se o zip não abriu)

Para **cada** arquivo abaixo:
1. No VS Code, abra o arquivo no caminho indicado (se não existir: botão direito na pasta → **New File** → digite o nome).
2. **Ctrl+A** → **Delete**.
3. Copie o conteúdo da caixa → **Ctrl+V**.
4. **Ctrl+S** (a bolinha branca da aba tem que virar **X**).

> Dica: ative **File** → **Auto Save** para não esquecer de salvar.

### 4B.1 `.iupipes.yml` (raiz do repositório)

```yaml
project:
  language: terraform

deploy:
  aws:
    dev:
      account: "338890946726"               # Tesourariamurex DEV
      region: "sa-east-1"
    hom:
      account: "COPIAR_DO_IUPIPES_DA_LAMBDA" # conta de HOM (mesmo valor do repo itau-mx3-app-lambdacaptura-sftp)
      region: "sa-east-1"
    prod:
      account: "COPIAR_DO_IUPIPES_DA_LAMBDA" # conta de PROD (mesmo valor do repo itau-mx3-app-lambdacaptura-sftp)
      region: "sa-east-1"

infra:
  terraform:
    working-directory: "./infra"
    version: "1.5.7"
    log-trace: "false"
    destroy: "false"
    aws-statefile-acl: "private"
    aws-s3-data-retention: 0
    aws-s3-data-classification: "Interna"
    aws-tech-team-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    aws-owner-contact-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"

taac:
  dev:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
  hom:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
```

Depois de colar: troque os dois `COPIAR_DO_IUPIPES_DA_LAMBDA` (linhas de **hom** e **prod**) pelos números de conta que estão no `.iupipes.yml` do repositório `itau-mx3-app-lambdacaptura-sftp`. Mantenha as aspas.
Confira com **Ctrl+F** → `COPIAR` → tem que dar *No results*.

### 4B.2 `infra/main.tf`

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.region
}

data "aws_caller_identity" "current" {}

locals {
  queue_name = "mx3-captura-sftp-${var.environment}"

  tags = {
    sigla              = var.sigla
    squad              = var.squad_id
    "owner-team-email" = var.owner_team_email
    "tech-team-email"  = var.tech_team_email
    ambiente           = var.environment
    ManagedBy          = "Terraform"
  }
}

###################################
# Fila SQS que aciona a Lambda de captura (mx3-captura-sftp-<amb>)
###################################
resource "aws_sqs_queue" "captura_sftp" {
  name                       = local.queue_name
  visibility_timeout_seconds = var.visibility_timeout_seconds # >= timeout da Lambda (900 s)
  message_retention_seconds  = var.message_retention_seconds
  receive_wait_time_seconds  = 20
  sqs_managed_sse_enabled    = true

  tags = local.tags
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
# Só é criada se hubble_sns_topic_arn estiver preenchido E
# subscribe_hubble_sns = true (confirmar com a Hubble quem faz a inscrição)
###################################
resource "aws_sns_topic_subscription" "hubble" {
  count = var.hubble_sns_topic_arn != "" && var.subscribe_hubble_sns ? 1 : 0

  topic_arn = var.hubble_sns_topic_arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.captura_sftp.arn
}
```

> Se existir **outro arquivo** em `infra/` com `provider "aws"` (ex.: `providers.tf` ou dentro do `backend.tf`), **apague** do `main.tf` o bloco `terraform { ... }` e o bloco `provider "aws" { ... }` do topo. Dois blocos iguais dão erro de "Duplicate".

### 4B.3 `infra/variables.tf`

```hcl
variable "region" {
  description = "AWS Region"
  type        = string
  default     = "sa-east-1"
}

variable "environment" {
  description = "Ambiente (dev, hom, prod)"
  type        = string
  default     = "dev"
}

variable "sigla" {
  description = "Sigla do sistema"
  type        = string
  default     = "mx3"
}

variable "squad_id" {
  description = "Squad responsável"
  type        = string
}

variable "owner_team_email" {
  description = "Owner team email"
  type        = string
}

variable "tech_team_email" {
  description = "Tech team email"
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

# Variáveis que a pipeline do IU Pipes acrescenta no tfvars
variable "iupipes_environment" {
  type    = string
  default = ""
}

variable "iupipes_build_version" {
  type    = string
  default = ""
}
```

### 4B.4 `infra/outputs.tf`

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

### 4B.5 `infra/inventories/dev/terraform.tfvars`

Se as pastas `inventories` e `dev` não existirem dentro de `infra/`: botão direito em `infra` → **New Folder** → `inventories`; botão direito em `inventories` → **New Folder** → `dev`; botão direito em `dev` → **New File** → `terraform.tfvars`.

```hcl
###########################################################################
# SQS da captura SFTP - Desenvolvimento
###########################################################################
environment      = "dev"
sigla            = "mx3"
squad_id         = "Plataforma Offshore"
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"

visibility_timeout_seconds = 5400   # 90 min (6x o timeout de 900 s da Lambda)
message_retention_seconds  = 345600 # 4 dias

# Preencher quando o Danillo passar o ARN do tópico SNS do FTF (dev):
hubble_sns_topic_arn = ""
subscribe_hubble_sns = false # true só se a Hubble pedir que a inscrição seja feita do nosso lado
```

### 4B.6 Conferir a estrutura

No Explorer do VS Code deve ficar:

```
itau-mx3-infra-sqscaptura-sftp/
├── .github/                         (do template, não mexer)
├── infra/
│   ├── backend.tf                   (do template, não mexer)
│   ├── main.tf                      ← colado
│   ├── variables.tf                 ← colado
│   ├── outputs.tf                   ← colado
│   └── inventories/
│       └── dev/
│           └── terraform.tfvars     ← colado
├── iamsr/                           (do template, não mexer)
├── .iupipes.yml                     ← colado (contas hom/prod trocadas)
└── README.md
```

> Se o template **não** tinha a pasta `inventories` e a pipeline reclamar que não achou o `terraform.tfvars`, me mande o print do erro: aí os valores vão para outro arquivo.

---

## Passo 5: Apagar a fila e o gatilho criados pelo console

A pipeline vai criar a fila com o **mesmo nome**. Se a do console existir, dá `QueueAlreadyExists`.

1. Console → **Lambda** → **Funções** → `mx3-captura-sftp-dev` → aba **Configuração** → **Gatilhos**.
2. Marque o gatilho **SQS** → **Excluir** → confirme.
3. Console → **SQS** → **Filas** → marque `mx3-captura-sftp-dev` → **Excluir** → digite `confirmar` → **Excluir**.
4. **Espere 60 segundos** antes de rodar a pipeline (a AWS bloqueia recriar uma fila com o mesmo nome logo depois de apagar).

---

## Passo 6: Commit, push e Pull Request

1. GitHub Desktop → confira no topo:
   - **Current repository:** `itau-mx3-infra-sqscaptura-sftp`
   - **Current branch:** `feature/sqs-captura`
2. Aba **Changes**: devem aparecer os arquivos do Passo 4.
3. **Summary:**
   ```
   feat: fila sqs da captura sftp
   ```
4. **Commit to feature/sqs-captura** → **Publish branch**.
5. Clique em **Preview Pull Request** / **Create Pull Request** (abre o navegador).
6. **base:** `develop` (é o que o guia indica; se não existir, `main`) · **compare:** `feature/sqs-captura`.
7. **Título:** `feat: fila sqs da captura sftp` → **Create pull request**.

---

## Passo 7: Acompanhar a pipeline

1. No GitHub do repositório → aba **Actions** (ou no PR → **Checks**).
2. Os passos têm que ficar verdes, nesta ordem:
   - **Terraform Init**
   - **Terraform Fmt**
   - **Terraform Validate**
   - **Terraform Plan**: deve mostrar `Plan: 2 to add, 0 to change, 0 to destroy` (a fila e a política dela)
   - **Terraform Apply**
3. Se algum ficar vermelho: clique nele → **Search logs** → `Error:` → me mande o print da linha e das 10 de baixo.

---

## Passo 8: Verificar a fila no console

1. Console → **SQS** → **Filas** → `mx3-captura-sftp-dev`.
2. Em **Detalhes**, confira:

   | Campo | Valor esperado |
   |---|---|
   | **ARN** | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` |
   | **Tempo limite de visibilidade** | `1 hora 30 minutos` |
   | **Criptografia** | SSE-SQS |

3. Aba **Tags**: `sigla = mx3`, `ManagedBy = Terraform` etc.

---

## Passo 9: Religar a fila na Lambda

1. Console → **Lambda** → `mx3-captura-sftp-dev` → **Visão geral da função** → **+ Adicionar gatilho**.
2. Preencha:

   | Campo | Valor |
   |---|---|
   | **Selecione uma origem** | `SQS` |
   | **Fila SQS** | `mx3-captura-sftp-dev` |
   | **Ativar gatilho** | marcado |
   | **Tamanho do lote** | `1` |
   | **Configuração adicional** → **Relatar falhas de itens em lote** | marcado |

3. **Adicionar** → em **Configuração** → **Gatilhos**, estado **Habilitado**.

---

## Passo 10: Testar o gatilho

1. **SQS** → `mx3-captura-sftp-dev` → **Enviar e receber mensagens**.
2. Em **Corpo da mensagem**, cole:
   ```json
   {"Records": [{"s3": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-gatilho-sqs.txt"}}}]}
   ```
3. **Enviar mensagem**.
4. **CloudWatch** → **Logs Insights** → **Classe de log:** `Essentials (Formerly Infrequent Access)` → **Grupo de logs:** `/aws/lambda/mx3-captura-sftp-dev` → período **1h** → consulta:
   ```
   fields @timestamp, @message
   | sort @timestamp desc
   | limit 50
   ```
5. **Deve aparecer:**
   ```
   [ERROR] mensagem ...: An error occurred (NoSuchKey) when calling the GetObject operation
   ```
   = a fila acionou a Lambda sozinha ✅
6. **Limpe a fila:** **SQS** → `mx3-captura-sftp-dev` → **Limpar** → digite `limpar` → **Limpar**.

---

## Passo 11: Conectar no SNS da Hubble (quando o Danillo passar o ARN)

Só faça este passo se você usou o **Passo 4B**. (Se usou o template da Hubble no 4A, eu ajusto o arquivo deles.)

1. Abra `infra/inventories/dev/terraform.tfvars` e troque as duas últimas linhas por:
   ```hcl
   hubble_sns_topic_arn = "COLE-AQUI-O-ARN-QUE-O-DANILLO-PASSAR"
   subscribe_hubble_sns = false
   ```
   - Deixe `false` se a **Hubble** faz a inscrição da fila no tópico deles.
   - Use `true` só se a Hubble disser que a inscrição é feita **do nosso lado**.
2. **Ctrl+S** → GitHub Desktop → **Summary:** `feat: conecta fila no sns da hubble` → **Commit** → **Push origin**.
3. Pipeline verde → **SQS** → `mx3-captura-sftp-dev` → aba **Assinaturas do SNS**: o tópico da conta `645236067732` aparece como **Confirmado**.

---

## Checklist

- [ ] Passo 1: repositório `itau-mx3-infra-sqscaptura-sftp` criado no IU Pipes 2.0
- [ ] Passo 2: clonado, branch `feature/sqs-captura` criada
- [ ] Passo 3: `sqsSFG.zip` pego pelo clone da doc
- [ ] Passo 4A ou 4B: arquivos no lugar, contas hom/prod preenchidas
- [ ] Passo 5: gatilho e fila do console apagados + 60 s de espera
- [ ] Passo 6: commit, push e PR para `develop`
- [ ] Passo 7: pipeline verde (`2 to add`)
- [ ] Passo 8: fila conferida no console
- [ ] Passo 9: gatilho religado na Lambda
- [ ] Passo 10: teste com `NoSuchKey` + fila limpa
- [ ] Passo 11: ARN do SNS preenchido (quando a Hubble passar)
