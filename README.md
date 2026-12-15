# Arquivos do PR `feature/efs-murex-dev` (gravardadosmurexuruguai)

Copie o conteúdo de cada quadro **inteiro** e cole por cima do arquivo indicado (Ctrl + A no arquivo → Ctrl + V).

---

## 1. `infra/inventories/dev/terraform.tfvars`

```hcl
##############################################################################
# Configurações básicas do recurso no ambiente de Desenvolvimento
##############################################################################
availability_zones = ["sa-east-1b"]
function_name      = "gravardadosmurexuruguai"
runtime            = "python3.12"
handler            = "lambda_function.lambda_handler"
description        = "Consome a SQS de curvas e gera o XML do Murex Uruguai"
account_name       = "Tesourariamurex"
environment_variables = {
  "ENVIRONMENT"         = "DEV",
  "VALIDATE"            = "TRUE",
  "AWS_REGION_NAME"     = "sa-east-1",
  "TABLE_NAME"          = "murex-curves-capture-dev",
  "CURVAS_MUREX_CONFIG" = "curvas_murex_dev_teste.json",
  "TEMPLATES_BUCKET"    = "mx3-murex-curvas-dev",
  "TEMPLATES_PREFIX"    = "templates/dev/BASE/curva/v1/",
  "TEMPLATE_CURVA"      = "curva_template.xml",
  "DESTINO"             = "s3",
  "SAIDA_BUCKET"        = "mx3-murex-curvas-dev",
  "SAIDA_PREFIX"        = "saida/dev/",
  "SAIDA_DIR"           = "/mnt/murex",
  "LOG_JSON"            = "true"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
squad_id         = "Plataforma Offshore"
sigla            = "mx3"

timeout         = 25
memory_size     = 512
fila_curvas_arn = "arn:aws:sqs:sa-east-1:338890946726:murex-curves-queue-dev"

##############################################################################
# O módulo já cria por padrão um security group para a Lambda, use a seção abaixo se quiser adicionar regras de outbound
# OBS: No produto Lambda não é necessário configurar as regras de inbound
# Por padrão o módulo já adiciona regras de outbound para os seguintes IPs e portas:
# 10.0.0.0/8, 172.16.0.0/12 e 192.168.0.0/16 (RFC1918) e 0.0.0.0/0 para acesso a APIs
##############################################################################
# egress_rules = [
#   {
#     description     = "Regra de outbound adicional"
#     from_port       = 443
#     to_port         = 443
#     protocol        = "tcp"
#     cidr_blocks     = ["192.168.0.0/16"]
#     self            = false
#     security_groups = null
#     prefix_list_ids = null
#   }
# ]

##############################################################################
# Configuração do CodeDeploy
##############################################################################
deployment_alias                       = "dev"                             # Alias do ambiente de deploy.
deployment_auto_rollback_using_cw      = false                             # Habilita autorollback.
deployment_auto_rollback_using_cw_mode = "CONSERVATIVE"                    # CONSERVATIVE(default) OR AGRESSIVE.
deployment_strategy                    = "CodeDeployDefault.LambdaAllAtOnce" # Consulte as estratégias de deploy na documentação do CodeDeploy

##############################################################################
# Configuração do Datadog Agent - As layers, variáveis de ambiente e tags obrigatórias serão configuradas automáticamente ao habilitar
# OBS: em dev e hom a api_key é obrigatória quando enable = true. Gere a chave por serviço no portal OllyUtils (fluxo OnDemand)
# https://github-pages.cloud.itau.com.br/itau-ln6-doc-observabilidade/docs/jornadas/FluxoOnDemandDEVHOM/
##############################################################################
datadog_configuration = {
  enable = true # Já habilita o envio de logs para o Datadog, será adicionada uma Layer na sua Lambda.
  tags = {
    "sigla"          = "mx3"
    "squad"          = "Plataforma Offshore"
    "condominio"     = "devops"
    "produto"        = "Tesourariamurex"
    "jornada"        = "integracao-curvas"
    "fluxo"          = "gravardadosmurexuruguai"
    "cloud_provider" = "aws"
    "account_id"     = "338890946726"
    "sigla_app"      = "MX3-L1072"
    "repo_url"       = "https://github.com/itau-corp/itau-mx3-app-lambdagravardadosmurexuruguai"
    "env"            = "dev"
  }
  api_key       = "org-itau-dev-mx3-tesourariamurex-gravardadosmurexuruguai"
  service       = "curvas-mx3-gravardadosmurexuruguai"
  trace_enabled = false
}
```

> O `DESTINO` fica `"s3"` por enquanto. Ele só muda para `"efs"` depois de o EFS estar montado na Lambda e testado.

---

## 2. `infra/iamsr/policy/policy-lambda-iamsr.json`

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
            "Resource": "arn:aws:sqs:sa-east-1:*:murex-curves-queue-*"
        },
        {
            "Sid": "ControleCurvasDynamoDB",
            "Effect": "Allow",
            "Action": [
                "dynamodb:GetItem",
                "dynamodb:UpdateItem"
            ],
            "Resource": "*"
        },
        {
            "Sid": "LerTemplatesEGravarXml",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "*"
        },
        {
            "Sid": "DecifrarFilaETabela",
            "Effect": "Allow",
            "Action": [
                "kms:Decrypt",
                "kms:GenerateDataKey"
            ],
            "Resource": "*"
        },
        {
            "Sid": "GravarNoEfsCurvasMurex",
            "Effect": "Allow",
            "Action": [
                "elasticfilesystem:ClientMount",
                "elasticfilesystem:ClientWrite",
                "elasticfilesystem:DescribeMountTargets"
            ],
            "Resource": "arn:aws:elasticfilesystem:sa-east-1:338890946726:file-system/fs-0a5b61ffdf7227902"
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

---

## 3. Conferir antes do commit

Na **raiz do repo**:
```
python -c "import json; json.load(open('infra/iamsr/policy/policy-lambda-iamsr.json', encoding='utf-8')); print('JSON ok')"
```
Esperado: `JSON ok`.

Na pasta `app`:
```
python -m pytest tests -q
```
Esperado: tudo `passed`.

## 4. Subir

1. GitHub Desktop → **Current branch** = `feature/efs-murex-dev` (**não** pode ser a `develop`).
2. Em **Changes**, devem aparecer só estes dois arquivos.
3. Commit `Permissão de EFS + variáveis S3/DynamoDB no tfvars DEV` → **Publish branch** → **Create Pull Request** (base `develop`) → merge → acompanhe o **2-[DEV] Build & Deploy**.
4. Depois do deploy, confira na Lambda as **Variáveis de ambiente** e, no IAM, se a policy tem o bloco `GravarNoEfsCurvasMurex`.
