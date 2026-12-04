# Infra do fluxo de curvas — SQS e DynamoDB

Definição da fila (com DLQ) e da tabela de controle do fluxo de curvas IM8 → Murex Uruguai, para subir pela esteira / repositório de infra. As duas Lambdas (`obterdadoscurva` e `gravardadosmurex`) já usam esses recursos: a captura publica na fila (`FILA_CURVAS_URL`) e as duas gravam o status na tabela (`TABLE_NAME`).

Estrutura das pastas:

```
sqs/
  fila_curvas_cloudformation.yaml
  iam_policy_captura_sqs.json
  iam_policy_gravacao_sqs.json
  mensagem_teste_console.json
dynamodb/
  tabela_curvas_cloudformation.yaml
  create_table_dev.json
  iam_policy_captura.json
  iam_policy_gravacao.json
  exemplo_item.json
```

## SQS — fila de curvas (`murex-curves-queue-{ambiente}`)


Fila que liga a Lambda de captura (`obterdadoscurva`) à Lambda de gravação (`gravardadosmurex`), com DLQ, conforme o Guia de Implementação v1.0 (passos 8 e 9). As duas Lambdas já estão prontas para ela: a captura publica (`FILA_CURVAS_URL`) e a gravação consome pelo gatilho SQS e devolve `batchItemFailures`.

> Não criar pelo console da AWS para uso oficial (recurso criado à mão é apagado). Para subir pela esteira / repositório de infra, usar os arquivos desta pasta. Se as curvas forem usar a **SQS do Uruguai** que já existe (a do fluxo de preços), não é preciso criar esta fila: basta usar a URL dela em `FILA_CURVAS_URL`. A gravação ignora mensagens que não sejam de curva (campo `tipo`).

### Arquivos

| Arquivo | Para quê |
|---|---|
| `fila_curvas_cloudformation.yaml` | Fila principal + DLQ e, opcionalmente, o gatilho fila → Lambda de gravação. Validado com `cfn-lint` e testado em AWS simulada com as duas Lambdas |
| `iam_policy_captura_sqs.json` | Permissão da role da captura: `sqs:SendMessage` |
| `iam_policy_gravacao_sqs.json` | Permissões da role da gravação: `ReceiveMessage`, `DeleteMessage`, `GetQueueAttributes`, `ChangeMessageVisibility` |
| `mensagem_teste_console.json` | Mensagem de curva (ITLUP) para colar no console da SQS e testar à mão |

### Configuração

| Item | Valor | Por quê |
|---|---|---|
| Fila | `murex-curves-queue-dev` (Standard) | Uma mensagem por curva capturada |
| DLQ | `murex-curves-queue-dev-dlq` (retenção 14 dias) | Mensagens que falharam 3 vezes, para análise |
| Redrive | `maxReceiveCount = 3` | 3 tentativas antes da DLQ |
| Visibility timeout | 600 s | ≥ 6 × o timeout da Lambda de gravação (100 s), recomendação da AWS |
| Retenção | 4 dias | Margem para reprocessar após falha de infra |
| Long polling | 20 s | Menos chamadas vazias |
| Criptografia | SSE-SQS (ou KMS do time pelo parâmetro `KmsKeyArn`) | Padrão de segurança |
| Gatilho | batch 10, janela 5 s, **ReportBatchItemFailures** | Só a mensagem com erro volta para a fila |

Parâmetro `LambdaGravacaoArn`: ARN (ou do alias `v1`) da `gravardadosmurex`. Vazio = cria só a fila e a DLQ; o gatilho pode vir do plugin da Lambda no StackSpot.

**FIFO (opcional):** se o time preferir fila FIFO, a captura já envia `MessageGroupId` (por curva) e `MessageDeduplicationId` (pela chave do registro) quando a URL termina em `.fifo`.

### Mensagem publicada pela captura

```json
{"tipo": "CURVA", "correlation_id": "...", "pk": "CURVE#6475#20261126", "sk": "EVENT#2026-11-26T18:05:00Z",
 "curva": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01"}}
```
Atributos: `tipo`, `correlationId`, `codigoCurva`. Sem DynamoDB (`TABLE_NAME` vazio), a mensagem leva a curva e os pilares completos.

