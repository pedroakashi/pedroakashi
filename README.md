# HOM: Terraform da `obterdadoscurva`

**Objetivo:** subir a captura de curvas para **homologação** (conta **`494148151653`**, Tesourariamurex-hom) com a mesma configuração validada em DEV (IM8 + taxa + DynamoDB + fila), para fazer o **teste assíncrono pelo Kafka**.

| Passo | O quê | Onde |
|---|---|---|
| 0 | Pré-requisitos em HOM (fila, tabela, credencial, STS, connector) | Console HOM / Well / Iago |
| 1 | `infra/inventories/hom/terraform.tfvars` | Repo |
| 2 | Policy (conferir) | Repo |
| 3 | Testes locais | VS Code |
| 4 | Subir: DEV → HOM | GitHub |
| 5 | Depois do deploy em HOM | Console HOM |
| 6 | Teste síncrono em HOM | Console HOM |

**Valores de HOM usados do começo ao fim:**

| O quê | Valor |
|---|---|
| Conta | `494148151653` |
| Região | `sa-east-1` (São Paulo) |
| Fila | `murex-curves-queue-hom` |
| DLQ | `murex-curves-queue-hom-dlq` |
| Tabela | `murex-curves-capture-hom` |
| Lambda | `obterdadoscurva` |

---

## PASSO 0: Pré-requisitos em HOM (antes do deploy)

Sem estes itens, o deploy até passa, mas a Lambda falha na primeira execução.

| # | Item | Quem | Como conferir |
|---|---|---|---|
| 0.1 | Fila `murex-curves-queue-hom` + DLQ | Você (console) | **SQS** na conta HOM |
| 0.2 | Tabela `murex-curves-capture-hom` | Você (console) | **DynamoDB** na conta HOM |
| 0.3 | Chaves `CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA` e `SECRET_ID_LAMBDA_OBTER_DADOS_CURVA` no `InfraSecretsMX3` de HOM | Well | Só confirmar que **existem** (não copie valores) |
| 0.4 | URL do STS de HOM | ✅ | `https://hom-sts-int.mbi.cloud.ihf` (igual à `obterdadospreco` de HOM) |
| 0.5 | URL do IM8 de curvas em HOM | Iago / Well | Confirmar `https://curvas-v1-distribuiprecoscorporativos.api-sp.hom.aws.cloud.ihf` |
| 0.6 | Connector Kafka de HOM com permissão de invocar a Lambda (`kafka-hom-connectlambda-x-account-role`) | Iago / Well | A `obterdadospreco` é disparada por **SQS** (`PAYLOAD-ATIVOS-SQS`), não por Kafka: não tem bloco para copiar. Confirmar com o Iago como o connector de HOM ganha permissão na `obterdadoscurva` |

> **Avise o Well** dos recursos criados pelo console (fila e tabela), igual foi feito em DEV.
> O `InfraSecretsMX3` é compartilhado: só **adicionar** chaves, nunca alterar ou apagar as que existem.

### 0.1. Criar a fila e a DLQ (mesma configuração de DEV)

Entre no console na **conta HOM** (`494148151653`), região **São Paulo**.

**DLQ primeiro:**
1. Barra de pesquisa → **`SQS`** → **Simple Queue Service** → **Criar fila**.
2. **Tipo**: Padrão · **Nome**: `murex-curves-queue-hom-dlq`.
3. **Configuração**: deixe o padrão, só troque **Período de retenção da mensagem** para **14 dias**.
4. **Criptografia**: deixe a padrão (habilitada).
5. **Tags**: `sigla` = `mx3` · `produto` = `Tesourariamurex` · `jornada` = `integracao-curvas`.
6. **Criar fila**.

**Fila principal:**
1. **Criar fila** → **Tipo**: Padrão · **Nome**: `murex-curves-queue-hom`.
2. **Configuração**:
   - **Tempo limite de visibilidade**: `150 segundos` (no mínimo 6× o timeout da gravação, 25 s)
   - **Período de retenção da mensagem**: `4 dias`
