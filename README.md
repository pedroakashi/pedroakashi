# Ligar a fila SQS na Lambda de captura (dev)

**Onde estamos:** a fila `mx3-captura-sftp-dev` já foi criada pela esteira, com a chave KMS e a inscrição no SNS da Hubble.
**O que falta:** fazer a fila **acionar a Lambda sozinha** (o gatilho) e testar.

```
Cliente → SFTP → SFG (Hubble) → b2b-receive-dev/MX3/
                                    │
                                    ▼  SNS da Hubble (sfg_eventbridge)
                          SQS mx3-captura-sftp-dev        ✅ criada
                                    │
                                    ▼  gatilho (este documento)  ⏳
                          Lambda mx3-captura-sftp-dev     ✅ em dev
                                    │
                                    ▼
                          S3 mx3-sftp-entrada-dev/MX3/    ✅ criado
```

## Valores usados (mantenha iguais)

| O quê | Valor |
|---|---|
| Conta dev | `338890946726` (Tesourariamurex) |
| Fila | `mx3-captura-sftp-dev` |
| ARN da fila | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` |
| Tópico SNS da Hubble | `arn:aws:sns:sa-east-1:645236067732:sfg_eventbridge` |
| Lambda | `mx3-captura-sftp-dev` |
| Repositório da Lambda | `itau-mx3-app-lambdacaptura-sftp` |
| Bucket de entrada | `mx3-sftp-entrada-dev` |

---

## Passo 1: Conferir a fila (antes de mexer na Lambda)

**Por quê:** se a fila estiver com a política ou a assinatura erradas, a Lambda até liga, mas nunca recebe aviso de arquivo novo.

1. Console AWS → barra de busca → **SQS** → **Filas** → clique em `mx3-captura-sftp-dev`.
2. Em **Detalhes**, confira:

   | Campo | Esperado |
   |---|---|
   | **ARN** | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` |
   | **Criptografia** | Chave do AWS Key Management Service (SSE-KMS) |

3. Aba **Políticas de filas** → role a caixa **Política de acesso** até o fim.
   Os **dois** `"Resource"` têm que terminar em `:mx3-captura-sftp-dev`.
   Se algum terminar em `:sfgalertaproduto`, **pare** e me avise: o SNS não vai conseguir entregar mensagens.
4. Aba **Assinaturas do SNS**: tem que aparecer
   `arn:aws:sns:sa-east-1:645236067732:sfg_eventbridge` com status **Confirmado**.
   Se estiver vazia ou **Pendente**, me mande um print antes de seguir.

---

## Passo 2: Apagar o gatilho criado pelo console (se ainda existir)

**Por quê:** o gatilho agora vai ser criado pela esteira (Terraform). Se já existir um igual criado à mão, a esteira falha com `ResourceConflictException`.

1. Console → **Lambda** → **Funções** → `mx3-captura-sftp-dev`.
2. Aba **Configuração** → menu da esquerda **Gatilhos**.
3. Se aparecer alguma **SQS** na lista: marque a caixinha → **Excluir** → confirme.
4. A lista tem que ficar **vazia**.

---

## Passo 3: Acrescentar o gatilho no Terraform da Lambda

**Por quê:** é o passo 6 da doc da Hubble. O recurso `aws_lambda_event_source_mapping` liga a fila à Lambda: cada mensagem nova na fila executa a Lambda.

1. Abra o repositório **da Lambda** no VS Code (`itau-mx3-app-lambdacaptura-sftp`). Confira no topo do VS Code que é esse repositório, e **não** o da SQS.
2. Abra `infra/main.tf`.
3. Aperte **Ctrl+End** (vai para a última linha) → **Enter** duas vezes.
4. Cole, **depois do último `}`** do arquivo (fora de qualquer `module { }`):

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

5. **Ctrl+S** (a bolinha branca da aba tem que virar **X**).

**O que cada linha faz:**

| Linha | Para quê |
|---|---|
| `event_source_arn` | Qual fila aciona a Lambda (a que a esteira acabou de criar) |
| `function_name` | Qual Lambda é acionada (vem do módulo que já cria a Lambda, igual à doc) |
| `batch_size = 1` | A Lambda processa **um arquivo por execução** |
| `function_response_types` | Se der erro, **só a mensagem que falhou** volta para a fila (o código já devolve `batchItemFailures`) |

> Não precisa mexer na policy da Lambda: ela já tem o bloco `ConsumirSqs` para essa fila e `kms:Decrypt` em `key/*` da conta (para ler a fila criptografada).

---

## Passo 4: Subir pela esteira

1. GitHub Desktop → **Current repository:** `itau-mx3-app-lambdacaptura-sftp`.
2. **Current branch:** a branch de trabalho (`feature/lambda-captura`, ou crie uma nova: **New branch** → `feature/gatilho-sqs`).
3. Aba **Changes**: deve aparecer **só** `infra/main.tf`.
4. **Summary:**
   ```
   feat: gatilho sqs via terraform
   ```
5. **Commit** → **Push origin** (ou **Publish branch**, se for branch nova).
6. **Create Pull Request** → base `develop` → **Create pull request** → aprovação → **Merge pull request**.
7. Aba **Actions** → acompanhe a esteira até o **Terraform Apply** ficar verde.
   - No **Plan** deve aparecer `Plan: 1 to add` (o `aws_lambda_event_source_mapping.sqs_captura_sftp`).

