# Deploy da `obterdadoscurva` em DEV — passo a passo

Repositório: `itau-mx3-app-lambdacurvas` (template de Lambda do StackSpot).
Objetivo: publicar a Lambda de captura de curvas na conta **Tesourariamurex-dev (338890946726)** pela esteira do GitHub.

> Infra de referência: `itau-mx3-app-lambda-obterdadospreco` (mesmo time, mesma conta). Os valores abaixo seguem o padrão dela.

---

## 0. Pré-requisitos

| Item | Situação | Quem |
|---|---|---|
| Código em `app/` (lambda + src + tests) | pronto | Pedro |
| Fila SQS de curvas em dev | criada pelo console (anotar o **nome**) | Pedro |
| Chaves `CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA` / `SECRET_ID_LAMBDA_OBTER_DADOS_CURVA` no `InfraSecretsMX3` | **pendente** (sem elas o deploy funciona, mas a Lambda falha no token) | Well |
| API key do Datadog (OllyUtils) | pendente — por enquanto `enable = false` | Pedro |

---

## 1. Conferir o código

Na raiz do repositório (terminal do VS Code):

```
pip install -r app\requirements-tests.txt
python -m pytest app\tests -q
```

Esperado: **46 passed** (ou mais), **nenhum erro**.

Arquivos do template que **não podem** existir:

```
del app\src\utils.py
del app\tests\test_app.py
del app\tests\test_utils.py
```

Estrutura esperada:

```
app/
  lambda_function.py
  requirements.txt
  requirements-tests.txt
  src/      (controle_service, credentials_*, curva_event_model, curvas_escopo, http_request_error,
             im8_curvas_service, logger_config, pilares_service, sqs_service, sts_service)
  tests/    (conftest + 7 test_*.py)
```

> Não subir arquivos de teste local: `teste_real.py`, `teste_sqs.py`, `respostas_reais/`, JSONs com resposta da API ou qualquer arquivo com secret.

---

## 2. Infra

### 2.1 `infra/inventories/dev/terraform.tfvars`

Substituir a parte de cima (do `availability_zones` até o `sigla`) e o bloco `datadog_configuration` por:

```hcl
availability_zones = ["sa-east-1a", "sa-east-1b", "sa-east-1c"]
function_name      = "obterdadoscurva"
runtime            = "python3.12"
handler            = "lambda_function.lambda_handler"
description        = "Captura de curvas IM8 para o Murex Uruguai"
account_name       = "Tesourariamurex-dev"
environment_variables = {
  "ENVIRONMENT"          = "DEV",
  "VALIDATE"             = "TRUE",
  "AWS_REGION_NAME"      = "sa-east-1",
  "SECRET_MANAGER_NAME"  = "InfraSecretsMX3",
  "AWS_LAMBDA_CLIENT_ID" = "CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA",
  "AWS_LAMBDA_SECRET_ID" = "SECRET_ID_LAMBDA_OBTER_DADOS_CURVA",
  "URLSts"               = "https://des-sts-int.mbi.cloud.ihf",
  "URL_IM8_CURVAS"       = "https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf",
  "CA_CERT_PATH"         = "/opt/certs/ca_bundle.crt",
  "FILA_CURVAS_URL"      = "https://sqs.sa-east-1.amazonaws.com/338890946726/<NOME-DA-FILA>",
  "TABLE_NAME"           = "",
  "CURVAS_PERMITIDAS"    = "*",
  "LOG_JSON"             = "true"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
squad_id         = "Plataforma Offshore"
sigla            = "mx3"

memory_size = 512
timeout     = 240
layers      = ["arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15"]

datadog_configuration = {
  enable = false        # true quando tiver a api_key do serviço (OllyUtils)
  tags = {
    "sigla"          = "mx3"
    "squad"          = "Plataforma Offshore"
    "condominio"     = "devops"
    "produto"        = "Tesourariamurex"
    "jornada"        = "integracao-curvas"
    "fluxo"          = "obterdadoscurva"
    "cloud_provider" = "aws"
    "account_id"     = "338890946726"
    "sigla_app"      = "MX3-L1001"
    "repo_url"       = "https://github.com/itau-corp/itau-mx3-app-lambdacurvas"
  }
  api_key       = "<api key do OllyUtils>"
  service       = "curvas-mx3-obterdadoscurva"
  trace_enabled = false
}
```

O resto do arquivo (regras de egress e CodeDeploy) fica como veio no template.

Por que alguns valores:

| Variável | Motivo |
|---|---|
| `TABLE_NAME = ""` | primeiro deploy sem DynamoDB: a mensagem vai completa para a fila |
| `CURVAS_PERMITIDAS = "*"` | temporário, para testar com a BRL_BRm0 (única curva com pontos em DEV). Depois remover |
| `timeout = 240`, `memory_size = 512` | mesmo padrão da `obterdadospreco` |
| layer `cloudsec-itau-ca-bundle` | certificado para chamar STS e API de curvas (`CA_CERT_PATH`) |

### 2.2 `infra/variables.tf` — acrescentar no final

```hcl
variable "timeout" {
  type    = number
  default = 240
}

variable "memory_size" {
  type    = number
  default = 512
}

variable "layers" {
  type    = list(string)
  default = []
}
```

> Se o `variables.tf` já tiver alguma delas, não duplique.

### 2.3 `infra/main.tf` — dentro do `module "lambda" { ... }`

Acrescentar junto com as outras linhas:

