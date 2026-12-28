{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "dynamodb:GetItem"
            ],
            "Effect": "Allow",
            "Resource": "*"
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
        },
        {
            "Sid": "AssumeRoleHubble",
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Resource": "arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role"
        },
        {
            "Sid": "BucketEntrada",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:ListBucket",
                "s3:AbortMultipartUpload",
                "s3:ListMultipartUploadParts",
                "s3:ListBucketMultipartUploads"
            ],
            "Resource": [
                "arn:aws:s3:::mx3-sftp-entrada-dev",
                "arn:aws:s3:::mx3-sftp-entrada-dev/*"
            ]
        },
        {
            "Sid": "KmsContaDev",
            "Effect": "Allow",
            "Action": [
                "kms:GenerateDataKey",
                "kms:Decrypt"
            ],
            "Resource": "arn:aws:kms:sa-east-1:<NUMERO_CONTA_DEV>:key/*"
        },
        {
            "Sid": "InvocaTransformadora",
            "Effect": "Allow",
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:sa-east-1:<NUMERO_CONTA_DEV>:function:mx3-transformadora-sftp-dev*"
        },
        {
            "Sid": "ConsumirSqs",
            "Effect": "Allow",
            "Action": [
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage",
                "sqs:GetQueueAttributes",
                "sqs:ChangeMessageVisibility"
            ],
            "Resource": "arn:aws:sqs:sa-east-1:<NUMERO_CONTA_DEV>:mx3-captura-sftp-dev"
        }
    ]
}





# Próximos passos: Lambda de captura em dev

A Lambda `mx3-captura-sftp-dev` já está na AWS (dev). Agora a ordem é:

1. Dar à Lambda as permissões de que ela precisa (policy da role)
2. Subir a policy pela pipeline
3. Pegar o ARN da role da Lambda
4. Testar o acesso à Conta Hubble pelo console
5. Se precisar, abrir o RITM para a Squad Hubble
6. Etapa 2: bucket de entrada + SQS + gatilho
7. Etapa 3: Lambda transformadora

---

## Valores usados neste documento

Mantenha sempre iguais.

| O quê | Valor |
|---|---|
| Repositório | `itau-mx3-app-lambdacaptura-sftp` |
| Lambda de captura | `mx3-captura-sftp-dev` |
| Role da Lambda (criada pelo iamsr) | `role-mx3-captura-sftp-dev-iamsr` |
| Arquivo da policy | `infra/iamsr/policy/policy-lambda-iamsr.json` |
| Conta de dev (curvas/preço) | `<CONTA_DEV>`: os 12 dígitos que você colocou no `.iupipes.yml` |
| Conta Hubble dev | `645236067732` |
| Role na Conta Hubble | `arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role` |
| Bucket da Hubble (recepção) | `b2b-receive-dev`, pasta `MX3/` |
| Bucket de entrada (nosso) | `mx3-sftp-entrada-dev` |
| Lambda transformadora | `mx3-transformadora-sftp-dev` |
| SQS (nossa) | `mx3-captura-sftp-dev` |

---

## Passo 1: Ajustar a policy da Lambda

**Arquivo:** `infra/iamsr/policy/policy-lambda-iamsr.json`

O `module "iamsr_module"` do `infra/main.tf` cria a role `role-mx3-captura-sftp-dev-iamsr` usando esse JSON. Ele ainda está com o conteúdo do template, então a Lambda **não tem** permissão para assumir a role da Hubble, gravar no bucket de entrada, chamar a transformadora nem ler a SQS.

> ⚠️ **Não apague o que já está no arquivo.** A Lambda roda dentro da VPC e pode depender de permissões que o template já colocou ali. O `cw_policy_injector` também mexe nesse JSON durante a pipeline. Os blocos abaixo são **acrescentados** aos que já existem.

### 1.1 Blocos a acrescentar

Troque `<CONTA_DEV>` pelos 12 dígitos da conta de dev (o mesmo número do `.iupipes.yml`).