### Teste (AWS simulada, com os templates do DynamoDB e da SQS)

| Etapa | Resultado |
|---|---|
| Captura de CUD, CUI, ITLUP + 1 fora do escopo | 3 mensagens na fila (`9999` ignorada) |
| Gravação, 1ª entrega | ITLUP entregue (XML); CUD e CUI com erro (generator pendente) → voltam para a fila |
| 2ª e 3ª entregas | CUD e CUI falham de novo |
| Depois de 3 tentativas | CUD e CUI na **DLQ** |
| DynamoDB | ITLUP `DELIVERED`; CUD e CUI `ERROR` com `lastError` e `attempts` |

### Como testar a SQS em dev (antes do deploy)

Enquanto as Lambdas não sobem pela esteira, dá para testar a fila de verdade de dois jeitos. Avisar o Well antes de criar algo pelo console (recurso manual é apagado).

#### 0. Ter uma fila
- **Fila do Uruguai (já existe):** pedir a URL ao Well e usar ela. Não precisa criar nada; a gravação ignora mensagens que não sejam `tipo: CURVA`. Cuidado: se ela já tiver um gatilho ligado a outra Lambda, essa Lambda vai consumir a mensagem antes do teste.
- **Fila de teste pelo console:** SQS > Criar fila > Padrão > `murex-curves-queue-dev-dlq` (retenção 14 dias). Depois outra: `murex-curves-queue-dev`, visibilidade 600 s, retenção 4 dias, tempo de espera de recebimento 20 s, criptografia SSE-SQS, e em **Fila de mensagens mortas**: habilitar, escolher a `-dlq`, máximo de recebimentos **3**. Copiar a **URL** da fila principal.

#### 1. Teste só pelo console (sem código)
1. Fila `murex-curves-queue-dev` > **Enviar e receber mensagens**.
2. Corpo: colar o conteúdo de `mensagem_teste_console.json` (ITLUP completa). Atributo opcional: `tipo` = `CURVA` (String). **Enviar mensagem**.
3. **Pesquisar mensagens** > abrir a mensagem e conferir corpo e atributos. Isso prova o formato que a Lambda de gravação vai receber.
4. Para ver a DLQ: pesquisar a mesma mensagem 3 vezes sem apagar (cada pesquisa conta um recebimento; esperar a visibilidade entre elas). Na 4ª ela aparece na `-dlq`.

#### 2. Teste com as Lambdas (VS Code, na VDI): `obterdadoscurva/teste_sqs.py`
Faz o caminho completo: **captura publica → fila → gravação consome → XML**, usando o código das duas Lambdas.

1. `pip install boto3` (na pasta `obterdadoscurva`).
2. Credenciais temporárias da AWS no terminal: portal de acesso da AWS > conta de dev > **Chaves de acesso** > aba **PowerShell** > copiar e colar no terminal do VS Code. Valem algumas horas. **Não salvar em arquivo nem mandar em chat.**
3. Gerar as mensagens: `python teste_real.py` e, nas curvas, `BRL_BRm0` (a única com pontos em DEV hoje) ou `6475,BRL_BRm0`. Gera `respostas_reais/mensagens_sqs_real.json`. Sem acesso à API, `python teste_local.py` gera `mensagens_sqs.json` simulado, que também serve.
4. `python teste_sqs.py` > colar a URL da fila > Enter no arquivo de mensagens.
5. Se alguma der erro, responder `s` para repetir até ela cair na DLQ (sem esperar os 600 s).

