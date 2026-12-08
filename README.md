
Boa tarde Well, tudo bem?

Atualização da Lambda de captura de curvas (obterdadoscurva):

Subi o código para o GitHub e a esteira abriu automaticamente o PR . Todas as checagens passaram (7/7: build, testes e terraform plan). Ainda não fiz o merge, então nada foi criado na AWS.

Antes de fazer o merge e o deploy em DEV, queria confirmar alguns pontos:
1. squad_id: uso "Plataforma Offshore", igual à obterdadospreco?
2. Datadog: api key, accabei colocando nada
3.
4. Credenciais: no Terraform, as variáveis AWS_LAMBDA_CLIENT_ID e AWS_LAMBDA_SECRET_ID são o nome das chaves dentro do InfraSecretsMX3 onde a Lambda busca o client ID e o secret (na de preços: CLIENT_ID_LAMBDA_OBTER_DADOS_PRECO). Como não sabia se já havia um nome definido para curvas, coloquei no tfvars seguindo o mesmo padrão:

Sobre o Kafka: a princípio já consegui o acesso ao tópico. Para criar o connector, o formulário pede o ARN da Lambda. Até daria para preencher agora, mas prefiro primeiro subir a Lambda em DEV, pegar o ARN certinho e só depois preencher, para não dar erro. Conversei com o Andrey e esse formulário é processado por um bot, automático, sem precisar de aprovação de ninguém.



# Preencher todos os campos com (Obrigatorio)

project:
  language: python

build:
  python-version: '3.12'      # Default: '3.11'. Versao que o projeto sera buildado
  working-directory: 'app'    # Default: '.'. Pasta onde se encontra o projeto e os comandos serão executados a partir dela
  architecture: 'x64'         # Default: 'x64'. Arquitetura a qual será feito o build. Opções: x64, x86 e arm64.
  requirement-path: 'requirements.txt'

test:
  working-directory: 'app'
  requirement-path: 'requirements-tests.txt'

publish:
  exclude-folder-or-file: 'off' # Informe o nome do(s) arquivo(s) ou diretório(s) caso desejar excluí-lo(s) do empacotamento
  deploy-only: '.'
  copy-all-dependency: true
  install-dependency-path: '.'

infra:
  terraform:
    version: "1.5.7"            # Versão do Terraform a ser utilizada
    working-directory: 'infra/' # Obrigatorio informar o Path de infraestrutura
    aws-statefile-acl: "private"
    aws-s3-data-retention: 0
    aws-s3-data-classification: "Interna"
    aws-tech-team-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    aws-owner-contact-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    destroy: "false"

deploy:
  aws:
    dev:
      account: "338890946726"   # Tesourariamurex-dev
      region:  "sa-east-1"      # Região utilizada para deploy
    hom:
      account: "494148151653"   # CONFERIR com o .iupipes.yml da obterdadospreco
      region:  "sa-east-1"      # Região utilizada para deploy
    prod:
      account: "140871378767"   # CONFERIR com o .iupipes.yml da obterdadospreco
      region:  "sa-east-1"      # Região utilizada para deploy

quality:
  sonar:
    language: python            # A linguagem que será feita a análise de código
    working-directory: 'app'    # O path que se encontra o projeto
    projectPropertiesPath: ''   # O path que se encontra o arquivo sonar-project.properties
    parameters: ''              # Parametros adicionais para o build Ex. -Dsonar.projectKey=myproject

security:
  fortify:
    environment-analyse: 'public_cloud' # Default: 'private_cloud'. Associado a instancia do fortify (Obrigatorio)
    sigla-app: 'MX3-L1001'              # Sigla app cadastrada no BOH (Obrigatorio)
    sigla: 'MX3'                        # Sigla cadastrada no BOH (Obrigatorio)
    nome-aws: 'AWS_APP'                 # TROCAR: copiar o nome-aws do .iupipes.yml da obterdadospreco (Obrigatorio)
    produto-aws: 'Tesourariamurex'      # Nome da conta AWS (Obrigatorio). CONFERIR com a obterdadospreco

taac:
  dev:
    failOnError: false ##Em caso de teste com falha, o step do taac apresenta erro(fica vermelho)
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL" ##Tipo de maquina codebuild provisionado para executar o teste

p4all:
  dev:
    failOnError: false ##Em caso de teste com falha, o step do Performance4All apresenta erro (fica vermelho)
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL" ##Tipo de máquina codebuild provisionado para executar o teste
  hom:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
































# obterdadoscurva — pacote completo para o repositório (template de Lambda)

Tudo para subir a Lambda de captura de curvas (IM8 → Murex Uruguai) num repositório novo criado pelo template de Lambda do StackSpot: **código, testes, infra de DEV e passo a passo do deploy**.

## Índice

1. Estrutura e onde colocar cada arquivo
2. Ajustes no template
3. Infra de DEV (Terraform)
4. Testar localmente
5. Subir para o GitHub (GitHub Desktop)
6. Depois do deploy
7. Código (todos os arquivos)

---

## 1. Estrutura e onde colocar cada arquivo

```
app/
  lambda_function.py
  requirements.txt
  requirements-tests.txt
  __init__.py            (vazio, já vem no template)
  src/
    __init__.py          (vazio, já vem no template)
    controle_service.py  credentials_model.py  credentials_service.py  curva_event_model.py
    curvas_escopo.py  http_request_error.py  im8_curvas_service.py  logger_config.py
    pilares_service.py  sqs_service.py  sts_service.py
  tests/
    __init__.py          (vazio, já vem no template)
    conftest.py  test_app.py  test_controle_service.py  test_curva_event_model.py
    test_curvas_escopo.py  test_lambda_function.py  test_pilares_service.py
    test_servicos_http.py  test_sqs_service.py
infra/
  inventories/dev/terraform.tfvars   (editar)
  variables.tf                       (acrescentar)
  main.tf                            (acrescentar)
  iamsr/policy/policy-lambda-iamsr.json (substituir)
```

**`app/`**: `lambda_function.py`, `requirements.txt`, `requirements-tests.txt`

**`app/src/`**: `controle_service.py`, `credentials_model.py`, `credentials_service.py`, `curva_event_model.py`, `curvas_escopo.py`, `http_request_error.py`, `im8_curvas_service.py`, `logger_config.py`, `pilares_service.py`, `sqs_service.py`, `sts_service.py`

**`app/tests/`**: `conftest.py`, `test_app.py`, `test_controle_service.py`, `test_curva_event_model.py`, `test_curvas_escopo.py`, `test_lambda_function.py`, `test_pilares_service.py`, `test_servicos_http.py`, `test_sqs_service.py`

## 2. Ajustes no template

- **Apagar:** `app/src/utils.py` e `app/tests/test_utils.py` (código de exemplo).
- **Substituir** `app/tests/test_app.py` pela versão da seção 7 (mesmos nomes de teste do template, agora testando a nossa Lambda).
- **Não mexer:** `.github/`, `tests/performance/`, os `__init__.py`.
- **`.gitignore`:** garantir que tenha `.pytest_cache/` e `__pycache__/`.
- **Não subir:** `teste_local.py`, `teste_real.py`, `teste_sqs.py`, `diagnostico_pontos.py`, `evento_teste_*.json`, `respostas_reais/`, nada com secret.

## 3. Infra de DEV (Terraform)

Valores no padrão da `obterdadospreco` (mesma conta e time). Trocar `<NOME-DA-FILA>` no tfvars e na policy.

### 3.1 `infra/inventories/dev/terraform.tfvars`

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

### 3.2 `infra/variables.tf` — acrescentar no final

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

### 3.3 `infra/main.tf` — dentro do `module "lambda" { ... }`

Acrescentar junto com as outras linhas:

```hcl
  timeout     = var.timeout
  memory_size = var.memory_size
  layers      = var.layers
```