```json
{
    "Sid": "AssumeRoleHubble",
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role"
},
{
    "Sid": "BucketEntrada",
    "Effect": "Allow",
    "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts",
        "s3:ListBucketMultipartUploads"
    ],
    "Resource": [
        "arn:aws:s3:::mx3-sftp-entrada-dev",
        "arn:aws:s3:::mx3-sftp-entrada-dev/*"
    ]
},
{
    "Sid": "KmsContaDev",
    "Effect": "Allow",
    "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
    ],
    "Resource": "arn:aws:kms:sa-east-1:<CONTA_DEV>:key/*"
},
{
    "Sid": "InvocaTransformadora",
    "Effect": "Allow",
    "Action": "lambda:InvokeFunction",
    "Resource": "arn:aws:lambda:sa-east-1:<CONTA_DEV>:function:mx3-transformadora-sftp-dev*"
},
{
    "Sid": "ConsumirSqs",
    "Effect": "Allow",
    "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
    ],
    "Resource": "arn:aws:sqs:sa-east-1:<CONTA_DEV>:mx3-captura-sftp-dev"
}
```

> O `*` no fim do ARN da transformadora cobre também o alias (ex.: `:dev`) que o CodeDeploy cria.
> O bucket de entrada e a SQS ainda não existem. Não tem problema: a policy pode apontar para recursos que serão criados depois.

### 1.2 Como encaixar no arquivo

1. Abra `infra/iamsr/policy/policy-lambda-iamsr.json`.
2. Ache a lista `"Statement": [ ... ]`.
3. Vá até o **último bloco** `{ ... }` da lista (o que fica logo antes do `]`).
4. Logo depois do `}` desse último bloco, digite uma **vírgula** `,` e cole os 5 blocos do item 1.1.
5. O fim do arquivo tem que ficar assim:
   ```json
           ...último bloco que já existia...
       },
       {
           "Sid": "AssumeRoleHubble",
           ...
       },
       ...
       {
           "Sid": "ConsumirSqs",
           ...
       }
     ]
   }
   ```
6. **Ctrl+S**. Se o VS Code sublinhar algo em vermelho, é vírgula sobrando ou faltando.

> Se o arquivo já tiver algum bloco com `"Sid"` igual a um destes (ex.: `"Logs"`), não tem problema. Só não repita o **mesmo** `Sid` duas vezes: troque o nome do novo (ex.: `"AssumeRoleHubble2"`).

> **Prefere não mexer à mão?** Mande o conteúdo atual do arquivo (print ou texto) que eu devolvo o JSON inteiro já mesclado, pronto para colar.

---

## Passo 2: Subir a policy (GitHub Desktop)

1. GitHub Desktop → **Current branch**: `feature/lambda-captura` (ou a branch em que você estiver trabalhando).
2. Aba **Changes**: deve aparecer só o `policy-lambda-iamsr.json`.
3. **Summary**: `feat: permissoes da lambda de captura (hubble, s3, lambda, sqs)`
4. **Commit to ...** → **Push origin**.
5. Acompanhe a pipeline no PR até o **apply** terminar verde.

---

## Passo 3: Pegar o ARN da role da Lambda

Você vai usar esse ARN no RITM da Hubble (Passo 5).

1. Console AWS (conta de dev) → barra de busca → **IAM** → **IAM**.
2. Menu da esquerda → **Funções**.
3. No campo de busca, digite `role-mx3-captura-sftp-dev-iamsr` e clique no nome.
4. No bloco **Resumo**, ao lado de **ARN**, clique no ícone de copiar.
5. Ele deve ter este formato (pode ter um `iamsr/` no meio, que é o *path* da role):
   ```
   arn:aws:iam::<CONTA_DEV>:role/iamsr/role-mx3-captura-sftp-dev-iamsr
   ```
6. Ainda nessa tela, aba **Permissões**: confira se aparece a policy `policy-mx3-captura-sftp-dev-iamsr` e, dentro dela, os blocos do Passo 1 (`AssumeRoleHubble`, `BucketEntrada` etc.).

---

## Passo 4: Testar o acesso à Conta Hubble