Saída esperada (teste em AWS simulada):
```
Credencial AWS OK: conta 338890946726
Fila OK: visibilidade 600 s, DLQ: murex-curves-queue-dev-dlq
[1] 2 mensagem(ns) publicada(s) na fila pelo sqs_service.py
[2] 2 mensagem(ns) lida(s) da fila
    id 20734e43...  tentativa 1  atributos {'tipo': 'CURVA', 'correlationId': '...', 'codigoCurva': '6475'}
[3] Lambda de gravação: 2 ok, 0 com erro
    6475                  ENTREGUE      ...\gravardadosmurex\saida\ITLUP_KLm0_RM01_20261202_v1_...xml
    teste-BRL_BRm0        ENTREGUE      ...\gravardadosmurex\saida\BRL_BRm0_20261202_v1_...xml
[4] 2 mensagem(ns) apagada(s) da fila; 0 continua(m) na fila para nova tentativa
Fila principal: 0 disponível(is), 0 aguardando nova tentativa (invisível)
DLQ murex-curves-queue-dev-dlq: 0 mensagem(ns)
```

Erros comuns:
| Mensagem | Causa |
|---|---|
| `Sem credencial AWS válida` | chaves não coladas no terminal, ou expiraram (colar de novo) |
| `AccessDenied` ao acessar a fila | o perfil do portal não tem permissão de SQS nessa fila: pedir ao Well |
| `Nenhuma mensagem voltou` | outra Lambda (gatilho) consumiu a mensagem, ou URL de outra fila |
| `sem configuração Murex` | curva sem currency/generator em `curvas_murex.json` (com `teste_real`, o teste usa a config provisória `curvas_murex_teste.json`) |

Também testado: a mesma mensagem entregue duas vezes (a SQS pode repetir) gera o **mesmo** arquivo, sem duplicar; mensagem com erro volta 3 vezes e vai para a DLQ.

### Variáveis nas Lambdas

- Captura: `FILA_CURVAS_URL` = saída `FilaCurvasUrl` do template (ex.: `https://sqs.sa-east-1.amazonaws.com/<conta>/murex-curves-queue-dev`).
- Gravação: nenhuma; ela recebe pelo gatilho.

## DynamoDB — tabela de captura (`murex-curves-capture-{ambiente}`)


Estrutura da tabela de controle do fluxo de curvas IM8 → Murex Uruguai, conforme o **Guia de Implementação v1.0, seção 7 (Persistência no DynamoDB)**. As duas Lambdas (`obterdadoscurva` e `gravardadosmurex`) já leem e gravam nela pelo `controle_service.py`: basta a tabela existir e a variável `TABLE_NAME` ser preenchida.

> Não criar pelo console da AWS (recurso criado à mão é apagado). A tabela deve subir pela esteira / repositório de infra do time. Os arquivos desta pasta são a definição para isso.

### Arquivos

| Arquivo | Para quê |
|---|---|
| `tabela_curvas_cloudformation.yaml` | Definição da tabela em CloudFormation (parâmetros: ambiente, chave KMS, TTL). Validado com `cfn-lint` e aplicado em AWS simulada com as Lambdas rodando contra ela |
| `create_table_dev.json` | Mesma tabela no formato do `aws dynamodb create-table --cli-input-json` (referência, caso o time use outra ferramenta) |
| `iam_policy_captura.json` | Permissões da role da Lambda de captura (`GetItem`, `UpdateItem`, `Query`) |
| `iam_policy_gravacao.json` | Permissões da role da Lambda de gravação (`GetItem`, `UpdateItem`) |
| `exemplo_item.json` | Um registro real gerado pelo fluxo (ITLUP entregue) |

### Estrutura

| Item | Valor |
|---|---|
| Nome | `murex-curves-capture-dev` / `-hom` / `-prod` |
| Partition key | `PK` (String) = `CURVE#<curveCode>#<executionDate>`, ex.: `CURVE#6475#20261202` |
| Sort key | `SK` (String) = `EVENT#<data_inclusao do evento>`, ex.: `EVENT#2026-12-02T18:05:00Z` |
| Capacidade | on-demand (`PAY_PER_REQUEST`): poucas curvas por dia, volume irregular |
| Criptografia | KMS (chave do time via parâmetro `KmsKeyArn`, ou a gerenciada pela AWS) |
| Backup | Point-in-time recovery ligado |
| TTL | atributo `ttl`, **desligado** (guia: "somente para dados transitórios, se aprovada") |
| Exclusão | `DeletionPolicy: Retain` (o histórico não some se o stack for removido) |