3. **Fila de mensagens mortas**: **Habilitado** → escolha `murex-curves-queue-hom-dlq` → **Máximo de recebimentos**: `3`.
4. **Tags**: as mesmas da DLQ.
5. **Criar fila** → **anote a URL**: tem que ser `https://sqs.sa-east-1.amazonaws.com/494148151653/murex-curves-queue-hom`.

> Se em DEV você usou outros valores de visibilidade/retenção, use os mesmos de DEV: abra a `murex-curves-queue-dev` → **Editar** e copie.

### 0.2. Criar a tabela (mesma configuração de DEV)

1. Barra de pesquisa → **`DynamoDB`** → **Tabelas** → **Criar tabela**.
2. **Nome da tabela**: `murex-curves-capture-hom`
3. **Chave de partição**: `PK` · **String**
4. **Chave de classificação**: `SK` · **String**
5. **Configurações da tabela**: **Personalizar configurações** → **Capacidade**: **Sob demanda**.
6. **Proteção contra exclusão**: **ativada**.
7. **Tags**: `sigla` = `mx3` · `produto` = `Tesourariamurex` · `jornada` = `integracao-curvas`.
8. **Criar tabela** → espere **Ativo**.
9. Abra a tabela → aba **Configurações adicionais**:
   - **Vida útil (TTL)** → **Ativar** → atributo: `ttl` → **Ativar TTL**.
   - **Recuperação para um ponto no tempo (PITR)** → **Editar** → **Ativar** → **Salvar**.

> Confira o nome das chaves na tabela de DEV (`murex-curves-capture-dev` → **Visão geral**): use **exatamente** o mesmo (`PK`/`SK`).

---

## PASSO 1: `infra/inventories/hom/terraform.tfvars`

### 1.1. Bloco de cima (substituir do início do arquivo até o `memory_size`)

Pronto para colar (a `URLSts` de HOM já está preenchida).

```hcl
#################################################################################
# Configurações básicas do recurso no ambiente de Homologação
#################################################################################
availability_zones = ["sa-east-1a", "sa-east-1b", "sa-east-1c"]
function_name      = "obterdadoscurva"
runtime            = "python3.12"
handler            = "lambda_function.lambda_handler"
description        = "Captura de curvas IM8 para o Murex Uruguai"
account_name       = "Tesourariamurex"
environment_variables = {
  "ENVIRONMENT"          = "HOM",
  "VALIDATE"             = "TRUE",
  "AWS_REGION_NAME"      = "sa-east-1",
  "SECRET_MANAGER_NAME"  = "InfraSecretsMX3",
  "AWS_LAMBDA_CLIENT_ID" = "CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA",
  "AWS_LAMBDA_SECRET_ID" = "SECRET_ID_LAMBDA_OBTER_DADOS_CURVA",
  "URLSts"               = "https://hom-sts-int.mbi.cloud.ihf",
  "URL_IM8_CURVAS"       = "https://curvas-v1-distribuiprecoscorporativos.api-sp.hom.aws.cloud.ihf",
  "CA_CERT_PATH"         = "/opt/certs/ca_bundle.crt",
  "FILA_CURVAS_URL"      = "https://sqs.sa-east-1.amazonaws.com/494148151653/murex-curves-queue-hom",
  "TABLE_NAME"           = "murex-curves-capture-hom",
  "TTL_DIAS"             = "90",
  "CAPITALIZACAO"        = "exponencial",
  "CURVAS_PERMITIDAS"    = "6475;6453;2305",
  "LOG_JSON"             = "true"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
squad_id         = "Plataforma Offshore"
sigla            = "mx3"

timeout     = 240
memory_size = 512
```

**O que mudou em relação ao HOM antigo e por quê:**