> Se a esteira der `Unsupported argument`, o módulo usa outro nome: conferir no `main.tf` da `obterdadospreco` como ela passa timeout, memória e layer.

### 3.4 `infra/iamsr/policy/policy-lambda-iamsr.json` — substituir tudo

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

> O último bloco (logs/ec2) é do template e precisa continuar. Trocar `<NOME-DA-FILA>` aqui e no tfvars (3.1).

---

## 4. Testar localmente

Na raiz do repositório:

```
pip install -r app\requirements-tests.txt
python -m pytest app\tests -q
```

Esperado: **48 passed**, nenhum `failed`/`error`. Conferir que não há marca de conflito:

```
findstr /s /n /c:"<<<<<<<" app\*.py infra\*.tf infra\*.tfvars infra\*.json
```
(não deve mostrar nada)

## 5. Subir para o GitHub (GitHub Desktop)

Esteira do template: **`1-pull-request-to-develop`** roda no PR para a `develop` (build + testes); **`2-develop`** faz o deploy em DEV quando o PR entra na `develop`.

1. **Current branch → New branch** → nome `feature/lambda-captura-curvas`, **based on `develop`** → **Create branch** (se perguntar: *Bring my changes*).
   - Não clicar numa branch existente da lista (ex.: `dependabot/...`).
2. Aba **Changes**: deixar marcados só `app/`, `infra/` e `.gitignore`. `.pytest_cache`/`__pycache__` → botão direito → **Ignore folder**.
3. **Summary:** `feat: lambda de captura de curvas IM8 (obterdadoscurva) + infra dev` → **Commit to feature/lambda-captura-curvas**.
4. **Publish branch**.
5. **Create Pull Request** → base **`develop`** ← compare `feature/lambda-captura-curvas` → **Create pull request**.
6. **Actions**: `1-pull-request-to-develop` verde → aprovação (Fabrício/aprovador) → **merge** → `2-develop` faz o deploy.

> Se aparecer *Confirm committing conflicted files*: **Cancel**. Resolver (aceitar a versão desta documentação), rodar os testes e só então commitar.

> **Pendência conhecida:** a role OIDC da esteira em DEV não foi criada (`RolesPerAccount: 1000` na conta 338890946726). Até o time da conta resolver e o setup ser re-executado (**Re-run failed jobs**), o `2-develop` não consegue fazer deploy em DEV. O workflow 1 funciona normalmente.

## 6. Depois do deploy

### 6.1 Conferir no console da AWS

**Lambda → `obterdadoscurva`**:

| Onde | O que conferir |
|---|---|
| Configuração → Configuração geral | timeout **4 min**, memória **512 MB** |
| Configuração → Variáveis de ambiente | as 13 variáveis do tfvars |
| Camadas (Layers) | `cloudsec-itau-ca-bundle-lambda-layer:15` |
| Configuração → Permissões | role `role-obterdadoscurva-iamsr` com a policy |

ARN da função: `arn:aws:lambda:sa-east-1:338890946726:function:obterdadoscurva`

---

### 6.2 Teste pelo console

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
| `AccessDenied` no `SendMessage` | policy da fila (seção 3.4) |
| timeout | rede da Lambda sem acesso ao STS/API/SQS (ver com Well/Léo) |
| `IGNORADA` | faltou `CURVAS_PERMITIDAS = "*"` |
| `ERRO` "não possui pontos" | data sem pontos: testar outra data recente |

Logs: aba **Monitorar → Ver logs no CloudWatch**.

---

### 6.3 Ligação com o tópico (connector)

- O connector (`lambda-sink-avro-nordstrom`) fica no repositório do tópico de **curva** e chama a Lambda pelo ARN: `arn:aws:lambda:sa-east-1:338890946726:function:obterdadoscurva` (HOM: `494148151653`, PROD: `140871378767`). Conferir com/sem alias pelo connector da `obterdadospreco`.
- A role `kafka-dev-connectlambda-x-account-role` precisa de `lambda:InvokeFunction` na `obterdadoscurva`.
- Primeiro evento real: ver no CloudWatch. Se vier `INVALIDO`, ajustar os nomes dos campos em `curva_event_model.py`.

### 6.4 Pendências

- [ ] Chaves `CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA` / `SECRET_ID_LAMBDA_OBTER_DADOS_CURVA` no `InfraSecretsMX3` (Well)
- [ ] API key do Datadog → `enable = true`
- [ ] Tabela DynamoDB → `TABLE_NAME`
- [ ] Remover `CURVAS_PERMITIDAS = "*"` (voltar ao escopo do guia)
- [ ] Deploy da `gravardadosmurexuruguai`

---

## 7. Código (todos os arquivos)

### `app/lambda_function.py`

