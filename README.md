# SQS da captura SFTP pelo console AWS (dev)

Como os links do IU Pipes 2.0 e do "Baixar Arquivo" da doc não abrem, em **dev** dá para criar a fila **direto no console**, igual ao bucket. Para hom/prod, depois, vai precisar virar pipeline.

| O quê | Valor |
|---|---|
| Conta | `338890946726` (Tesourariamurex dev) · Região **São Paulo** |
| Fila | `mx3-captura-sftp-dev` |
| ARN da fila | `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` |
| Lambda | `mx3-captura-sftp-dev` (timeout **15 min**) |

> O nome da fila tem que ser **exatamente** `mx3-captura-sftp-dev`: é o que está no bloco `ConsumirSqs` da policy da Lambda.

---

## Parte 1: Criar a fila

1. Barra de busca → `SQS` → clique em **Simple Queue Service**.
2. **Criar fila**.
3. **Detalhes**
   - **Tipo:** `Padrão` (não use FIFO)
   - **Nome:** `mx3-captura-sftp-dev`
4. **Configuração**

   | Campo | Valor |
   |---|---|
   | **Tempo limite de visibilidade** | `90` **minutos** (= 5400 s, 6× o timeout de 15 min da Lambda) |
   | **Período de retenção de mensagens** | `4` dias (padrão) |
   | **Atraso de entrega** | `0` segundos |
   | **Tamanho máximo da mensagem** | padrão |
   | **Tempo de espera de recebimento** | `20` segundos |

5. **Criptografia:** deixe `Criptografia do lado do servidor` **Habilitada** com **Chave SSE-SQS** (a padrão).
   > Não escolha SSE-KMS: o SNS da Hubble precisaria de permissão na nossa chave KMS para publicar na fila.
6. **Política de acesso:** deixe **Básico** e o padrão (só o proprietário da fila). A permissão para o SNS da Hubble entra na Parte 5.
7. **Política de redirecionamento (fila de mensagens mortas):** deixe **Desabilitada** por enquanto.
8. **Tags** → **Adicionar tag**:

   | Chave | Valor |
   |---|---|
   | `sigla` | `mx3` |
   | `squad` | `Plataforma Offshore` |
   | `owner-team-email` | `CRTRTProdOpsNovosProdutos@correio.itau.com.br` |
   | `ambiente` | `dev` |

9. **Criar fila**.

**Deve aparecer:** faixa verde *"Fila mx3-captura-sftp-dev criada com êxito"*. Em **Detalhes**, confira o **ARN**: `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev`.

---

## Parte 2: Ligar a fila na Lambda (gatilho)

1. Barra de busca → **Lambda** → **Funções** → `mx3-captura-sftp-dev`.
2. Em **Visão geral da função**, clique em **+ Adicionar gatilho**.
3. **Configuração do gatilho**

   | Campo | Valor |
   |---|---|
   | **Selecione uma origem** | `SQS` |
   | **Fila SQS** | `mx3-captura-sftp-dev` (ou cole o ARN) |
   | **Ativar gatilho** | marcado |
   | **Tamanho do lote** | `1` |
   | **Janela de lote** | `0` |
   | **Configuração adicional** → **Relatar falhas de itens em lote** | **marcado** |

4. **Adicionar**.

**Deve aparecer:** a SQS à esquerda da Lambda em **Visão geral da função**. Em **Configuração** → **Gatilhos**: estado **Enabled / Habilitado**.

| Se aparecer | Causa | O que fazer |
|---|---|---|
| `The provided execution role does not have permissions to call ReceiveMessage on SQS` | A policy nova (com `ConsumirSqs`) não subiu, ou o nome da fila está diferente | Confira em **IAM** → role `sfg-connect-direct-MX3-x-account-role` → policy: o bloco `ConsumirSqs` aponta para `...:mx3-captura-sftp-dev` |
| `Queue visibility timeout ... is less than Function timeout` | Visibilidade menor que 15 min | Volte na fila → **Editar** → **Tempo limite de visibilidade** = `90 minutos` |