Um item por **curva + data + evento**: se o IM8 republicar a curva no mesmo dia, entra um item novo (outro `SK`), e o `payloadHash` diz se o conteúdo mudou.

### Atributos gravados pelas Lambdas

| Atributo | Quem grava | Conteúdo |
|---|---|---|
| `curveCode`, `curveName`, `executionDate`, `sourceEvent` | captura (`RECEIVED`) | identificação e evento normalizado do Kafka |
| `curveType`, `conventionPrazo` | captura (`CAPTURED`) | do `cadastrocurvas` (ex.: `BASE`, `DC - 360`) |
| `rawPayload`, `payloadHash` | captura (`CAPTURED`) | JSON bruto da API de pontos e SHA-256 dele |
| `pillars`, `totalPoints`, `totalPillars` | captura (`CAPTURED`) | vértices normalizados (vencimento, dias, PU, fator) |
| `templateVersion`, `templateSource`, `deliveredFile`, `deliveredFileHash`, `deliveredBytes` | gravação (`DELIVERED`) | rastreio do XML entregue |
| `duplicateOf` | captura (`DUPLICATE`) | `SK` da versão idêntica já entregue |
| `status`, `correlationId`, `attempts`, `lastError`, `createdAt`, `updatedAt` | as duas | operação e suporte |

Status: `RECEIVED → CAPTURING → CAPTURED → QUEUED → TRANSFORMING → DELIVERED`, ou `ERROR` (+ `DUPLICATE`).

### Pendências (com o Well)

1. Onde a tabela entra: no repositório de infra do time ou num plugin do StackSpot (se o time tiver um padrão para DynamoDB, adaptar este template a ele).
2. Chave KMS do time (`KmsKeyArn`) e tags obrigatórias.
3. `<ACCOUNT_ID>` e `<AMBIENTE>` nas policies (dev: conta `338890946726`).
4. Depois de criada: `TABLE_NAME=murex-curves-capture-dev` nas duas Lambdas.

## Arquivos

### `sqs/fila_curvas_cloudformation.yaml`

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: >
  SQS de curvas IM8 -> Murex Uruguai (Guia de Implementacao v1.0, passos 8 e 9): fila principal + DLQ e,
  opcionalmente, o gatilho (event source mapping) da fila para a Lambda de gravacao.

Parameters:
  Ambiente:
    Type: String
    AllowedValues: [dev, hom, prod]
    Default: dev
  LambdaGravacaoArn:
    Type: String
    Default: ""
    Description: ARN (ou ARN do alias v1) da Lambda gravardadosmurex. Vazio = nao cria o gatilho.
  KmsKeyArn:
    Type: String
    Default: ""
    Description: ARN da chave KMS do time. Vazio = criptografia gerenciada pelo SQS (SSE-SQS).
  MaxTentativas:
    Type: Number
    Default: 3
    Description: Tentativas antes de a mensagem ir para a DLQ.

Conditions:
  CriaGatilho: !Not [!Equals [!Ref LambdaGravacaoArn, ""]]
  UsaKmsDoTime: !Not [!Equals [!Ref KmsKeyArn, ""]]