```python
"""
obterdadoscurva — Lambda de captura de curvas do IM8 (mesmo padrão da obterdadospreco).

Fluxo (Guia de Implementação v1.0, seção 3, passos 3 a 8):
  evento do Connector -> valida e filtra as curvas do escopo (curvas_escopo.py: tabela do guia, seção 14)
  (correlation ID: preserva o do evento, se vier; senão gera um por execução — guia, passo 3)
  -> idempotência no DynamoDB (mesma curva/data/versão já enfileirada = evento repetido, ignora)   [RECEIVED]
  -> credenciais (InfraSecretsMX3) -> token (STS)                                                  [CAPTURING]
  -> cadastrocurvas (tipo e convenção de prazo) -> pontos (pricing ou transfer) -> só os vértices
  -> guarda JSON bruto, hash e pilares no DynamoDB                                                 [CAPTURED]
  -> publica na SQS uma mensagem LEVE com as chaves do registro (PK/SK)                            [QUEUED]

Sem TABLE_NAME (DynamoDB desligado), a mensagem da SQS leva a curva e os pilares completos.
"""
import base64
import json
import uuid

from src import controle_service as controle
from src.credentials_service import obtain_client_credentials
from src.curva_event_model import CurvaEventModel, EventoInvalido
from src.curvas_escopo import esta_no_escopo
from src.http_request_error import HttpRequestError
from src.im8_curvas_service import Im8CurvasService
from src.logger_config import logger
from src.pilares_service import filtrar_pilares
from src.sqs_service import publicar_mensagem
from src.sts_service import StsService


def lambda_handler(event, context):
    request_id = getattr(context, "aws_request_id", "local")
    correlation_id = str(uuid.uuid1())
    logger.configure(extra={"correlation_id": correlation_id, "aws_request_id": request_id})
    registros = valores_do_evento(event)
    logger.info("Início da lambda ObterDadosCurvas.", total_eventos=len(registros),
                dynamodb="ligado" if controle.habilitado() else "desligado")

    # 1) Valida, filtra o escopo e checa idempotência antes de qualquer chamada externa.
    resultados, curvas = [], []
    for elemento in registros:
        try:
            curva = CurvaEventModel.from_event(elemento)
        except (EventoInvalido, KeyError, TypeError, ValueError) as e:
            logger.error("Evento de curva inválido, descartado.", erro=str(e))
            resultados.append({"status": "INVALIDO", "erro": str(e)})
            continue
        if not esta_no_escopo(curva.codigo_curva):
            logger.info("Curva fora do escopo, ignorada.", codigo_curva=curva.codigo_curva, nome_curva=curva.nome_curva)
            resultados.append({"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva, "status": "IGNORADA"})
            continue

        cid = curva.correlation_id or correlation_id
        pk, sk = controle.chave(curva.codigo_curva, curva.data_execucao, curva.data_inclusao)
        existente = controle.obter(pk, sk)
        if existente and existente.get("status") in controle.JA_ENFILEIRADA:
            logger.info("Evento repetido: curva já processada, ignorada.", pk=pk, sk=sk, status=existente.get("status"))
            resultados.append({"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva,
                               "status": "DUPLICADA", "pk": pk, "sk": sk})
            continue
        controle.atualizar(pk, sk, controle.RECEIVED, cid, contar_tentativa=True, campos={
            "curveCode": curva.codigo_curva, "curveName": curva.nome_curva, "executionDate": curva.data_execucao,
            "releaseDate": curva.data_liberacao, "sourceEvent": curva.to_dict()})
        curvas.append((curva, pk, sk, cid))

    if not curvas:
        logger.info("Nenhuma curva para capturar no lote.", total=len(resultados))
        return {"correlation_id": correlation_id, "resultados": resultados}

    # 2) Credenciais e token só quando há curva para capturar.
    try:
        credentials_model = obtain_client_credentials()
        sts_token = StsService().obtain_sts_token(credentials_model)
    except Exception as e:
        for curva, pk, sk, cid in curvas:
            controle.atualizar(pk, sk, controle.ERROR, cid, erro=f"credencial/token: {e!r}"[:500])
        raise
    im8_service = Im8CurvasService(correlation_id, credentials_model.client_id)

    for curva, pk, sk, cid in curvas:
        im8_service.x_itau_correlation_id = cid           # o mesmo ID vai no header da API, no DynamoDB e na SQS
        controle.atualizar(pk, sk, controle.CAPTURING, cid)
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
            controle.atualizar(pk, sk, controle.ERROR, cid, erro=str(e))
            resultados.append({"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva,
                               "tipo_curva": curva.tipo_curva, "convencao_prazo": curva.convencao_prazo,
                               "status": "ERRO", "erro": str(e), "pk": pk, "sk": sk})
            continue

        payload_hash = controle.hash_payload(resposta)
        controle.atualizar(pk, sk, controle.CAPTURED, cid, campos={
            "curveType": curva.tipo_curva, "conventionPrazo": curva.convencao_prazo, "sourceEvent": curva.to_dict(),
            "rawPayload": controle.payload_para_item(resposta), "payloadHash": payload_hash, "pillars": pilares,
            "totalPoints": len(pontos), "totalPillars": len(pilares)})
        logger.info("Curva capturada.", codigo_curva=curva.codigo_curva, total_pontos=len(pontos),
                    total_pilares=len(pilares), payload_hash=payload_hash[:16])

        # Republicação idêntica (mesmo payload de uma versão já entregue): não gera carga duplicada.
        igual = controle.versao_entregue_com_hash(pk, payload_hash, sk)
        if igual:
            logger.info("Republicação idêntica de versão já entregue: não enviada.", pk=pk, sk=sk, igual_a=igual)
            controle.atualizar(pk, sk, controle.DUPLICATE, cid, campos={"duplicateOf": igual})
            resultados.append({"codigo_curva": curva.codigo_curva, "status": "DUPLICADA", "pk": pk, "sk": sk})
            continue

        # Mensagem para a Lambda de gravação: leve (chaves) com DynamoDB; completa sem ele.
        if controle.habilitado():
            mensagem = {"correlation_id": cid, "pk": pk, "sk": sk,
                        "curva": {"codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva}}
        else:
            mensagem = {"correlation_id": cid, "curva": curva.to_dict(), "pilares": pilares}
        try:
            enviada = publicar_mensagem(mensagem)
        except Exception as e:
            logger.error("Falha ao publicar na SQS de curvas.", codigo_curva=curva.codigo_curva, erro=repr(e)[:300])
            controle.atualizar(pk, sk, controle.ERROR, cid, erro=f"SQS: {e!r}"[:500])
            resultados.append({"codigo_curva": curva.codigo_curva, "status": "ERRO", "erro": f"SQS: {e!r}"[:300],
                               "pk": pk, "sk": sk})
            continue
        if enviada:
            controle.atualizar(pk, sk, controle.QUEUED, cid)

        resultados.append({
            "codigo_curva": curva.codigo_curva, "nome_curva": curva.nome_curva, "tipo_curva": curva.tipo_curva,
            "convencao_prazo": curva.convencao_prazo, "status": "CAPTURADA", "url_chamada": url,
            "total_pontos": len(pontos), "total_pilares": len(pilares), "enviada_fila": enviada,
            "pk": pk, "sk": sk, "mensagem_sqs": mensagem,
        })

    logger.info("Término.", total=len(resultados))
    return {"correlation_id": correlation_id, "resultados": resultados}


def valores_do_evento(event):
    """Devolve a lista de 'value' (dados da curva) aceitando os dois jeitos de ligar o Kafka na Lambda:
    - Connector (Lambda Sink, padrão antigo): lista de {"payload": {"value": {...}}};
    - Gatilho Kafka da própria Lambda (consumer/usuário sistêmico): {"eventSource": "SelfManagedKafka" ou
      "aws:kafka", "records": {"<topico>-<particao>": [{"value": "<base64 do JSON>", ...}]}}.
    Também aceita o value já como dict ou como texto JSON (teste pelo console)."""
    if isinstance(event, dict) and isinstance(event.get("records"), dict):
        valores = []
        for mensagens in event["records"].values():
            for msg in mensagens:
                valores.append(_decodificar_kafka(msg.get("value")))
        return valores
    elementos = event if isinstance(event, list) else [event]
    valores = []
    for elemento in elementos:
        valor = elemento.get("payload", {}).get("value") if isinstance(elemento, dict) and "payload" in elemento else elemento
        valores.append(_decodificar_kafka(valor) if isinstance(valor, str) else valor)
    return valores


def _decodificar_kafka(valor):
    """value do gatilho Kafka vem em base64; se não for base64 válido, tenta como JSON puro."""
    if not isinstance(valor, str):
        return valor
    try:
        return json.loads(base64.b64decode(valor, validate=True).decode("utf-8"))
    except (ValueError, UnicodeDecodeError):
        pass
    try:
        return json.loads(valor)
    except ValueError:
        logger.error("Mensagem do Kafka não é JSON, descartada.", inicio=valor[:80])
        return None                       # vira INVALIDO no laço, sem derrubar o lote (não trava a partição)
```

### `app/requirements.txt`

```text
# Lambda de captura de curvas (obterdadoscurva) — mesmo padrão da obterdadospreco
requests>=2.31
loguru>=0.7
# boto3 já vem no runtime Python da AWS Lambda (não precisa empacotar).
# Para testar fora da AWS com chamadas reais ao Secrets Manager / SQS, instale também:
# boto3>=1.28
```

### `app/requirements-tests.txt`

```text
pytest>=7
pytest-cov>=4
requests>=2.31
loguru>=0.7
boto3>=1.28
```

### `app/src/controle_service.py`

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

from src.logger_config import logger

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

### `app/src/credentials_model.py`

```python
from dataclasses import dataclass


@dataclass
class CredentialsModel:
    client_id: str
    client_secret: str
```

### `app/src/credentials_service.py`

```python
import json
import os

import boto3
from botocore.exceptions import ClientError

from src.credentials_model import CredentialsModel
from src.logger_config import logger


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

### `app/src/curva_event_model.py`

```python
import re
from dataclasses import dataclass, asdict
from datetime import datetime
from typing import Optional

TIPOS_VALIDOS = ("BASE", "COMPOSTA", "TRANSFER")

# Guia, seção 3, passo 1: o evento traz código, nome, tipo, data de execução, data de liberação e URL.
# Os nomes exatos dos campos de data de execução, URL e correlation ID ainda não foram confirmados
# (falta um exemplo real do tópico), então aceitamos as variações mais prováveis.
CAMPOS_DATA_EXECUCAO = ("data_execucao", "data_execucao_curva", "dataExecucao", "dat_execucao")
CAMPOS_URL = ("url", "url_curva", "link")
CAMPOS_CORRELATION = ("correlation_id", "correlationId", "x-itau-correlationID", "x_itau_correlation_id")


