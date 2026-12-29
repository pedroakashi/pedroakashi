# Etapa 2: memória/timeout da Lambda + SQS da captura

Repositório da Lambda: `itau-mx3-app-lambdacaptura-sftp` · Lambda: `mx3-captura-sftp-dev` · Conta: `338890946726`

Ordem: **Parte 0 (memória e timeout)** primeiro, porque o timeout da Lambda define o **tempo de visibilidade** da SQS (Parte 3).

---

## Parte 0: Memória e timeout da Lambda

**Alvo:**

| Configuração | Hoje | Alvo | Por quê |
|---|---|---|---|
| Memória | 256 MB | **1024 MB** | O código copia o arquivo em partes de 64 MB, até 10 ao mesmo tempo; com arquivo grande passa de 600 MB |
| Tempo limite | padrão do módulo (ver 0.1) | **900 s** (15 min, o máximo) | Arquivo grande demora para copiar |

### 0.1 Ver os valores atuais
1. Console → **Lambda** → `mx3-captura-sftp-dev` → aba **Configuração** → **Configuração geral**.
2. Anote **Memória** e **Tempo limite**.

> **Não altere pelo console.** A próxima pipeline sobrescreve o que for mudado à mão. A mudança vai pelo Terraform (abaixo).

### 0.2 Descobrir como o template recebe esses valores
No VS Code, no repositório da Lambda, **Ctrl+Shift+F**:

1. Procure `memory_size`.
2. Procure `timeout`.

Veja **em quais arquivos** aparecem e siga o caso que bater:

| O que a busca mostrou | Caso |
|---|---|
| Aparece em `infra/variables.tf` **e** em `infra/main.tf` (dentro do `module "lambda"`) | **A** |
| Aparece em `infra/variables.tf`, mas **não** em `infra/main.tf` | **B** |
| **Não** aparece em nenhum dos dois | **C** |

> Se aparecer com **outro nome** (ex.: `lambda_memory_size`, `lambda_timeout`), use o nome que aparecer no lugar de `memory_size`/`timeout` em tudo abaixo.

### Caso A: só o `tfvars`
Em `infra/inventories/dev/terraform.tfvars`, logo **abaixo** da linha `description = ...`, acrescente:

```hcl
memory_size        = 1024                                                # Memória da Lambda (MB)
timeout            = 900                                                 # Tempo limite da Lambda (segundos)
```

### Caso B: `tfvars` + repassar no `main.tf`
1. Faça o Caso A.
2. Em `infra/main.tf`, dentro do `module "lambda" { ... }`, logo abaixo da linha `custom_subnet_ids = var.custom_subnet_ids`, acrescente:
   ```hcl
     memory_size                                    = var.memory_size
     timeout                                        = var.timeout
   ```
   (antes do `}` que fecha o `module "lambda"`)

### Caso C: declarar a variável, repassar e preencher
1. Faça o Caso B.
2. No **final** de `infra/variables.tf`, acrescente:
   ```hcl

   variable "memory_size" {
     type        = number
     description = "Memória da função Lambda em MB"
     default     = 1024
   }

   variable "timeout" {
     type        = number
     description = "Tempo limite da função Lambda em segundos"
     default     = 900
   }
   ```

> Se a pipeline falhar com `Unsupported argument` apontando para `memory_size` ou `timeout`, o módulo do banco usa outro nome para esses campos. Mande o print do erro que eu acerto.

### 0.3 Subir e conferir
1. **Ctrl+S** em todos os arquivos alterados.
2. GitHub Desktop → **Summary:** `feat: memoria 1024 e timeout 900 na lambda de captura` → **Commit** → **Push origin**.
3. Pipeline verde → console → **Configuração geral** deve mostrar **Memória 1024 MB** e **Tempo limite 15 min 0 s**.
4. Rode de novo o teste `teste-acesso-hubble` (aba **Testar**): continua dando `NoSuchKey` no `GetObject` = tudo certo.

> **Anote o tempo limite final (900 s).** Ele é usado na Parte 3.

---
Hoje a Lambda `mx3-captura-sftp-dev` só roda quando você clica em **Testar**. Com a SQS, ela roda sozinha quando chega arquivo:

```
SFG grava em b2b-receive-dev/MX3/  →  SNS da Hubble  →  SQS mx3-captura-sftp-dev (nossa)  →  Lambda mx3-captura-sftp-dev
```