### 4.1 Criar o evento de teste

1. Console → barra de busca → **Lambda** → **Funções** → clique em `mx3-captura-sftp-dev`.
2. Aba **Testar**.
3. Marque **Criar novo evento**.
4. **Nome do evento:** `teste-acesso-hubble`
5. No **JSON do evento**, apague tudo e cole:
   ```json
   {
     "Records": [
       {
         "messageId": "teste-acesso-hubble",
         "body": "{\"Records\": [{\"s3\": {\"bucket\": {\"name\": \"b2b-receive-dev\"}, \"object\": {\"key\": \"MX3/teste-inexistente.txt\"}}}]}"
       }
     ]
   }
   ```
6. **Salvar** → **Testar**.

### 4.2 Ler o resultado

Para ver o log completo: aba **Monitorar** → **Visualizar logs do CloudWatch** → stream mais recente.

| O que aparece | O que significa | Próximo passo |
|---|---|---|
| **Resultado da execução: falha** · `An error occurred (AccessDenied) when calling the AssumeRole operation: ... is not authorized to perform: sts:AssumeRole on resource: arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role` | A role da Hubble **não existe** para a MX3 **ou não confia** na role da sua Lambda (a sua policy já está certa, porque o Passo 1 foi feito) | **Passo 5** (RITM para a Hubble) |
| **Resultado da execução: êxito** · retorno `{"batchItemFailures": [{"itemIdentifier": "teste-acesso-hubble"}]}` · no log: `[ERROR] mensagem teste-acesso-hubble: An error occurred (NoSuchKey)` **ou** `(AccessDenied) when calling the GetObject operation` | ✅ **O AssumeRole funcionou.** A Lambda entrou na Conta Hubble e só não achou o arquivo de teste, que não existe mesmo | Não precisa pedir a role. Vá para o **Passo 6** (e peça à Hubble só a inscrição da SQS no SNS) |
| **Task timed out after ...** ou `Connect timeout on endpoint URL: https://sts...` | A Lambda está na VPC (subnets EKS-ECS) e **não tem saída** para o STS/S3 (sem NAT ou VPC endpoint) | Levantar no grupo com o time de rede: "a Lambda mx3-captura-sftp-dev nas subnets PRIVATESUBNET-EKS-ECS não alcança sts.sa-east-1.amazonaws.com / s3" |
| `KeyError: 'HUBBLE_ROLE_ARN'` (ou outra variável) | Variável de ambiente não chegou na Lambda | Lambda → **Configuração** → **Variáveis de ambiente**: confira se as 6 do `terraform.tfvars` estão lá |

---

## Passo 5: (Se precisar) Pedir a role à Squad Hubble

| Ambiente | Canal |
|---|---|
| dev / hom | **RITM no ServiceNow** para a Squad Hubble |
| prod | **GMUD** aberta diretamente para o time de **Cloudsec** |

**Texto sugerido para o RITM (dev)**, com o ARN copiado no Passo 3:

```
Solicito a criação (ou atualização da relação de confiança) da role cross-account
do File Transfer Financial (FTF) para a sigla MX3, no ambiente de DESENVOLVIMENTO
(Conta Hubble 645236067732).

- Nome da role: sfg-connect-direct-MX3-x-account-role
- ARN da role da nossa Lambda (relação de confiança):
  <COLE AQUI O ARN DO PASSO 3>
- Fluxo: RECEPÇÃO (cliente envia via SFTP -> b2b-receive-dev/MX3/)

Também solicitamos a inscrição da nossa fila SQS no SNS de arquivos disponíveis
do FTF, para que a Lambda seja acionada automaticamente:
- ARN da SQS: arn:aws:sqs:sa-east-1:<CONTA_DEV>:mx3-captura-sftp-dev
  (a fila será criada na Etapa 2; envio o ARN neste chamado assim que estiver pronta)
```

Depois de abrir, **acompanhe**: no dia seguinte, pergunte no chamado ou no Teams se já foi feito. Se travar, avise o Jorge ou o Nacho no grupo.