| Variável | Valor | Motivo |
|---|---|---|
| `TABLE_NAME` | `murex-curves-capture-hom` | Mesmo desenho validado em DEV (DynamoDB nas duas Lambdas). **A tabela tem que existir (0.2) antes do deploy** |
| `TTL_DIAS` | `90` | Igual DEV: os itens expiram sozinhos |
| `CAPITALIZACAO` | `exponencial` | Igual DEV. Se o Alex pedir linear, só trocar aqui |
| `CURVAS_PERMITIDAS` | `6475;6453;2305` | Só as 3 curvas que têm configuração Murex na gravação (ITLUP, CUI, USD). Com `""` a captura aceitaria as 39 curvas do guia, e as outras 36 iriam para a DLQ na gravação com "sem configuração Murex" |

> **`availability_zones`:** as 3 zonas, igual à `obterdadospreco` de HOM (em DEV ficou só `1b` por falta de IP). Se o deploy der `out of IP addresses`, tire a zona citada no erro.
>
> **`X_APIGW_API_ID`:** a `obterdadospreco` de HOM usa `29e1s5auq9`, que é o ID da API de **preços**. A captura de curvas não usou essa variável em DEV e funcionou. Se em HOM o IM8 de curvas responder **403**, peça ao Iago o API ID da API de **curvas** e acrescente a linha `"X_APIGW_API_ID" = "<id>",` no bloco.

### 1.2. Bloco do Datadog (substituir o `datadog_configuration` inteiro)

```hcl
datadog_configuration = {
  enable = true
  tags = {
    "sigla"          = "mx3"
    "squad"          = "Plataforma Offshore"
    "condominio"     = "devops"
    "produto"        = "Tesourariamurex"
    "jornada"        = "integracao-curvas"
    "fluxo"          = "obterdadoscurva"
    "cloud_provider" = "aws"
    "account_id"     = "494148151653"
    "sigla_app"      = "MX3-O1000"
    "repo_url"       = "https://github.com/itau-corp/itau-mx3-app-obterdadoscurva"
    "env"            = "hom"
  }
  api_key       = "org-itau-hom-mx3-tesourariamurex-obterdadoscurva"
  service       = "curvas-mx3-obterdadoscurva"
  trace_enabled = false
}
```

> **`sigla_app` e `repo_url`:** têm que ser **iguais** aos do tfvars de **DEV** do repositório novo. Abra `infra/inventories/dev/terraform.tfvars`, confira esses dois e use os mesmos aqui (só o `account_id`, o `env` e a `api_key` mudam para HOM).

### 1.3. Resto do arquivo

Não mexa no resto (egress, CodeDeploy etc.):

- **`deployment_alias`:** deixe o valor que **já veio** no tfvars de HOM do repo da `obterdadoscurva` (a `obterdadospreco` usa `"hom1"`; é um nome por Lambda, não precisa ser igual).
- **`sgr_id_egress`** (se existir no arquivo): na `obterdadospreco` ele é o ID da regra de egress de uma SG **que já existia** em HOM (import temporário). A `obterdadoscurva` é nova em HOM, então **não copie** o `sgr-0b83b582c6778c2a8` da `obterdadospreco`. Deixe como está no repo da `obterdadoscurva`; se o plan reclamar dele, me mande o print antes de mexer.

### 1.4. Permissão do connector Kafka (só se a `obterdadospreco` tiver)

Abra o `infra/inventories/hom/terraform.tfvars` da **`obterdadospreco`** e procure por `kafka`, `connect` ou `allowed_triggers`.
- **Achou um bloco:** copie **igual** para o tfvars de HOM da `obterdadoscurva`, no mesmo lugar, trocando só o que tiver `obterdadospreco` por `obterdadoscurva`.
- **Não achou:** a permissão é dada do lado do connector. Confirme com o Iago antes do teste assíncrono.

---

## PASSO 2: Policy (só conferir)

Arquivo: `infra/iamsr/policy/policy-lambda-iamsr.json`.

A policy usa `*` no lugar da conta, então **vale para HOM sem mudança**. Confira que tem estes 4 blocos (além do de logs/ec2 do template):