> O gatilho criado pelo console **não é apagado** pela pipeline da Lambda (o Terraform só mexe no que ele mesmo criou).

---

## Parte 3: Testar o gatilho (sem arquivo real)

1. **SQS** → `mx3-captura-sftp-dev` → **Enviar e receber mensagens**.
2. **Corpo da mensagem**:
   ```json
   {"Records": [{"s3": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-gatilho-sqs.txt"}}}]}
   ```
3. **Enviar mensagem**.
4. **Lambda** → `mx3-captura-sftp-dev` → **Monitorar** → **Visualizar logs do CloudWatch** → stream mais recente.

**Deve aparecer:**
```
[ERROR] mensagem ...: An error occurred (NoSuchKey) when calling the GetObject operation
```
= **a fila acionou a Lambda sozinha** ✅ (o arquivo não existe mesmo, porque a pasta está vazia em dev).

> ⚠️ **Limpe a fila depois do teste.** Como o arquivo não existe, a mensagem volta e a Lambda tenta de novo a cada 90 min (até 4 dias).
> **SQS** → `mx3-captura-sftp-dev` → **Limpar** → digite `limpar` → **Limpar**.

---

## Parte 4: Pedir o SNS à Hubble

A fila só recebe aviso de arquivo novo se estiver **inscrita no SNS da Hubble**. Para isso precisamos do ARN do tópico deles.

Mensagem para o Danillo:
```
Danillo, como os links do IU Pipes 2.0 e do template da SQS não abriram, criei a fila
em dev pelo console e já liguei na Lambda:
arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev

Para a Lambda ser acionada quando chegar arquivo da MX3, preciso inscrever essa fila
no SNS de vocês. Pode me passar o ARN do tópico SNS do FTF em dev? A inscrição é feita
por vocês ou eu crio do nosso lado?
```

---

## Parte 5: Liberar o SNS da Hubble na fila (quando tiver o ARN do tópico)

1. **SQS** → `mx3-captura-sftp-dev` → aba **Política de acesso** → **Editar**.
2. Em **Política de acesso**, escolha **Avançado** e substitua o JSON inteiro por este, trocando `ARN-DO-TOPICO-SNS-DA-HUBBLE` pelo ARN que o Danillo passar:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "DonoDaFila",
         "Effect": "Allow",
         "Principal": { "AWS": "arn:aws:iam::338890946726:root" },
         "Action": "sqs:*",
         "Resource": "arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev"
       },
       {
         "Sid": "PermitirSnsHubble",
         "Effect": "Allow",
         "Principal": { "Service": "sns.amazonaws.com" },
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev",
         "Condition": {
           "ArnEquals": { "aws:SourceArn": "ARN-DO-TOPICO-SNS-DA-HUBBLE" }
         }
       }
     ]
   }
   ```
3. **Salvar**.
4. Se a Hubble disser que a inscrição é **do nosso lado**: na fila → aba **Assinaturas do SNS** → **Assinar tópico do Amazon SNS** → cole o ARN do tópico → **Salvar**.
5. Confira na aba **Assinaturas do SNS**: aparece o tópico da conta `645236067732` com status **Confirmado**.

> A mensagem que chega pelo SNS vem num "envelope" (`"Type": "Notification"`). O código da Lambda já trata esse formato. Se no primeiro arquivo real aparecer `Formato de mensagem não reconhecido` no log, me mande o JSON que aparece junto.

---

## Checklist

- [ ] Parte 1: fila `mx3-captura-sftp-dev` criada (visibilidade 90 min, SSE-SQS)
- [ ] Parte 2: gatilho SQS na Lambda **Habilitado**, lote 1, "Relatar falhas de itens em lote" marcado
- [ ] Parte 3: mensagem manual acionou a Lambda (`NoSuchKey` no log) e fila limpa
- [ ] Parte 4: ARN do tópico SNS pedido ao Danillo
- [ ] Parte 5: política de acesso com o SNS da Hubble + assinatura **Confirmada**