Base: doc da Hubble, seção **"Criação do SQS - Opcional"** (página *FTF → Implantação → Troca de arquivos financeiros*).

## Valores usados (mantenha iguais)

| O quê | Valor |
|---|---|
| Conta | `338890946726` (Tesourariamurex dev) |
| Nome da fila | `mx3-captura-sftp-dev` |
| ARN da fila | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` |
| Lambda | `mx3-captura-sftp-dev` |
| Repositório da Lambda | `itau-mx3-app-lambdacaptura-sftp` |

> A policy da Lambda **já** tem permissão para ler essa fila (bloco `ConsumirSqs`, com esse mesmo nome). Se você usar outro nome de fila, me avise para trocar lá também.

---

## Parte 0B: Teste de captura com arquivo real da Hubble (sem SQS)

Valida que a Lambda **lê** do bucket da Hubble e **grava** no `mx3-sftp-entrada-dev`, antes de ligar a SQS.

> Só a Hubble (ou o SFG) consegue colocar arquivo em `b2b-receive-dev/MX3/`: nossa role lá só tem **leitura** nesse bucket.

1. Peça no RITM8553033 ou no Teams:
   ```
   Danillo, obrigado pela role! O AssumeRole já funcionou em dev.
   Para validar a leitura de ponta a ponta, consegue colocar um arquivo de teste em
   b2b-receive-dev/MX3/teste-mx3.txt (qualquer conteúdo)? Aí eu rodo a Lambda apontando para ele.
   ```
2. Confirme que a Lambda está com o código da **Fase 1** (transformadora opcional) e **sem** a variável `TRANSFORMADORA_FUNCTION`.
3. **Lambda** → `mx3-captura-sftp-dev` → aba **Testar** → **Criar novo evento** → nome `teste-arquivo-real` → cole (troque o nome do arquivo se a Hubble usar outro):
   ```json
   {
     "Records": [
       {
         "messageId": "teste-arquivo-real",
         "body": "{\"Records\": [{\"s3\": {\"bucket\": {\"name\": \"b2b-receive-dev\"}, \"object\": {\"key\": \"MX3/teste-mx3.txt\"}}}]}"
       }
     ]
   }
   ```
4. **Salvar** → **Testar**.

**Deve aparecer:**
- **Response:** `{"batchItemFailures": []}` (lista vazia = sem erro)
- **Log:**
  ```
  [INFO] recebendo arquivo 'MX3/teste-mx3.txt' modificado em ... (N bytes)
  [INFO] arquivo copiado para s3://mx3-sftp-entrada-dev/MX3/teste-mx3.txt
  [INFO] TRANSFORMADORA_FUNCTION vazia - transformadora nao chamada (fase 1)
  ```
- **S3** → `mx3-sftp-entrada-dev` → pasta `MX3/` → `teste-mx3.txt` está lá.

| Se aparecer | Causa | O que fazer |
|---|---|---|
| `NoSuchKey` no `GetObject` | Arquivo ainda não está lá, ou nome diferente | Confirme o nome exato com a Hubble |
| `AccessDenied` no `PutObject` | Policy da Lambda sem acesso ao `mx3-sftp-entrada-dev` | Confira o bloco `BucketEntrada` na policy |
| `AccessDenied` ou `KMS` no upload | Chave do bucket | Confira o bloco `KmsContaDev` (conta `338890946726`) |
| `Task timed out` | Timeout baixo | Faça a Parte 0 antes |

---

## Parte 1: Criar o repositório da SQS (passos 1 e 2 da doc)

Os passos 1 e 2 da doc **não estavam nas fotos**. Abra a seção "Criação do SQS - Opcional" na página da doc e siga os dois primeiros passos (criar o repositório e clonar). Pelo passo 3, o fluxo é:

1. Criar um repositório novo pelo **IU Pipes** (como foi feito com o da Lambda).
   - Nome sugerido, seguindo o padrão do repositório da Lambda: `itau-mx3-infra-sqscaptura-sftp`.
2. Clonar o repositório pelo **GitHub Desktop**: **File** → **Clone repository** → escolha o repositório → **Clone**.

**Deve ficar assim** (igual à imagem da doc):

```
itau-mx3-infra-sqscaptura-sftp/
├── .git/
├── .github/
├── infra/
├── tests/
├── .iupipes.yml
└── README.md
```

---

## Parte 2: Baixar o template da SQS (passo 3 da doc)

1. Na doc, no passo 3, clique em **Baixar Arquivo** (link laranja).
2. Extraia o `.zip` **dentro da pasta do clone** (a da Parte 1). Se o Windows perguntar se quer substituir arquivos, escolha **Substituir**.
3. Abra a pasta no VS Code: **File** → **Open Folder** → `itau-mx3-infra-sqscaptura-sftp`.

---

## Parte 3: Preencher os inventories (passo 3 da doc)

Pasta `infra/inventories/` → `dev`, `hom` e `prod`.

A doc diz: *"Dentro de cada arquivo vai ter o que precisa ser alterado, altere somente o que foi informado."*

Use estes valores onde os arquivos pedirem:

| Se o arquivo pedir | Coloque (dev) |
|---|---|
| Nome da fila / `queue_name` | `mx3-captura-sftp-dev` |
| Sigla | `mx3` (ou `MX3`, se o comentário pedir maiúsculo) |
| Conta / account | `338890946726` |
| E-mails | `CRTRTProdOpsNovosProdutos@correio.itau.com.br` |
| Squad | `Plataforma Offshore` |
| Tempo limite de visibilidade / `visibility_timeout_seconds` | **`5400`** (6× o timeout de 900 s da Parte 0; mínimo aceito: `900`) |

**Tempo limite de visibilidade:** tem que ser **maior ou igual** ao timeout da Lambda (900 s depois da Parte 0), senão o gatilho da Parte 6 é recusado. A AWS recomenda 6× o timeout → `5400`.

> ⚠️ Em `hom` e `prod`, troque o `-dev` do nome por `-hom` / `-prod`. A conta de hom/prod é outra (pegue no `.iupipes.yml` do repositório da Lambda).

> Se aparecer algum campo que você não sabe preencher (ex.: ARN de SNS, KMS), **não chute**: mande um print do arquivo que eu te digo o valor.

---

## Parte 4: `.iupipes.yml` (passo 4 da doc)

Na raiz do repositório da SQS, abra o `.iupipes.yml` e preencha **com os mesmos valores do `.iupipes.yml` do repositório da Lambda** (que já funciona):

- `deploy` → `aws` → `dev` → `account: "338890946726"` (e hom/prod com os números de lá)
- `aws-tech-team-email` e `aws-owner-contact-email`
- bloco `security` → `fortify` (`sigla-app`, `sigla`, `nome-aws`, `produto-aws`)

> Busque com **Ctrl+Shift+F** por `ACCOUNT_ID`, `EMAIL@`, `APP_CODE`, `AWS_APP` e `ACCOUNT_NAME`: todos têm que dar *No results* antes de subir (foi isso que quebrou a primeira pipeline da Lambda).

---

## Parte 5: Subir e conferir a fila (passo 5 da doc)

1. GitHub Desktop → **Current repository**: `itau-mx3-infra-sqscaptura-sftp`.
2. **Current branch** → **New branch** → `feature/sqs-captura` → **Create branch**.
3. **Summary:** `feat: sqs da captura sftp` → **Commit** → **Publish branch**.
4. Abra o PR e acompanhe a pipeline até **dev** ficar verde.

**Conferir no console:**

1. Barra de busca → **SQS** → **Filas**.
2. Clique em `mx3-captura-sftp-dev`.
3. Em **Detalhes**, confira:
   - **ARN:** `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev`
   - **Tempo limite de visibilidade:** `1 hora 30 minutos` (5400 s) — no mínimo 15 min
4. Aba **Assinaturas do SNS**:
   - **Se aparecer uma assinatura** de um tópico da conta `645236067732`: o template já conectou a fila no SNS da Hubble. ✅
   - **Se estiver vazia:** a Hubble precisa inscrever a fila no SNS deles. Mande no RITM8553033 (ou abra outro):
     ```
     Danillo, para a Lambda ser acionada automaticamente, favor inscrever nossa fila SQS
     no SNS de arquivos disponíveis do FTF (dev), filtrando a sigla MX3:
     arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev
     ```

---

## Parte 6: Ligar a fila na Lambda (passo 6 da doc)

**Repositório:** `itau-mx3-app-lambdacaptura-sftp` (o da **Lambda**, não o da SQS).
**Arquivo:** `infra/main.tf`.

Cole **no final do arquivo**, depois do último `}`, **fora** de qualquer `module { }`:

```hcl