Quando a Hubble confirmar, **repita o Passo 4**. O resultado esperado é a linha ✅ da tabela.

---

## Passo 6: Etapa 2 (bucket de entrada + SQS + gatilho)

### 6.1 Bucket de entrada

Criar `mx3-sftp-entrada-dev` na conta de dev, **via pipeline** (padrão do banco: pelo produto de S3 do IU Pipes, igual ao que o time usa nos outros buckets). Pergunte ao seu colega qual template de S3 foi usado em curvas e siga o mesmo.

Conferir depois: Console → **S3** → **Buckets** → `mx3-sftp-entrada-dev` aparece em **América do Sul (São Paulo) sa-east-1**.

### 6.2 SQS (IU Pipes 2.0)

Pela doc da Hubble ("Criação do SQS – Opcional"):

1. Criar o repositório da SQS pelo IU Pipes 2.0 (passos 1 e 2 da doc).
2. Baixar o `.zip` da doc e extrair dentro do clone.
3. Em `infra/inventories/dev`, `hom` e `prod`, preencher o que a doc pede, com o nome da fila `mx3-captura-sftp-dev`.
4. No `.iupipes.yml`, preencher os dados da conta (mesmos valores do repositório da Lambda).
5. Subir a pipeline.
6. Console → **SQS** → **Filas** → `mx3-captura-sftp-dev` → copiar o **ARN** e mandar para a Hubble (no RITM do Passo 5).

> ⚠️ **Tempo limite de visibilidade** da fila **≥ 900 s** (timeout da Lambda de captura). Se for menor, a AWS recusa o gatilho do passo 6.3.

### 6.3 Ligar a SQS na Lambda

**Arquivo:** `infra/main.tf` (repositório da Lambda), **no final do arquivo, fora** de qualquer `module { }`:

```hcl
resource "aws_lambda_event_source_mapping" "sqs_captura_sftp" {
  event_source_arn        = "arn:aws:sqs:sa-east-1:<CONTA_DEV>:mx3-captura-sftp-dev"
  function_name           = module.lambda.lambda_function_arn
  batch_size              = 1
  function_response_types = ["ReportBatchItemFailures"]
}
```

> Esse bloco tem o ARN de **dev** fixo. Antes de subir para hom/prod, ele precisa virar variável. Quando chegar nessa hora, me mande o `infra/main.tf` e o `infra/variables.tf` que eu devolvo os dois prontos.

Subir: GitHub Desktop → Summary `feat: gatilho SQS na lambda de captura` → **Commit** → **Push origin**.

Conferir: Lambda → `mx3-captura-sftp-dev` → **Visão geral da função**: a **SQS** aparece como gatilho, **Habilitado**.

---

## Passo 7: Etapa 3 (Lambda transformadora)

Novo repositório pelo IU Pipes, no mesmo padrão deste:

- Nome sugerido: `itau-mx3-app-lambdatransformadora-sftp`
- `function_name`: `mx3-transformadora-sftp-dev`
- Mesmos ajustes que fizemos aqui: `.iupipes.yml` (contas, e-mails, fortify), `terraform.tfvars` (datadog com `api_key` no formato `org-itau-dev-...`, `disable_cloudwatch_logs = false`, `custom_subnet_ids` com as subnets EKS-ECS) e a linha `custom_subnet_ids = var.custom_subnet_ids` no `module "lambda"` do `main.tf`.
- Código: o `lambda_function.py` da transformadora está no `README_recepcao_sftp.md` (Passo 7).
- Pendência antes de começar: **confirmar se o FS é EFS ou FSx**.

---

## Checklist rápido

- [ ] Passo 1: blocos acrescentados no `policy-lambda-iamsr.json`
- [ ] Passo 2: pipeline verde
- [ ] Passo 3: ARN da role copiado
- [ ] Passo 4: teste feito, resultado anotado
- [ ] Passo 5: RITM aberto (se deu AccessDenied no AssumeRole)
- [ ] Passo 6: bucket de entrada + SQS + gatilho
- [ ] Passo 7: transformadora