Resources:
  FilaCurvasDLQ:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: !Sub "murex-curves-queue-${Ambiente}-dlq"
      MessageRetentionPeriod: 1209600          # 14 dias para analise
      SqsManagedSseEnabled: !If [UsaKmsDoTime, !Ref "AWS::NoValue", true]
      KmsMasterKeyId: !If [UsaKmsDoTime, !Ref KmsKeyArn, !Ref "AWS::NoValue"]
      Tags:
        - {Key: projeto, Value: murex-uruguai}
        - {Key: fluxo, Value: captura-curvas-im8}
        - {Key: ambiente, Value: !Ref Ambiente}

  FilaCurvas:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: !Sub "murex-curves-queue-${Ambiente}"
      VisibilityTimeout: 600                   # >= 6x o timeout da Lambda de gravacao (100 s)
      MessageRetentionPeriod: 345600           # 4 dias
      ReceiveMessageWaitTimeSeconds: 20        # long polling
      SqsManagedSseEnabled: !If [UsaKmsDoTime, !Ref "AWS::NoValue", true]
      KmsMasterKeyId: !If [UsaKmsDoTime, !Ref KmsKeyArn, !Ref "AWS::NoValue"]
      RedrivePolicy:
        deadLetterTargetArn: !GetAtt FilaCurvasDLQ.Arn
        maxReceiveCount: !Ref MaxTentativas
      Tags:
        - {Key: projeto, Value: murex-uruguai}
        - {Key: fluxo, Value: captura-curvas-im8}
        - {Key: ambiente, Value: !Ref Ambiente}

  GatilhoGravacao:
    Type: AWS::Lambda::EventSourceMapping
    Condition: CriaGatilho
    Properties:
      EventSourceArn: !GetAtt FilaCurvas.Arn
      FunctionName: !Ref LambdaGravacaoArn
      BatchSize: 10
      MaximumBatchingWindowInSeconds: 5
      FunctionResponseTypes:
        - ReportBatchItemFailures              # a Lambda devolve batchItemFailures: so a mensagem com erro volta
      Enabled: true

Outputs:
  FilaCurvasUrl:
    Description: Valor da variavel FILA_CURVAS_URL da Lambda de captura.
    Value: !Ref FilaCurvas
  FilaCurvasArn:
    Description: ARN para as policies das roles das Lambdas.
    Value: !GetAtt FilaCurvas.Arn
  FilaCurvasDLQArn:
    Value: !GetAtt FilaCurvasDLQ.Arn