class EventoInvalido(Exception):
    pass


@dataclass
class CurvaEventModel:
    """Evento de curva (payload.value do Connector). nome_tipo_curva é opcional:
    se faltar, o tipo é resolvido pelo cadastrocurvas (guia, 6.4).
    data_execucao é a data usada na API de pontos, na chave do DynamoDB e no nome do XML (guia, seção 8);
    se o evento não trouxer, usa a data_liberacao."""
    codigo_curva: str
    nome_curva: str
    tipo_curva: Optional[str]
    data_liberacao: str      # yyyymmdd
    data_inclusao: str
    data_execucao: str = ""  # yyyymmdd
    url: Optional[str] = None
    correlation_id: Optional[str] = None    # do evento, se vier (guia, passo 3: gerar ou preservar)
    convencao_prazo: Optional[str] = None   # do cadastrocurvas (curvaBase.prazo.nome), ex.: "DC - 360", "DU - 252"

    @classmethod
    def from_event(cls, value):
        if not isinstance(value, dict):
            raise EventoInvalido("payload.value não é um objeto JSON")
        for campo in ("codigo_curva", "nome_curva", "data_inclusao"):
            if not str(value.get(campo) or "").strip():
                raise EventoInvalido(f"campo obrigatório ausente: {campo}")
        execucao = _primeiro(value, CAMPOS_DATA_EXECUCAO)
        liberacao = str(value.get("data_liberacao") or "").strip()
        if not (liberacao or execucao):
            raise EventoInvalido("campo obrigatório ausente: data_liberacao (ou data_execucao)")
        tipo = str(value.get("nome_tipo_curva") or "").strip().upper() or None
        if tipo and tipo not in TIPOS_VALIDOS:
            raise EventoInvalido(f"nome_tipo_curva desconhecido: {tipo}")
        data_liberacao = _para_yyyymmdd(liberacao or execucao, "data_liberacao")
        return cls(codigo_curva=str(value["codigo_curva"]).strip(),
                   nome_curva=str(value["nome_curva"]).strip(),
                   tipo_curva=tipo,
                   data_liberacao=data_liberacao,
                   data_inclusao=str(value["data_inclusao"]).strip(),
                   data_execucao=_para_yyyymmdd(execucao, "data_execucao") if execucao else data_liberacao,
                   url=_primeiro(value, CAMPOS_URL) or None,
                   correlation_id=_primeiro(value, CAMPOS_CORRELATION) or None)

    def to_dict(self):
        return asdict(self)


def _primeiro(value, campos):
    for campo in campos:
        texto = str(value.get(campo) or "").strip()
        if texto:
            return texto
    return ""


def _para_yyyymmdd(texto, campo):
    if re.fullmatch(r"\d{8}", texto):
        return texto
    if re.match(r"\d{4}-\d{2}-\d{2}", texto):
        return datetime.strptime(texto[:10], "%Y-%m-%d").strftime("%Y%m%d")
    raise EventoInvalido(f"{campo} inválida: {texto}")
```

### `app/src/curvas_escopo.py`

```python
import os

# Escopo: todas as curvas da tabela do Guia de Implementação v1.0 (seção 14), código IM8 -> nome da curva.
# Conferido em 03/12/2026 contra as fotos das páginas 9 e 10 do guia: 38 curvas batem (nome, código e prazo).
# Falta 1 (o guia lista 39): a linha entre JPY_KLm0_RM01 e USD_KLg0_RM01 ficou cortada na foto. Ver a linha comentada.
# A convenção de prazo (comentário) é só referência: a Lambda usa a que vem do cadastrocurvas.
#
# CURVAS_PERMITIDAS (opcional) substitui esta lista:  6464;6453;6475  (separe por ; , ou |)
#                                                      *              (aceita qualquer curva que chegar)
CURVAS_PADRAO = {
    "7441": "PYG_Klg0",                  # DC-360
    "2327": "NOK_KLm0_RM01",             # DC-360
    "2361": "BRL_KLm0_RM01",             # DU-252
    "2309": "CAD_KLm0_RM01",             # DC-360
    "2310": "CHF_KLm0_RM01",             # DC-360
    "6464": "CUD_KLm0_RM01",             # DC-360
    "4540": "USDBZG_Spm0_RM01",          # DC-360
    "6453": "CUI_KLm0_RM01",             # DC-360
    "2315": "DKK_KLm0_RM01",             # DC-360
    "2348": "EUR_KLm0_RM01",             # DC-360
    "2210": "GBP_SOm0",                  # DC-360
    "6475": "ITLUP_KLm0_RM01",           # DC-360
    "2321": "JPY_KLm0_RM01",             # DC-360
    # "????": "???_KLm0_RM01",            # LINHA 39 DO GUIA (entre JPY e USD_KLg0): cortada na foto, preencher código e nome
    "2368": "USD_KLg0_RM01",             # DU-252
    "2305": "USD_KLm0_RM01",             # DC-360
    "7734": "USDBBAS_Spm0_RM01",         # DC-360
    "2307": "ARS_KLm0_RM01",             # DC-360
    "2308": "AUD_KLm0_RM01",             # DC-360
    "2328": "NZD_KLm0_RM01",             # DC-360
    "2360": "USD_BRml_RM01",             # DU-252
    "2005": "W_CBT_USm0",                # DC-360
    "1997": "S_CBOT_USm0",               # DC-360
    "1998": "C_CBOT_USm0",               # DC-360
    "8405": "U_KLm0",                    # DC-360
    "8406": "OMR_KLm0",                  # DC-360
    "8426": "USDURU_Spm0_RM01",          # DC-360
    "1300": "CNY_KLm0",                  # DC-360
    "1394": "COP_KLm0",                  # DC-360
    "1244": "CLP_KLm0",                  # DC-360
    "1310": "MXN_KLm0",                  # DC-360
    "1312": "PEN_KLm0",                  # DC-360
    "2497": "LA_LME_Usm0_RM01",          # DC-360
    "2003": "SB_NYB_USm0",               # DC-360
    "2000": "LP_LME_USm0",               # DC-360
    "2192": "XB_KLm0",                   # DC-360
    "2002": "CL_NYM_USm0",               # DC-360
    "3681": "PYG_PYm0",                  # DC-360
    "8304": "V_CUI_KLm0_RM01",           # DC-360
}


def curvas_permitidas():
    valor = (os.getenv("CURVAS_PERMITIDAS") or "").strip()
    if valor == "*":
        return None                                    # sem filtro
    if valor:
        return {c.strip() for c in valor.replace(";", ",").replace("|", ",").split(",") if c.strip()}
    return set(CURVAS_PADRAO)


def esta_no_escopo(codigo_curva):
    permitidas = curvas_permitidas()
    return permitidas is None or str(codigo_curva).strip() in permitidas
```

### `app/src/http_request_error.py`

```python
class HttpRequestError(Exception):
    def __init__(self, message, status_code, url_called, detalhe=None):
        super().__init__(message)
        self.message = message
        self.status_code = status_code
        self.url_called = url_called
        self.detalhe = detalhe or {}      # diagnóstico: corpo da resposta, x-amzn-ErrorType, x-amzn-RequestId
```

### `app/src/im8_curvas_service.py`

```python
import os
from urllib.parse import quote

import requests
from requests.adapters import HTTPAdapter, Retry

from src.curva_event_model import TIPOS_VALIDOS
from src.http_request_error import HttpRequestError
from src.logger_config import logger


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
        d = curva.data_execucao or curva.data_liberacao            # yyyymmdd (guia: data de execução)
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

### `app/src/logger_config.py`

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

### `app/src/pilares_service.py`