| Sid | Ação | Recurso |
|---|---|---|
| `ControleCurvasDynamoDB` | `dynamodb:GetItem`, `UpdateItem`, `Query` | `*` |
| `LerCredenciaisDeCurvas` | `secretsmanager:GetSecretValue` | `arn:aws:secretsmanager:sa-east-1:*:secret:InfraSecretsMX3*` |
| `DecifrarSegredoEFila` | `kms:Decrypt`, `kms:GenerateDataKey` | `*` |
| `PublicarNaFilaDeCurvas` | `sqs:SendMessage` | `arn:aws:sqs:sa-east-1:*:murex-curves-queue-*` |

> O nome `murex-curves-queue-hom` casa com `murex-curves-queue-*`: não precisa mudar nada.
> A role é IAMSR: **só pelo JSON do repo**, nunca pelo console.

---

## PASSO 3: Testes locais

Terminal do VS Code, **na raiz** do repo:

```
pip install -r app\requirements-tests.txt
python -m pytest app\tests -q
```

Tudo tem que dar `passed`.

---

## PASSO 4: Subir (DEV → HOM)

A `develop` é protegida: sempre por branch + PR.

1. **GitHub Desktop** → **Current branch** → selecione **`develop`** → **Fetch origin** / **Pull origin**.
2. **Current branch** → **New branch** → nome: `feature/hom-obterdadoscurva` → **Create branch** (base: `develop`).
3. Faça as alterações dos Passos 1 e 2 → salve.
4. Em **Changes**, deixe marcado **só** o `infra/inventories/hom/terraform.tfvars` (e o `json` da policy, se mexeu).
5. **Summary**: `tfvars de HOM da obterdadoscurva` → **Commit to feature/hom-obterdadoscurva**.
6. **Publish branch** → **Create Pull Request** → no GitHub: **base: `develop`** ← **compare: `feature/hom-obterdadoscurva`** → **Create pull request**.
7. Espere o **1-[FEAT] Build & PR** ficar verde → **Merge pull request** → **Confirm merge**.
8. Acompanhe o **2-[DEV] Build & Deploy**. No fim, confira:
   - **AppSec** verde
   - **TAAC** verde
   - **`open-pr-to-release-branch`** executado → ele abre o PR para a branch de **release**
9. No GitHub → aba **Pull requests** → abra o PR para a **release** → espere os checks → **Merge**.
10. Acompanhe o workflow de **HOM** (aba **Actions**) até ficar verde.

> Se o workflow de HOM pedir aprovação, GMUD ou ID do plano de teste (Hopper), pare e me mande o print.
> **Artifactory 502** ou fila do runner: **Re-run failed jobs** / espere.

---

## PASSO 5: Depois do deploy em HOM

Console na **conta HOM** (`494148151653`).

### 5.1. Layer do certificado (obrigatório a cada deploy)

1. **Lambda** → **Funções** → **`obterdadoscurva`** → aba **Código** → desça até **Camadas** → **Adicionar uma camada**.
2. **Especificar um ARN** → cole:
   ```
   arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15
   ```
3. **Verificar** → **Adicionar**.
4. Confira em **Camadas**: `cloudsec-itau-ca-bundle-lambda-layer`, versão **15**.

> Se der erro de permissão na layer em HOM, veja qual ARN a `obterdadospreco` de HOM usa (**Código** → **Camadas**) e use o mesmo.

### 5.2. Conferir as variáveis

**Configuração** → **Variáveis de ambiente**:

| Chave | Valor |
|---|---|
| `ENVIRONMENT` | `HOM` |
| `URLSts` | a de HOM (Passo 0.4), **sem** `<` `>` |
| `FILA_CURVAS_URL` | `https://sqs.sa-east-1.amazonaws.com/494148151653/murex-curves-queue-hom` |
| `TABLE_NAME` | `murex-curves-capture-hom` |
| `CURVAS_PERMITIDAS` | `6475;6453;2305` |

### 5.3. Conferir a rede

**Configuração** → **VPC**: tem sub-redes e grupo de segurança. Anote o `sg-...` (vai ser útil se o IM8 de HOM der timeout).

---

## PASSO 6: Teste síncrono em HOM (antes do Kafka)