###################################
# Gatilho: SQS da captura SFTP -> Lambda
###################################
resource "aws_lambda_event_source_mapping" "sqs_captura_sftp" {
  event_source_arn        = "arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev"
  function_name           = module.lambda.lambda_function_arn
  batch_size              = 1
  function_response_types = ["ReportBatchItemFailures"]
}
```

- `function_name = module.lambda.lambda_function_arn` é exatamente o que a doc pede.
- `batch_size = 1`: uma mensagem (um arquivo) por execução.
- `function_response_types`: faz a fila reprocessar **só** a mensagem que falhou (o código já devolve `batchItemFailures`).

> ⚠️ O ARN acima é **fixo de dev**. Antes de subir para hom/prod, ele precisa virar variável. Quando chegar nessa hora, me mande o `infra/main.tf` e o `infra/variables.tf`.

**Subir:**
1. **Ctrl+S**.
2. GitHub Desktop → repositório da Lambda → **Summary:** `feat: gatilho SQS na lambda de captura` → **Commit** → **Push origin**.
3. Acompanhe a pipeline até o **apply** ficar verde.

**Conferir:** **Lambda** → `mx3-captura-sftp-dev` → **Visão geral da função**: a **SQS** aparece à esquerda como **gatilho**. Aba **Configuração** → **Gatilhos**: estado **Habilitado**.

---

## Parte 7: Testar o gatilho (sem depender da Hubble)

Você manda uma mensagem na fila na mão e confere se a Lambda roda sozinha.

1. **SQS** → `mx3-captura-sftp-dev` → botão **Enviar e receber mensagens**.
2. Em **Corpo da mensagem**, cole:
   ```json
   {"Records": [{"s3": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-gatilho-sqs.txt"}}}]}
   ```
3. Clique em **Enviar mensagem**.
4. Vá em **Lambda** → `mx3-captura-sftp-dev` → aba **Monitorar** → **Visualizar logs do CloudWatch** → stream mais recente.

**Deve aparecer:**

```
[ERROR] mensagem ...: An error occurred (NoSuchKey) when calling the GetObject operation
```

Isso quer dizer: **a SQS acionou a Lambda sozinha** ✅ (o arquivo não existe mesmo).

> ⚠️ **Depois do teste, limpe a fila.** Como o arquivo não existe, a mensagem volta para a fila e a Lambda tenta de novo a cada ciclo. Em **SQS** → `mx3-captura-sftp-dev` → botão **Limpar** → digite `limpar` → **Limpar**.

---

## Parte 8: Teste de ponta a ponta

Com a fila inscrita no SNS da Hubble:

1. Peça à Hubble (ou ao cliente) um **arquivo de teste via SFTP** em dev, na caixa postal da MX3.
2. Confira:
   - **Log da Lambda:** `[INFO] arquivo copiado para s3://mx3-sftp-entrada-dev/MX3/...`
   - **S3** → `mx3-sftp-entrada-dev` → pasta `MX3/` → o arquivo está lá.

---

## Checklist

- [ ] Parte 0: Lambda com 1024 MB e 900 s (confirmado no console)
- [ ] Parte 0B: arquivo real da Hubble copiado para `mx3-sftp-entrada-dev/MX3/`
- [ ] Parte 1: repositório da SQS criado e clonado
- [ ] Parte 2: `.zip` da doc extraído no clone
- [ ] Parte 3: inventories preenchidos (nome `mx3-captura-sftp-dev`, visibilidade ≥ timeout da Lambda)
- [ ] Parte 4: `.iupipes.yml` preenchido (sem `ACCOUNT_ID` / `EMAIL@` sobrando)
- [ ] Parte 5: fila criada em dev; assinatura do SNS conferida (ou pedida à Hubble)
- [ ] Parte 6: `aws_lambda_event_source_mapping` no `main.tf` da Lambda, gatilho **Habilitado**
- [ ] Parte 7: mensagem manual acionou a Lambda (`NoSuchKey` no log) e fila limpa
- [ ] Parte 8: arquivo real chegou no `mx3-sftp-entrada-dev/MX3/`