```python
from datetime import datetime

from src.logger_config import logger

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
    """Mantém só os vértices (indicadorVertice = 1) e calcula o Fator = 100000 / PU.
    Guia, seção 6.3: PU zerado (ou inválido) é ERRO FUNCIONAL da curva inteira, nunca descarte nem divisão
    automática; assim a curva não vai para o Murex com pilar faltando. Vértice com prazo 0 (o próprio dia) não
    é vencimento e fica de fora. Devolve (pontos_normalizados, pilares)."""
    pontos = extrair_pontos(resposta)
    pilares = []
    for p in pontos:
        if not p["vertice"]:
            continue                                               # ponto interpolado
        try:
            dias = int(p["dias_corridos"])
        except (TypeError, ValueError):
            raise RespostaPontosInvalida(f"vértice com prazo inválido: venc {p['data_vencimento']}, dias {p['dias_corridos']!r}")
        if dias <= 0:
            continue                                               # D0: não é vencimento
        try:
            pu = float(p["pu"])
        except (TypeError, ValueError):
            pu = None
        if pu is None or pu <= 0:
            raise RespostaPontosInvalida(f"vértice com PU zerado ou inválido (erro funcional, guia 6.3): "
                                         f"venc {p['data_vencimento']}, {dias} dc, PU {p['pu']!r}")
        pilares.append({"data_vencimento": p["data_vencimento"], "dias_corridos": dias,
                        "dias_uteis": p["dias_uteis"], "pu": pu, "fator": FATOR_BASE / pu})
    logger.info("Pilares filtrados.", total_pontos=len(pontos), total_pilares=len(pilares))
    return pontos, pilares
```

### `app/src/sqs_service.py`

```python
import json
import os

import boto3

from src.logger_config import logger

TIPO_MENSAGEM = "CURVA"          # identifica a mensagem se a fila for compartilhada com outros fluxos (ex.: preços)
_cliente_cache = {}


def _cliente():
    regiao = os.getenv("AWS_REGION_NAME", "sa-east-1")
    if regiao not in _cliente_cache:
        _cliente_cache[regiao] = boto3.client("sqs", region_name=regiao)
    return _cliente_cache[regiao]


def publicar_mensagem(mensagem):
    """Envia a mensagem para a SQS de curvas, que aciona a Lambda de gravar dados (gatilho SQS).
    Com DynamoDB: mensagem leve (correlation_id + PK/SK). Sem DynamoDB: curva + pilares completos.
    Fila FIFO (URL terminando em .fifo): agrupa por curva e deduplica pela chave do registro.
    Se FILA_CURVAS_URL não estiver configurada (teste local / fila ainda não criada), só registra no log.
    Erro no envio é propagado para quem chamou (a captura marca a curva como ERROR)."""
    url_fila = os.getenv("FILA_CURVAS_URL")
    codigo = mensagem["curva"]["codigo_curva"]
    if not url_fila:
        logger.info("Fila de curvas não configurada: mensagem não enviada.", codigo_curva=codigo)
        return False

    mensagem = {"tipo": TIPO_MENSAGEM, **mensagem}
    parametros = {
        "QueueUrl": url_fila,
        "MessageBody": json.dumps(mensagem, ensure_ascii=False, default=str),
        "MessageAttributes": {
            "tipo": {"DataType": "String", "StringValue": TIPO_MENSAGEM},
            "correlationId": {"DataType": "String", "StringValue": mensagem["correlation_id"]},
            "codigoCurva": {"DataType": "String", "StringValue": str(codigo)},
        },
    }
    if url_fila.endswith(".fifo"):
        parametros["MessageGroupId"] = f"curva-{codigo}"
        chave = f"{mensagem.get('pk') or codigo}|{mensagem.get('sk') or mensagem['correlation_id']}"
        parametros["MessageDeduplicationId"] = chave.replace("#", "-")[:128]

    resposta = _cliente().send_message(**parametros)
    logger.info("Mensagem enviada para a fila de curvas.", codigo_curva=codigo, message_id=resposta.get("MessageId"),
                pk=mensagem.get("pk"), sk=mensagem.get("sk"), total_pilares=len(mensagem.get("pilares") or []))
    return True
```

### `app/src/sts_service.py`

```python
import os

import requests
from requests.adapters import HTTPAdapter, Retry

from src.http_request_error import HttpRequestError
from src.logger_config import logger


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

### `app/tests/conftest.py`

```python
"""Configuração comum dos testes: deixa a pasta app/ no caminho (para 'import lambda_function' e 'from src...')
e define variáveis de ambiente de teste. Nenhum teste faz chamada de rede."""
import os
import sys

APP = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
if APP not in sys.path:
    sys.path.insert(0, APP)

os.environ.setdefault("LOG_JSON", "false")
os.environ.setdefault("AWS_REGION_NAME", "sa-east-1")
os.environ.setdefault("AWS_DEFAULT_REGION", "sa-east-1")
os.environ.setdefault("URLSts", "https://sts.teste.local")
os.environ.setdefault("URL_IM8_CURVAS", "https://curvas.teste.local")

import pytest  # noqa: E402


@pytest.fixture
def controle_local(tmp_path, monkeypatch):
    """DynamoDB simulado em arquivo JSON (TABLE_NAME=local)."""
    arquivo = tmp_path / "controle_local.json"
    monkeypatch.setenv("TABLE_NAME", "local")
    monkeypatch.setenv("CONTROLE_LOCAL_ARQUIVO", str(arquivo))
    return arquivo


@pytest.fixture
def sem_dynamodb(monkeypatch):
    monkeypatch.delenv("TABLE_NAME", raising=False)


def evento(codigo="6475", nome="ITLUP_KLm0_RM01", **extra):
    valor = {"codigo_curva": codigo, "nome_curva": nome, "data_liberacao": "20261126",
             "data_inclusao": "2026-11-26T18:05:00Z", **extra}
    return {"payload": {"key": None, "value": valor}}


def resposta_pricing(pus=(99950.0, 98800.0, 97650.0), dias=(1, 32, 62)):
    result = [{"dataVencimento": "2026-11-26", "valorPonto": 100000, "qtdDiasCorridos": 0, "qtdDiasUteis": 0,
               "indicadorVertice": 1}]
    for pu, d in zip(pus, dias):
        result.append({"dataVencimento": f"2026-12-{(d % 28) + 1:02d}", "valorPonto": pu, "qtdDiasCorridos": d,
                       "qtdDiasUteis": round(d * 252 / 365), "indicadorVertice": 1})
    result.append({"dataVencimento": "2026-12-20", "valorPonto": 99000, "qtdDiasCorridos": 24,
                   "qtdDiasUteis": 16, "indicadorVertice": 0})
    return {"success": True, "request": {"nomeCurva": "X", "dataExec": "20261126"}, "result": result, "errors": None}
```

### `app/tests/test_app.py`

```python
"""Substitui o test_app.py de exemplo do template (mesmos nomes de teste), agora testando a obterdadoscurva."""
import json

import lambda_function


def test_validate_message():
    """Evento sem os campos da curva: a Lambda não quebra, marca INVALIDO."""
    retorno = lambda_function.lambda_handler({"numero": "10", "context": "Null"}, None)
    json.dumps(retorno)                                   # retorno serializável
    assert retorno["resultados"][0]["status"] == "INVALIDO"


def test_validate_message_exception():
    """Evento de curva fora do escopo: ignorado sem chamar STS/API."""
    evento = {"payload": {"value": {"codigo_curva": "9999", "nome_curva": "FORA",
                                    "data_liberacao": "20261126",
                                    "data_inclusao": "2026-11-26T18:05:00Z"}}}
    retorno = lambda_function.lambda_handler(evento, None)
    assert retorno["resultados"][0]["status"] == "IGNORADA"
```

### `app/tests/test_controle_service.py`

```python
from src import controle_service as controle