```

### `sqs/iam_policy_captura_sqs.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicarNaFilaDeCurvas",
      "Effect": "Allow",
      "Action": ["sqs:SendMessage"],
      "Resource": "arn:aws:sqs:sa-east-1:<ACCOUNT_ID>:murex-curves-queue-<AMBIENTE>"
    }
  ]
}
```

### `sqs/iam_policy_gravacao_sqs.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumirFilaDeCurvas",
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes", "sqs:ChangeMessageVisibility"],
      "Resource": "arn:aws:sqs:sa-east-1:<ACCOUNT_ID>:murex-curves-queue-<AMBIENTE>"
    }
  ]
}
```

### `sqs/mensagem_teste_console.json`

```json
{
  "tipo": "CURVA",
  "correlation_id": "teste-0001",
  "curva": {
    "codigo_curva": "6475",
    "nome_curva": "ITLUP_KLm0_RM01",
    "tipo_curva": "BASE",
    "data_liberacao": "20261126",
    "data_inclusao": "2026-11-26T18:05:00Z",
    "convencao_prazo": "DC - 360"
  },
  "pilares": [
    {
      "data_vencimento": "2034-10-15",
      "dias_corridos": 2880,
      "dias_uteis": 1988,
      "pu": 55119.68427016047,
      "fator": 1.8142339043501359
    },
    {
      "data_vencimento": "2033-10-20",
      "dias_corridos": 2520,
      "dias_uteis": 1740,
      "pu": 60079.60890766986,
      "fator": 1.664458238296452
    },
    {
      "data_vencimento": "2032-10-25",
      "dias_corridos": 2160,
      "dias_uteis": 1491,
      "pu": 65341.29046434689,
      "fator": 1.5304258500153811
    },
    {
      "data_vencimento": "2031-10-31",
      "dias_corridos": 1800,
      "dias_uteis": 1243,
      "pu": 70800.95620512792,
      "fator": 1.4124103029099666
    },
    {
      "data_vencimento": "2030-11-05",
      "dias_corridos": 1440,
      "dias_uteis": 994,
      "pu": 76575.38326630939,
      "fator": 1.3059027031209998
    },
    {
      "data_vencimento": "2029-11-10",
      "dias_corridos": 1080,
      "dias_uteis": 746,
      "pu": 82320.26157249945,
      "fator": 1.2147677629999998
    },
    {
      "data_vencimento": "2028-11-15",
      "dias_corridos": 720,
      "dias_uteis": 497,
      "pu": 88165.92827701736,
      "fator": 1.1342249999999998
    },
    {
      "data_vencimento": "2027-11-21",
      "dias_corridos": 360,
      "dias_uteis": 249,
      "pu": 94117.64705882352,
      "fator": 1.0625
    },
    {
      "data_vencimento": "2027-05-25",
      "dias_corridos": 180,
      "dias_uteis": 124,
      "pu": 97059.93603072905,
      "fator": 1.0302912209661887
    },
    {
      "data_vencimento": "2027-02-24",
      "dias_corridos": 90,
      "dias_uteis": 62,
      "pu": 98523.64233097389,
      "fator": 1.014984806023173
    },
    {
      "data_vencimento": "2027-01-25",
      "dias_corridos": 60,
      "dias_uteis": 41,
      "pu": 99014.87870330039,
      "fator": 1.0099492249003459
    },
    {
      "data_vencimento": "2026-12-26",
      "dias_corridos": 30,
      "dias_uteis": 21,
      "pu": 99507.78321306016,
      "fator": 1.004946515448806
    },
    {
      "data_vencimento": "2026-11-27",
      "dias_corridos": 1,
      "dias_uteis": 1,
      "pu": 99983.81550201897,
      "fator": 1.0001618711778477
    }
  ]
}
```

### `dynamodb/tabela_curvas_cloudformation.yaml`

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: >
  Tabela de controle da captura de curvas IM8 -> Murex Uruguai (Guia de Implementacao v1.0, secao 7).
  Um item por curva + data de execucao + evento (versao): status do processamento, JSON bruto, hash e pilares.

Parameters:
  Ambiente:
    Type: String
    AllowedValues: [dev, hom, prod]
    Default: dev
    Description: Ambiente (entra no nome da tabela murex-curves-capture-{ambiente}).
  KmsKeyArn:
    Type: String
    Default: ""
    Description: ARN da chave KMS do time. Vazio = chave gerenciada pela AWS.
  TtlHabilitado:
    Type: String
    AllowedValues: ["true", "false"]
    Default: "false"
    Description: Guia - "ttl somente para dados transitorios, se aprovada". Deixar false ate aprovacao.

Conditions:
  UsaKmsDoTime: !Not [!Equals [!Ref KmsKeyArn, ""]]
  TtlLigado: !Equals [!Ref TtlHabilitado, "true"]

Resources:
  TabelaCapturaCurvas:
    Type: AWS::DynamoDB::Table
    DeletionPolicy: Retain          # historico de processamento: nao apagar junto com o stack
    UpdateReplacePolicy: Retain
    Properties:
      TableName: !Sub "murex-curves-capture-${Ambiente}"
      BillingMode: PAY_PER_REQUEST  # on-demand: volume baixo e irregular (poucas curvas por dia)
      AttributeDefinitions:
        - AttributeName: PK          # CURVE#<curveCode>#<executionDate>   ex.: CURVE#6475#20261202
          AttributeType: S
        - AttributeName: SK          # EVENT#<data_inclusao do evento>     ex.: EVENT#2026-12-02T18:05:00Z
          AttributeType: S
      KeySchema:
        - AttributeName: PK
          KeyType: HASH
        - AttributeName: SK
          KeyType: RANGE
      PointInTimeRecoverySpecification:
        PointInTimeRecoveryEnabled: true
      SSESpecification:
        SSEEnabled: true
        SSEType: KMS
        KMSMasterKeyId: !If [UsaKmsDoTime, !Ref KmsKeyArn, !Ref "AWS::NoValue"]
      TimeToLiveSpecification:
        AttributeName: ttl
        Enabled: !If [TtlLigado, true, false]
      Tags:
        - Key: projeto
          Value: murex-uruguai
        - Key: fluxo
          Value: captura-curvas-im8
        - Key: ambiente
          Value: !Ref Ambiente

Outputs:
  TableName:
    Description: Valor da variavel TABLE_NAME das duas Lambdas.
    Value: !Ref TabelaCapturaCurvas
  TableArn:
    Description: ARN para as policies das roles das Lambdas.
    Value: !GetAtt TabelaCapturaCurvas.Arn
```