**Se der erro:**

| Mensagem | Causa | O que fazer |
|---|---|---|
| `ResourceConflictException ... already exists` | O gatilho do console ainda existe | Passo 2 e **Re-run failed jobs** |
| `... does not have permissions to call ReceiveMessage on SQS` | Policy da Lambda sem o bloco `ConsumirSqs` | Me mande o `infra/iamsr/policy/policy-lambda-iamsr.json` atual |
| `KMS ... AccessDenied` | Policy da Lambda sem `kms:Decrypt` | Idem |
| `Queue visibility timeout ... is less than Function timeout` | Visibilidade da fila menor que 15 min | Me avise: ajusto no repositório da SQS |
| `Reference to undeclared module "lambda"` | O módulo da Lambda tem outro nome no `main.tf` | Veja o nome em `module "XXXX" {` e troque `module.lambda` por `module.XXXX` |

---

## Passo 5: Conferir o gatilho

1. **Lambda** → `mx3-captura-sftp-dev` → **Visão geral da função**: a **SQS** aparece à esquerda como gatilho.
2. **Configuração** → **Gatilhos**: estado **Enabled / Habilitado**, lote **1**.
3. Também dá para ver pela fila: **SQS** → `mx3-captura-sftp-dev` → aba **Triggers do Lambda** → a Lambda aparece **Habilitada**.

---

## Passo 6: Testar (sem precisar de arquivo real)

**Por quê:** em dev a pasta da Hubble está vazia (o cliente ainda não enviou nada). Mandando uma mensagem na mão, dá para provar que a fila aciona a Lambda.

1. **SQS** → `mx3-captura-sftp-dev` → **Enviar e receber mensagens**.
2. Em **Corpo da mensagem**, cole:
   ```json
   {"Records": [{"s3": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-gatilho-sqs.txt"}}}]}
   ```
3. **Enviar mensagem**.
4. **CloudWatch** → menu **Logs** → **Logs Insights**:
   - **Classe de log:** `Essentials (Formerly Infrequent Access)`
   - **Grupo de logs:** `/aws/lambda/mx3-captura-sftp-dev`
   - **Período:** `1h`
   - Consulta:
     ```
     fields @timestamp, @message
     | sort @timestamp desc
     | limit 50
     ```
   - **Executar consulta**.
5. **Esperado:**
   ```
   [ERROR] mensagem ...: An error occurred (NoSuchKey) when calling the GetObject operation: The specified key does not exist.
   ```
   O `messageId` é um código aleatório (gerado pela SQS), e não `teste-acesso-hubble`: isso prova que **foi a fila que acionou a Lambda** ✅. O `NoSuchKey` é esperado, porque o arquivo de teste não existe.
6. **Limpe a fila** (senão a mensagem volta e a Lambda tenta de novo a cada ciclo):
   **SQS** → `mx3-captura-sftp-dev` → **Limpar** → digite `limpar` → **Limpar**.

---

## Passo 7: Teste de ponta a ponta (quando chegar arquivo real)

Quando o cliente (ou a Hubble) mandar o primeiro arquivo via SFTP em dev:

1. **Logs Insights** da Lambda deve mostrar:
   ```
   [INFO] recebendo arquivo 'MX3/...' modificado em ... (N bytes)
   [INFO] arquivo copiado para s3://mx3-sftp-entrada-dev/MX3/...
   [INFO] TRANSFORMADORA_FUNCTION vazia - transformadora nao chamada (fase 1)
   ```
2. **S3** → `mx3-sftp-entrada-dev` → pasta `MX3/` → o arquivo está lá.

| Se aparecer no log | O que significa |
|---|---|
| `Formato de mensagem não reconhecido: {...}` | O formato da mensagem do SNS da Hubble é outro. Me mande o JSON que aparece junto e eu ajusto o código |
| `bucket inesperado` ou `key fora da pasta da sigla` | A pasta no bucket é `mx3/` (minúsculo) ou o bucket tem outro nome. Me mande a linha do log |
| Nada no log, mas o arquivo chegou no SFG | O aviso não chegou na fila: confira a assinatura do SNS (Passo 1.4) |

---

## Depois de dev (para não esquecer)

- O ARN da fila no gatilho está **fixo de dev**. Antes de promover a Lambda para hom/prod, ele precisa virar variável (um valor por ambiente).
- No repositório da SQS, os `tfvars` de **hom** e **prod** ainda estão como vieram do zip: precisam das mesmas trocas do de dev (alias, e-mails, `sqsname`, `account_id`, `tech_team_email`).
- O **bucket** `mx3-sftp-entrada-dev` foi criado pelo console e vai precisar virar IaC (pipeline) para hom/prod.

---

## Checklist

- [ ] Passo 1: fila conferida (ARN, SSE-KMS, `Resource` certo, SNS **Confirmado**)
- [ ] Passo 2: gatilho do console apagado
- [ ] Passo 3: bloco colado no final do `infra/main.tf` da Lambda
- [ ] Passo 4: PR, merge e esteira verde (`1 to add`)
- [ ] Passo 5: gatilho **Habilitado**
- [ ] Passo 6: teste com `NoSuchKey` + fila limpa
- [ ] Passo 7: primeiro arquivo real em `mx3-sftp-entrada-dev/MX3/`