```hcl
  timeout     = var.timeout
  memory_size = var.memory_size
  layers      = var.layers
```

> Se a esteira der `Unsupported argument`, o módulo usa outro nome: conferir no `main.tf` da `obterdadospreco` como ela passa timeout, memória e layer.

### 2.4 `infra/iamsr/policy/policy-lambda-iamsr.json` — substituir tudo

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ControleCurvasDynamoDB",
            "Effect": "Allow",
            "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem", "dynamodb:Query"],
            "Resource": "*"
        },
        {
            "Sid": "LerCredenciaisDeCurvas",
            "Effect": "Allow",
            "Action": ["secretsmanager:GetSecretValue"],
            "Resource": "arn:aws:secretsmanager:sa-east-1:338890946726:secret:InfraSecretsMX3*"
        },
        {
            "Sid": "DecifrarSegredoEFila",
            "Effect": "Allow",
            "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
            "Resource": "*"
        },
        {
            "Sid": "PublicarNaFilaDeCurvas",
            "Effect": "Allow",
            "Action": ["sqs:SendMessage"],
            "Resource": "arn:aws:sqs:sa-east-1:338890946726:<NOME-DA-FILA>"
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

> O último bloco (logs/ec2) é do template e precisa continuar. Trocar `<NOME-DA-FILA>` aqui e no tfvars.

---

## 3. Descobrir qual branch faz o deploy

Abrir `.github/workflows/` → arquivo do **2 - [DEV] Build & Deploy** → primeiras linhas (`on:`):

| `on:` | Como o deploy acontece |
|---|---|
| `push: branches: [develop]` (ou `main`) | quando o PR é aprovado e entra nessa branch |
| `workflow_dispatch` | manual: aba **Actions** → workflow → **Run workflow** |
| `workflow_run` | sozinho, depois que o workflow 1 termina |

---

## 4. Subir o código

Na raiz do repositório:

```
git checkout -b feature/lambda-captura-curvas
git add .
git status
git commit -m "Lambda de captura de curvas IM8 (obterdadoscurva) + infra dev"
git push origin feature/lambda-captura-curvas
```

No `git status`, conferir que só entraram `app/` e `infra/` (nada de teste local nem secret).

Pelo GitHub Desktop: **Current branch → New branch** → `feature/lambda-captura-curvas` → **Commit** → **Publish branch**.

---

## 5. Esteira

1. **Actions → 1 - [FEAT] Build & PR**: roda testes e build (e pode abrir o PR sozinho).
2. Se o PR não abrir, abrir para a branch do `on:` do workflow 2.
3. Aprovação do PR (Fabrício / aprovador do time) → merge (ou **Run workflow**).
4. **Actions → 2 - [DEV] Build & Deploy**: `terraform apply` e publicação da Lambda.

Erros comuns:

| Erro | Causa / ação |
|---|---|
| Testes falhando | algum arquivo de `app/` desatualizado ou arquivo do template não apagado |
| `Unsupported argument "timeout"` (ou `memory_size`/`layers`) | nome diferente no módulo: ver `main.tf` da `obterdadospreco` |
| `No declared variable` | variável no tfvars sem declarar no `variables.tf` |
| Erro de Datadog / `api_key` | conferir `enable = false` |
| Erro no IAMSR / policy | JSON inválido (vírgula sobrando/faltando) |

---

## 6. Conferir no console da AWS

**Lambda → `obterdadoscurva`**:

| Onde | O que conferir |
|---|---|
| Configuração → Configuração geral | timeout **4 min**, memória **512 MB** |
| Configuração → Variáveis de ambiente | as 13 variáveis do tfvars |
| Camadas (Layers) | `cloudsec-itau-ca-bundle-lambda-layer:15` |
| Configuração → Permissões | role `role-obterdadoscurva-iamsr` com a policy |

ARN da função: `arn:aws:lambda:sa-east-1:338890946726:function:obterdadoscurva`

---

## 7. Teste pelo console

**Testar** → novo evento:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "teste-BRL_BRm0",
        "nome_curva": "BRL_BRm0",
        "data_liberacao": "20261202",
        "data_inclusao": "2026-12-02T18:00:00Z"
      }
    }
  }
]
```

| Resultado | Significado |
|---|---|
| `"status": "CAPTURADA"`, `"enviada_fila": true` | fluxo ok; ver a mensagem em **SQS → fila → Pesquisar mensagens** |
| erro de credencial / token | chaves de curvas ainda não cadastradas no `InfraSecretsMX3` (Well) |
| `AccessDenied` no `SendMessage` | policy da fila (passo 2.4) |
| timeout | rede da Lambda sem acesso ao STS/API/SQS (ver com Well/Léo) |
| `IGNORADA` | faltou `CURVAS_PERMITIDAS = "*"` |
| `ERRO` "não possui pontos" | data sem pontos: testar outra data recente |

Logs: aba **Monitorar → Ver logs no CloudWatch**.

---

## 8. Depois do deploy

- [ ] Connector do tópico de curvas apontando para `arn:aws:lambda:sa-east-1:338890946726:function:obterdadoscurva`
- [ ] API key do Datadog → `enable = true`
- [ ] Tabela DynamoDB pela infra → `TABLE_NAME`
- [ ] Voltar `CURVAS_PERMITIDAS` para o escopo do guia (remover a variável)
- [ ] Deploy da `gravardadosmurexuruguai` (consome a fila e gera o XML)
- [ ] Repetir em HOM