### `dynamodb/create_table_dev.json`

```json
{
  "TableName": "murex-curves-capture-dev",
  "BillingMode": "PAY_PER_REQUEST",
  "AttributeDefinitions": [
    {"AttributeName": "PK", "AttributeType": "S"},
    {"AttributeName": "SK", "AttributeType": "S"}
  ],
  "KeySchema": [
    {"AttributeName": "PK", "KeyType": "HASH"},
    {"AttributeName": "SK", "KeyType": "RANGE"}
  ],
  "SSESpecification": {"Enabled": true, "SSEType": "KMS"},
  "Tags": [
    {"Key": "projeto", "Value": "murex-uruguai"},
    {"Key": "fluxo", "Value": "captura-curvas-im8"},
    {"Key": "ambiente", "Value": "dev"}
  ]
}
```

### `dynamodb/iam_policy_captura.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ControleCurvasDynamoDB",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem", "dynamodb:Query"],
      "Resource": "arn:aws:dynamodb:sa-east-1:<ACCOUNT_ID>:table/murex-curves-capture-<AMBIENTE>"
    }
  ]
}
```

### `dynamodb/iam_policy_gravacao.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ControleCurvasDynamoDB",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:sa-east-1:<ACCOUNT_ID>:table/murex-curves-capture-<AMBIENTE>"
    }
  ]
}
```

### `dynamodb/exemplo_item.json`

```json
{
  "PK": "CURVE#6475#20261126",
  "SK": "EVENT#2026-11-26T18:05:00Z",
  "createdAt": "2026-12-03T15:34:08Z",
  "attempts": 2,
  "curveCode": "6475",
  "curveName": "ITLUP_KLm0_RM01",
  "executionDate": "20261126",
  "sourceEvent": {
    "codigo_curva": "6475",
    "nome_curva": "ITLUP_KLm0_RM01",
    "tipo_curva": "BASE",
    "data_liberacao": "20261126",
    "data_inclusao": "2026-11-26T18:05:00Z",
    "convencao_prazo": "DC - 360"
  },
  "status": "DELIVERED",
  "updatedAt": "2026-12-03T15:34:08Z",
  "correlationId": "fb32a700-ef2e-11f1-9a2a-9586e38129a3",
  "curveType": "BASE",
  "conventionPrazo": "DC - 360",
  "rawPayload": "{\"success\": true, \"request\": {\"codCurva\": 6475, \"nomeCurva\": \"ITLUP_KLm0_RM01\", \"dataExec\": \"20261126\"}, \"result\": [{\"dataVencimento\": \"2026-11-27\", \"qtdDiasCor...(JSON bruto da API, truncado neste exemplo)",
  "payloadHash": "ba114410af50db56420ce475848ad54c97166e56fe516a61341b77f3e1110239",
  "pillars": [
    {
      "data_vencimento": "2026-11-27",
      "dias_corridos": 1,
      "dias_uteis": 1,
      "pu": 99983.81550201897,
      "fator": 1.0001618711778477
    },
    {
      "data_vencimento": "2026-12-26",
      "dias_corridos": 30,
      "dias_uteis": 21,
      "pu": 99507.78321306016,
      "fator": 1.004946515448806
    },
    "...(demais pilares)"
  ],
  "totalPoints": 8,
  "totalPillars": 5,
  "templateVersion": "v1",
  "templateSource": "s3://<bucket-templates>/templates-xml-murex/curva_template.xml",
  "deliveredFile": "/mnt/efs/murex/curvas/ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml",
  "deliveredFileHash": "b64cefeefb7226c42b6c261d9d77046bace6a1291c9f9fd46e909d9da1edbdb0",
  "deliveredBytes": 1414
}
```