Prova que credencial, STS, IM8, tabela e fila de HOM estão ok. Depois disso, o teste assíncrono é só o Kafka chamando a mesma Lambda.

1. **`obterdadoscurva`** → aba **Testar** → **Criar novo evento** → **Nome do evento**: `hom-cui-1012`.
2. Apague tudo e cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6453",
        "nome_curva": "CUI_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-17T15:00:00Z"
      }
    }
  }
]
```

> A data tem que ter pontos no IM8 de **HOM**. Se o Iago passar outra data/curva carregada em HOM, troque `data_liberacao`.

3. **Salvar** → **Testar** → **Detalhes**. Esperado em `resultados[0]`:

| Campo | Esperado |
|---|---|
| `status` | **`CAPTURADA`** |
| `pk` | `CURVE#6453#20261210` |
| `enviada_fila` | `true` |

4. **DynamoDB** (HOM) → `murex-curves-capture-hom` → **Explorar itens** → **Consulta** → pk `CURVE#6453#20261210` → **Executar** → item com `status` **`QUEUED`** (ou `DELIVERED`, se a gravação de HOM já estiver no ar).
5. **SQS** (HOM) → `murex-curves-queue-hom` → **Mensagens disponíveis** = **1** (enquanto a gravação de HOM não existir, a mensagem fica esperando na fila; isso é normal).

> **Não** use **Pesquisar mensagens** na fila principal.

---

## Se der erro

| Onde | O que aparece | O que fazer |
|---|---|---|
| Deploy | `out of IP addresses` | Tirar a zona citada do `availability_zones` |
| Deploy | `17513` Sigla-App | `sigla_app` diferente do cadastrado: use o mesmo do tfvars de DEV |
| Deploy | `already exists` | Recurso antigo em HOM: me mande o print (não apague nada sem o Well) |
| Teste | `Could not find a suitable TLS CA certificate bundle` | Layer do CA (5.1) |
| Teste | Erro no STS / 401 / 403 | `URLSts` errada ou chaves de HOM faltando no `InfraSecretsMX3` (0.3 e 0.4) |
| Teste | `ResourceNotFoundException` (DynamoDB) | Tabela `murex-curves-capture-hom` não existe ou nome diferente (0.2) |
| Teste | `AccessDenied` / `NonExistentQueue` (SQS) | Fila `murex-curves-queue-hom` não existe ou URL errada (0.1) |
| Teste | Timeout no IM8 | Rede/SG de HOM: me mande o print |
| Teste | `ERRO` com Internal Server Error | Sem pontos no IM8 de HOM para essa data: outra data/curva com o Iago |
| Teste | `"status": "IGNORADA"` | Curva fora do `CURVAS_PERMITIDAS` |
| Teste | `403` do IM8 de curvas | Falta o `X_APIGW_API_ID` da API de curvas (nota do 1.1) |

---

## Checklist

- [ ] 0.1: fila `murex-curves-queue-hom` + DLQ criadas
- [ ] 0.2: tabela `murex-curves-capture-hom` (PK/SK, sob demanda, TTL `ttl`, PITR)
- [ ] 0.3: chaves de HOM no `InfraSecretsMX3` confirmadas com o Well
- [x] 0.4: `URLSts` de HOM (`https://hom-sts-int.mbi.cloud.ihf`)
- [ ] 0.5 e 0.6: URL do IM8 de HOM e connector Kafka confirmados com o Iago
- [ ] 1: tfvars de HOM (bloco de cima + Datadog; `deployment_alias` e `sgr_id_egress` como vieram)
- [ ] 2: policy conferida
- [ ] 3: testes locais `passed`
- [ ] 4: DEV verde → PR para release → HOM verde
- [ ] 5: layer do CA + variáveis conferidas
- [ ] 6: `CAPTURADA` + item na tabela + mensagem na fila (📸)
- [ ] Well avisado (fila e tabela criadas pelo console)

**Depois:** a `gravardadosmurexuruguai` em HOM (tabela, bucket de templates, EFS de HOM) e o teste assíncrono com o Iago publicando no tópico.