def test_desligado_sem_table_name(sem_dynamodb):
    assert not controle.habilitado()
    assert controle.obter("pk", "sk") is None


def test_chave_do_guia():
    pk, sk = controle.chave("6475", "20261126", "2026-11-26T18:05:00Z")
    assert pk == "CURVE#6475#20261126"
    assert sk == "EVENT#2026-11-26T18:05:00Z"


def test_ciclo_de_status_local(controle_local):
    pk, sk = controle.chave("6475", "20261126", "2026-11-26T18:05:00Z")
    controle.atualizar(pk, sk, controle.RECEIVED, "cid-1", campos={"curveCode": "6475"}, contar_tentativa=True)
    controle.atualizar(pk, sk, controle.ERROR, "cid-1", erro="falhou")
    item = controle.obter(pk, sk)
    assert item["status"] == controle.ERROR
    assert item["lastError"] == "falhou"
    assert item["curveCode"] == "6475"
    controle.atualizar(pk, sk, controle.QUEUED, "cid-1")
    assert controle.obter(pk, sk)["status"] in controle.JA_ENFILEIRADA


def test_hash_e_payload():
    assert controle.hash_payload({"a": 1}) == controle.hash_payload({"a": 1})
    assert controle.hash_payload({"a": 1}) != controle.hash_payload({"a": 2})


class _TabelaFalsa:
    """Imita a Table do boto3 (get_item / update_item / query) para testar o caminho do DynamoDB real."""

    def __init__(self, condicional_falha=False):
        self.atualizacoes, self.itens, self.condicional_falha = [], {}, condicional_falha

    def get_item(self, Key):
        return {"Item": self.itens.get((Key["PK"], Key["SK"]))}

    def update_item(self, **parametros):
        self.atualizacoes.append(parametros)
        if self.condicional_falha:
            raise type("ConditionalCheckFailedException", (Exception,), {})("ConditionalCheckFailed")

    def query(self, KeyConditionExpression):
        return {"Items": list(self.itens.values())}


def _usar_tabela(monkeypatch, tabela):
    monkeypatch.setenv("TABLE_NAME", "murex-curves-capture-dev")
    monkeypatch.setattr(controle, "_tabela", lambda: tabela)


def test_dynamodb_update_item(monkeypatch):
    from decimal import Decimal
    tabela = _TabelaFalsa()
    _usar_tabela(monkeypatch, tabela)
    monkeypatch.setenv("TTL_DIAS", "30")
    assert controle.atualizar("P", "S", controle.CAPTURED, "cid", campos={"pillars": [{"pu": 99.5}], "nada": None},
                              erro="x", contar_tentativa=True)
    p = tabela.atualizacoes[0]
    assert p["Key"] == {"PK": "P", "SK": "S"}
    assert "#at = if_not_exists(#at, :zero) + :um" in p["UpdateExpression"]
    assert "ConditionExpression" in p
    assert Decimal("99.5") in [v[0]["pu"] for v in p["ExpressionAttributeValues"].values() if isinstance(v, list)]


def test_dynamodb_status_entregue_nao_volta(monkeypatch):
    _usar_tabela(monkeypatch, _TabelaFalsa(condicional_falha=True))
    assert controle.atualizar("P", "S", controle.ERROR, "cid") is False


def test_dynamodb_obter_e_versao_entregue(monkeypatch):
    from decimal import Decimal
    tabela = _TabelaFalsa()
    tabela.itens[("P", "S1")] = {"PK": "P", "SK": "S1", "status": "DELIVERED", "payloadHash": "h",
                                 "totalPillars": Decimal("3"), "fator": Decimal("1.5")}
    _usar_tabela(monkeypatch, tabela)
    item = controle.obter("P", "S1")
    assert item["totalPillars"] == 3 and item["fator"] == 1.5
    assert controle.versao_entregue_com_hash("P", "h", "S2") == "S1"
    assert controle.versao_entregue_com_hash("P", "outro", "S2") is None


def test_dynamodb_fora_do_ar_nao_derruba(monkeypatch):
    class _Quebrada:
        def __getattr__(self, nome):
            raise RuntimeError("dynamo fora")
    _usar_tabela(monkeypatch, _Quebrada())
    assert controle.obter("P", "S") is None
    assert controle.atualizar("P", "S", controle.RECEIVED, "cid") is False
    assert controle.versao_entregue_com_hash("P", "h", "S") is None


def test_payload_grande_nao_e_guardado(monkeypatch):
    monkeypatch.setattr(controle, "LIMITE_RAW_PAYLOAD", 10)
    assert controle.payload_para_item({"a": "x" * 50}) is None
    assert controle.payload_para_item({}) == "{}"
```

### `app/tests/test_curva_event_model.py`

```python
import pytest

from src.curva_event_model import CurvaEventModel, EventoInvalido


def _valor(**extra):
    base = {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261126",
            "data_inclusao": "2026-11-26T18:05:00Z"}
    base.update(extra)
    return base


def test_evento_minimo_usa_liberacao_como_execucao():
    curva = CurvaEventModel.from_event(_valor())
    assert curva.codigo_curva == "6475"
    assert curva.data_execucao == "20261126"
    assert curva.tipo_curva is None
    assert curva.correlation_id is None


def test_data_execucao_do_evento_tem_prioridade_e_aceita_iso():
    curva = CurvaEventModel.from_event(_valor(data_execucao="2026-11-25", url="https://x", correlation_id="abc"))
    assert curva.data_execucao == "20261125"
    assert curva.data_liberacao == "20261126"
    assert curva.url == "https://x"
    assert curva.correlation_id == "abc"


def test_so_data_execucao_preenche_liberacao():
    valor = _valor(data_execucao="20261125")
    valor.pop("data_liberacao")
    curva = CurvaEventModel.from_event(valor)
    assert curva.data_liberacao == "20261125"


@pytest.mark.parametrize("campo", ["codigo_curva", "nome_curva", "data_inclusao"])
def test_campo_obrigatorio_ausente(campo):
    valor = _valor()
    valor.pop(campo)
    with pytest.raises(EventoInvalido):
        CurvaEventModel.from_event(valor)


def test_sem_nenhuma_data():
    valor = _valor()
    valor.pop("data_liberacao")
    with pytest.raises(EventoInvalido):
        CurvaEventModel.from_event(valor)


def test_tipo_invalido_e_data_invalida():
    with pytest.raises(EventoInvalido):
        CurvaEventModel.from_event(_valor(nome_tipo_curva="XPTO"))
    with pytest.raises(EventoInvalido):
        CurvaEventModel.from_event(_valor(data_liberacao="26/11/2026"))
    with pytest.raises(EventoInvalido):
        CurvaEventModel.from_event("não é dict")


def test_tipo_valido_normalizado():
    assert CurvaEventModel.from_event(_valor(nome_tipo_curva="transfer")).tipo_curva == "TRANSFER"
    assert CurvaEventModel.from_event(_valor()).to_dict()["nome_curva"] == "ITLUP_KLm0_RM01"
```

### `app/tests/test_curvas_escopo.py`

```python
from src.curvas_escopo import CURVAS_PADRAO, esta_no_escopo


def test_escopo_padrao_do_guia(monkeypatch):
    monkeypatch.delenv("CURVAS_PERMITIDAS", raising=False)
    assert CURVAS_PADRAO["6475"] == "ITLUP_KLm0_RM01"
    assert esta_no_escopo("6464") and esta_no_escopo("6453") and esta_no_escopo("6475")
    assert not esta_no_escopo("9999")


def test_curvas_permitidas_substitui_lista(monkeypatch):
    monkeypatch.setenv("CURVAS_PERMITIDAS", "6475;1234")
    assert esta_no_escopo("1234")
    assert not esta_no_escopo("6464")


def test_asterisco_aceita_tudo(monkeypatch):
    monkeypatch.setenv("CURVAS_PERMITIDAS", "*")
    assert esta_no_escopo("qualquer")
```

### `app/tests/test_lambda_function.py`

```python
"""Fluxo completo da Lambda de captura com STS, API, Secrets Manager e SQS simulados."""
import pytest

import lambda_function
from src import controle_service as controle
from src.credentials_model import CredentialsModel
from src.http_request_error import HttpRequestError
from tests.conftest import evento, resposta_pricing


class _Im8Falso:
    respostas = {}

    def __init__(self, correlation_id, client_id):
        self.x_itau_correlation_id = correlation_id

    def obter_cadastro(self, token, curva):
        return "BASE", "DC - 360"

    def obter_pontos(self, token, curva):
        resposta = self.respostas.get(curva.codigo_curva, resposta_pricing())
        if isinstance(resposta, Exception):
            raise resposta
        return resposta, f"https://x/pontoscurvas/{curva.nome_curva}"


class _StsFalso:
    def obtain_sts_token(self, credenciais):
        return "tok"


@pytest.fixture
def servicos(monkeypatch):
    enviadas = []
    _Im8Falso.respostas = {}
    monkeypatch.setattr(lambda_function, "obtain_client_credentials", lambda: CredentialsModel("id", "s"))
    monkeypatch.setattr(lambda_function, "StsService", _StsFalso)
    monkeypatch.setattr(lambda_function, "Im8CurvasService", _Im8Falso)
    monkeypatch.setattr(lambda_function, "publicar_mensagem", lambda m: enviadas.append(m) or True)
    monkeypatch.delenv("CURVAS_PERMITIDAS", raising=False)
    return enviadas


def _por_codigo(resultado):
    return {r.get("codigo_curva"): r for r in resultado["resultados"]}


def test_captura_com_dynamodb_publica_mensagem_leve(servicos, controle_local):
    resultado = lambda_function.lambda_handler([evento(), evento("9999", "FORA")], None)
    r = _por_codigo(resultado)
    assert r["6475"]["status"] == "CAPTURADA" and r["6475"]["total_pilares"] == 3
    assert r["9999"]["status"] == "IGNORADA"
    assert set(servicos[0]) == {"correlation_id", "pk", "sk", "curva"}          # mensagem leve
    item = controle.obter(r["6475"]["pk"], r["6475"]["sk"])
    assert item["status"] == controle.QUEUED and item["totalPillars"] == 3


def test_evento_repetido_nao_captura_de_novo(servicos, controle_local):
    lambda_function.lambda_handler([evento()], None)
    segunda = lambda_function.lambda_handler([evento()], None)
    assert _por_codigo(segunda)["6475"]["status"] == "DUPLICADA"
    assert len(servicos) == 1


def test_sem_dynamodb_publica_mensagem_completa(servicos, sem_dynamodb):
    lambda_function.lambda_handler(evento(), None)
    assert "pilares" in servicos[0] and len(servicos[0]["pilares"]) == 3


def test_preserva_correlation_id_e_data_execucao_do_evento(servicos, controle_local):
    resultado = lambda_function.lambda_handler([evento(correlation_id="cid-evento", data_execucao="20261125")], None)
    r = _por_codigo(resultado)["6475"]
    assert r["pk"] == "CURVE#6475#20261125"
    assert servicos[0]["correlation_id"] == "cid-evento"


def test_erro_na_api_marca_error(servicos, controle_local):
    _Im8Falso.respostas = {"6475": HttpRequestError(message="Forbidden", status_code=403, url_called="https://x")}
    r = _por_codigo(lambda_function.lambda_handler([evento()], None))["6475"]
    assert r["status"] == "ERRO"
    assert controle.obter(r["pk"], r["sk"])["status"] == controle.ERROR
    assert servicos == []


def test_curva_sem_pontos_e_pu_zerado(servicos, controle_local):
    _Im8Falso.respostas = {"6475": {"success": False, "result": None, "errors": ["Curva não existe"]},
                           "6464": resposta_pricing(pus=(0, 1, 2))}
    r = _por_codigo(lambda_function.lambda_handler([evento(), evento("6464", "CUD_KLm0_RM01")], None))
    assert r["6475"]["status"] == "ERRO" and r["6464"]["status"] == "ERRO"


def test_falha_no_envio_da_sqs_marca_error(servicos, controle_local, monkeypatch):
    def falha(_):
        raise RuntimeError("sqs fora")
    monkeypatch.setattr(lambda_function, "publicar_mensagem", falha)
    r = _por_codigo(lambda_function.lambda_handler([evento()], None))["6475"]
    assert r["status"] == "ERRO" and "SQS" in r["erro"]


def test_evento_invalido_e_falha_de_token(servicos, controle_local, monkeypatch):
    assert lambda_function.lambda_handler([{"payload": {"value": {}}}], None)["resultados"][0]["status"] == "INVALIDO"

    def sem_credencial():
        raise RuntimeError("secrets fora")
    monkeypatch.setattr(lambda_function, "obtain_client_credentials", sem_credencial)
    with pytest.raises(RuntimeError):
        lambda_function.lambda_handler([evento()], None)
    pk, sk = controle.chave("6475", "20261126", "2026-11-26T18:05:00Z")
    assert controle.obter(pk, sk)["status"] == controle.ERROR


def _evento_kafka(*valores):
    """Formato do gatilho Kafka da própria Lambda (consumer / usuário sistêmico)."""
    import base64
    import json
    topico = "gestao-de-riscos-informacao-calculo-curva-disponibilizada-0"
    return {"eventSource": "SelfManagedKafka", "records": {topico: [
        {"topic": topico[:-2], "partition": 0, "offset": i, "timestamp": 0, "timestampType": "CREATE_TIME",
         "key": None, "headers": [], "value": base64.b64encode(json.dumps(v).encode()).decode()}
        for i, v in enumerate(valores)]}}


def test_gatilho_kafka_direto_na_lambda(servicos, controle_local):
    valor = evento()["payload"]["value"]
    fora = evento("9999", "FORA")["payload"]["value"]
    r = _por_codigo(lambda_function.lambda_handler(_evento_kafka(valor, fora), None))
    assert r["6475"]["status"] == "CAPTURADA"
    assert r["9999"]["status"] == "IGNORADA"
    assert len(servicos) == 1


def test_value_como_texto_json_e_kafka_invalido(servicos, sem_dynamodb):
    import json
    valor = json.dumps(evento()["payload"]["value"])
    assert _por_codigo(lambda_function.lambda_handler({"payload": {"value": valor}}, None))["6475"]["status"] == "CAPTURADA"
    ruim = {"eventSource": "SelfManagedKafka", "records": {"t-0": [{"value": "não é json"}]}}
    assert lambda_function.lambda_handler(ruim, None)["resultados"][0]["status"] == "INVALIDO"
```

### `app/tests/test_pilares_service.py`

```python
import pytest

from src.pilares_service import RespostaPontosInvalida, extrair_pontos, filtrar_pilares
from tests.conftest import resposta_pricing


def test_filtra_vertices_e_calcula_fator():
    pontos, pilares = filtrar_pilares(resposta_pricing())
    assert len(pontos) == 5
    assert [p["dias_corridos"] for p in pilares] == [1, 32, 62]      # D0 e ponto interpolado ficam de fora
    assert pilares[0]["fator"] == pytest.approx(100000 / 99950.0)


def test_pu_zerado_e_erro_funcional():
    resposta = resposta_pricing(pus=(99950.0, 0, 97650.0))
    with pytest.raises(RespostaPontosInvalida):
        filtrar_pilares(resposta)


def test_pu_invalido_e_erro_funcional():
    resposta = resposta_pricing()
    resposta["result"][1]["valorPonto"] = "abc"
    with pytest.raises(RespostaPontosInvalida):
        filtrar_pilares(resposta)


def test_success_false_da_api():
    with pytest.raises(RespostaPontosInvalida):
        extrair_pontos({"success": False, "result": None, "errors": ["Curva não existe"]})


def test_formato_transfer():
    resposta = {"cod_curv": 1, "txt_objt_vlr_curv": [
        {"dat_vcto": "07/08/2027 00:00:00", "vlr_pont": 95000, "qtd_dia_crri": 365, "qtd_dia_util": 252, "ind_vrte": 1}]}
    _, pilares = filtrar_pilares(resposta)
    assert pilares[0]["data_vencimento"] == "2027-08-07"
    assert pilares[0]["dias_corridos"] == 365
```

### `app/tests/test_servicos_http.py`

```python
"""STS, API de curvas e Secrets Manager com respostas simuladas (sem rede)."""
import json

import pytest

from src import credentials_service, im8_curvas_service, sts_service
from src.credentials_model import CredentialsModel
from src.curva_event_model import CurvaEventModel
from src.http_request_error import HttpRequestError


class _Resposta:
    def __init__(self, status=200, corpo=None, url="https://x"):
        self.status_code, self._corpo, self.url = status, corpo, url
        self.reason, self.headers = "OK" if status == 200 else "Forbidden", {}
        self.content = json.dumps(corpo).encode() if corpo is not None else b""
        self.text = self.content.decode()

    def json(self):
        if self._corpo is None:
            raise ValueError("sem json")
        return self._corpo


class _Sessao:
    def __init__(self, respostas):
        self.respostas, self.chamadas = list(respostas), []

    def mount(self, *a):
        pass

    def get(self, **kwargs):
        self.chamadas.append(kwargs)
        return self.respostas.pop(0)


def _curva(tipo=None):
    curva = CurvaEventModel.from_event({"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01",
                                        "data_liberacao": "20261126", "data_inclusao": "2026-11-26T18:05:00Z"})
    curva.tipo_curva = tipo
    return curva


def test_token_sts(monkeypatch):
    sessao = _Sessao([_Resposta(200, {"access_token": "tok"})])
    monkeypatch.setattr(sts_service.requests, "Session", lambda: sessao)
    assert sts_service.StsService().obtain_sts_token(CredentialsModel("id", "segredo")) == "tok"
    assert sessao.chamadas[0]["data"]["grant_type"] == "client_credentials"


def test_token_sts_erro(monkeypatch):
    monkeypatch.setattr(sts_service.requests, "Session", lambda: _Sessao([_Resposta(401, {})]))
    with pytest.raises(HttpRequestError):
        sts_service.StsService().obtain_sts_token(CredentialsModel("id", "segredo"))


def test_cadastro_e_pontos_pricing(monkeypatch):
    cadastro = [{"vigencias": [{"desTipoCurv": "BASE", "indUltiVers": True,
                                "curvaBase": {"prazo": {"nome": "DC - 360"}, "vertice": {"nome": "PU"}}}]}]
    sessao = _Sessao([_Resposta(200, cadastro), _Resposta(200, {"success": True, "result": []})])
    monkeypatch.setattr(im8_curvas_service.requests, "Session", lambda: sessao)
    servico = im8_curvas_service.Im8CurvasService("cid-1", "client-id")
    curva = _curva()
    assert servico.obter_cadastro("tok", curva) == ("BASE", "DC - 360")
    curva.tipo_curva = "BASE"
    _, url = servico.obter_pontos("tok", curva)
    assert url.endswith("/curvas/v1/pontoscurvas/ITLUP_KLm0_RM01")
    chamada = sessao.chamadas[1]
    assert chamada["params"] == {"data_execucao": "20261126", "filtro_vertices": "true"}
    assert chamada["headers"]["x-itau-apikey"] == "client-id"
    assert chamada["headers"]["x-itau-correlationID"] == "cid-1"
    assert "x-apigw-api-id" not in chamada["headers"]


def test_pontos_transfer_usa_data_com_hifen(monkeypatch):
    sessao = _Sessao([_Resposta(200, {"txt_objt_vlr_curv": []})])
    monkeypatch.setattr(im8_curvas_service.requests, "Session", lambda: sessao)
    im8_curvas_service.Im8CurvasService("cid", "id").obter_pontos("tok", _curva("TRANSFER"))
    assert sessao.chamadas[0]["params"] == {"codigocurva": "6475", "dataexecucaocurva": "2026-11-26"}


def test_api_403_vira_http_request_error(monkeypatch):
    monkeypatch.setattr(im8_curvas_service.requests, "Session", lambda: _Sessao([_Resposta(403, {"m": "x"})]))
    with pytest.raises(HttpRequestError):
        im8_curvas_service.Im8CurvasService("cid", "id").obter_cadastro("tok", _curva())


def test_cadastro_sem_tipo(monkeypatch):
    monkeypatch.setattr(im8_curvas_service.requests, "Session", lambda: _Sessao([_Resposta(200, [{"vigencias": []}])]))
    with pytest.raises(ValueError):
        im8_curvas_service.Im8CurvasService("cid", "id").obter_cadastro("tok", _curva())


def test_credenciais_do_secrets_manager(monkeypatch):
    class _Secrets:
        def get_secret_value(self, SecretId):
            return {"SecretString": json.dumps({"chave_id": "meu-id", "chave_secret": "meu-segredo"})}

    class _Sessao:
        def client(self, **kwargs):
            return _Secrets()

    monkeypatch.setenv("AWS_LAMBDA_CLIENT_ID", "chave_id")
    monkeypatch.setenv("AWS_LAMBDA_SECRET_ID", "chave_secret")
    monkeypatch.setenv("SECRET_MANAGER_NAME", "InfraSecretsMX3")
    monkeypatch.setattr(credentials_service.boto3.session, "Session", lambda: _Sessao())
    credenciais = credentials_service.obtain_client_credentials()
    assert credenciais.client_id == "meu-id"
```

### `app/tests/test_sqs_service.py`

```python
import json

from src import sqs_service


class _ClienteFalso:
    def __init__(self):
        self.enviadas = []

    def send_message(self, **parametros):
        self.enviadas.append(parametros)
        return {"MessageId": "m-1"}


def _mensagem():
    return {"correlation_id": "cid-1", "pk": "CURVE#6475#20261126", "sk": "EVENT#x",
            "curva": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01"}}


def test_sem_fila_configurada_nao_envia(monkeypatch):
    monkeypatch.delenv("FILA_CURVAS_URL", raising=False)
    assert sqs_service.publicar_mensagem(_mensagem()) is False


def test_envia_com_tipo_e_atributos(monkeypatch):
    falso = _ClienteFalso()
    monkeypatch.setenv("FILA_CURVAS_URL", "https://sqs.sa-east-1.amazonaws.com/1/murex-curves-queue-dev")
    monkeypatch.setattr(sqs_service, "_cliente", lambda: falso)
    assert sqs_service.publicar_mensagem(_mensagem()) is True
    enviada = falso.enviadas[0]
    assert json.loads(enviada["MessageBody"])["tipo"] == "CURVA"
    assert enviada["MessageAttributes"]["codigoCurva"]["StringValue"] == "6475"
    assert "MessageGroupId" not in enviada


def test_fila_fifo(monkeypatch):
    falso = _ClienteFalso()
    monkeypatch.setenv("FILA_CURVAS_URL", "https://sqs.sa-east-1.amazonaws.com/1/fila.fifo")
    monkeypatch.setattr(sqs_service, "_cliente", lambda: falso)
    sqs_service.publicar_mensagem(_mensagem())
    assert falso.enviadas[0]["MessageGroupId"] == "curva-6475"
    assert "#" not in falso.enviadas[0]["MessageDeduplicationId"]
```
