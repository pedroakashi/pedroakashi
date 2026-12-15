# Passo 5: Testar a gravação no EFS

**Use quando:** os Passos 1 a 4 já estiverem feitos:
- [ ] Destino de montagem **Disponível** na `PRIVATESUBNET-EKS-ECS-1B`
- [ ] Ponto de acesso `ap-curvas-murex-dev` **Disponível**
- [ ] Lambda `gravardadosmurexuruguai` → **Configuração** → **Sistemas de arquivos** mostra o EFS em `/mnt/murex`
- [ ] Variável `DESTINO` = `efs`

| Teste | Lambda | O que prova |
|---|---|---|
| 5.1 | `gravardadosmurexuruguai` | Grava o XML no EFS |
| 5.2 | `gravardadosmurexuruguai` | O arquivo ficou no EFS |
| 5.3 | `obterdadoscurva` | Fluxo real até o EFS |
| 5.4 | SQS | Nada caiu na DLQ |

---


Ordem: **5.1** grava no EFS → **5.2** prova que o arquivo ficou lá → **5.3** fluxo real ponta a ponta → **5.4** filas.

> Antes de começar: Passos 1 a 4 feitos (mount target **Disponível**, ponto de acesso **Disponível**, EFS montado em `/mnt/murex`, `DESTINO = efs`).

### 5.1. Só a gravação (evento `itlup-sqs-ok`)

1. **Lambda** → **`gravardadosmurexuruguai`** → aba **Testar**.
2. Se o evento **`itlup-sqs-ok`** já existe: selecione ele e confira que o conteúdo é **igual** ao de baixo. Se não existe: **Criar novo evento** → **Nome do evento**: `itlup-sqs-ok` → **Compartilhamento**: Privado → apague tudo da caixa → cole:

```json
{
  "Records": [
    {
      "messageId": "teste-console-0001",
      "receiptHandle": "teste",
      "body": "{\"tipo\": \"CURVA\", \"correlation_id\": \"teste-0001\", \"curva\": {\"codigo_curva\": \"6475\", \"nome_curva\": \"ITLUP_KLm0_RM01\", \"tipo_curva\": \"BASE\", \"data_liberacao\": \"20261126\", \"data_inclusao\": \"2026-11-26T18:05:00Z\", \"convencao_prazo\": \"DC - 360\"}, \"pilares\": [{\"data_vencimento\": \"2034-10-15\", \"dias_corridos\": 2880, \"dias_uteis\": 1988, \"pu\": 55119.68427016047, \"fator\": 1.8142339043501359}, {\"data_vencimento\": \"2033-10-20\", \"dias_corridos\": 2520, \"dias_uteis\": 1740, \"pu\": 60079.60890766986, \"fator\": 1.664458238296452}, {\"data_vencimento\": \"2032-10-25\", \"dias_corridos\": 2160, \"dias_uteis\": 1491, \"pu\": 65341.29046434689, \"fator\": 1.5304258500153811}, {\"data_vencimento\": \"2031-10-31\", \"dias_corridos\": 1800, \"dias_uteis\": 1243, \"pu\": 70800.95620512792, \"fator\": 1.4124103029099666}, {\"data_vencimento\": \"2030-11-05\", \"dias_corridos\": 1440, \"dias_uteis\": 994, \"pu\": 76575.38326630939, \"fator\": 1.3059027031209998}, {\"data_vencimento\": \"2029-11-10\", \"dias_corridos\": 1080, \"dias_uteis\": 746, \"pu\": 82320.26157249945, \"fator\": 1.2147677629999998}, {\"data_vencimento\": \"2028-11-15\", \"dias_corridos\": 720, \"dias_uteis\": 497, \"pu\": 88165.92827701736, \"fator\": 1.1342249999999998}, {\"data_vencimento\": \"2027-11-21\", \"dias_corridos\": 360, \"dias_uteis\": 249, \"pu\": 94117.64705882352, \"fator\": 1.0625}, {\"data_vencimento\": \"2027-05-25\", \"dias_corridos\": 180, \"dias_uteis\": 124, \"pu\": 97059.93603072905, \"fator\": 1.0302912209661887}, {\"data_vencimento\": \"2027-02-24\", \"dias_corridos\": 90, \"dias_uteis\": 62, \"pu\": 98523.64233097389, \"fator\": 1.014984806023173}, {\"data_vencimento\": \"2027-01-25\", \"dias_corridos\": 60, \"dias_uteis\": 41, \"pu\": 99014.87870330039, \"fator\": 1.0099492249003459}, {\"data_vencimento\": \"2026-12-26\", \"dias_corridos\": 30, \"dias_uteis\": 21, \"pu\": 99507.78321306016, \"fator\": 1.004946515448806}, {\"data_vencimento\": \"2026-11-27\", \"dias_corridos\": 1, \"dias_uteis\": 1, \"pu\": 99983.81550201897, \"fator\": 1.0001618711778477}]}",
      "attributes": {
        "ApproximateReceiveCount": "1",
        "SentTimestamp": "1764180300000"
      },
      "messageAttributes": {
        "tipo": {
          "stringValue": "CURVA",
          "dataType": "String"
        }
      },
      "eventSource": "aws:sqs",
      "eventSourceARN": "arn:aws:sqs:sa-east-1:338890946726:murex-curves-queue-dev",
      "awsRegion": "sa-east-1"
    }
  ]
}
```

3. **Salvar** → **Testar**.
4. Clique em **Detalhes** (no quadro verde **"Executando a função: bem-sucedida"**). Esperado:

```json
{
  "batchItemFailures": [],
  "resultados": [
    {
      "codigo_curva": "6475",
      "status": "ENTREGUE",
      "arquivo": "/mnt/murex/ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml",
      "tamanho_bytes": 2800,
      "hash": "993470e5...",
      "pk": null,
      "sk": null
    }
  ]
}
```

| Campo | O que conferir |
|---|---|
| `status` | **`ENTREGUE`** |
| `arquivo` | começa com **`/mnt/murex/`** (e **não** `s3://`) ✅ |
| `tamanho_bytes` | **2800** (ou **2799**, se o template do S3 não tem a quebra de linha no final; o conteúdo é o mesmo) |
| `pk` / `sk` | `null` é normal: esse evento traz a curva completa e não passa pelo DynamoDB |

5. Em **Saída do log**, procure a linha **`XML da curva entregue.`** com `arquivo=/mnt/murex/...`.
6. **📸 Print** do resultado.

> No EFS o arquivo fica em **`/murex/curvas/ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml`**: o ponto de acesso transforma `/mnt/murex` da Lambda em `/murex/curvas` do EFS.

### 5.2. Prova de que o arquivo ficou no EFS

O console não mostra os arquivos do EFS. A prova é feita pela regra de **nunca sobrescrever**.

**5.2.a. Repetir o mesmo evento**
1. Com o **`itlup-sqs-ok`** selecionado → **Testar** de novo.
2. Esperado: **`ENTREGUE`** com o **mesmo `hash`** e o **mesmo `arquivo`** do 5.1. O arquivo já estava lá com o mesmo conteúdo, então não foi regravado. ✅

**5.2.b. Mesmo arquivo com conteúdo diferente**
1. **Criar novo evento** → **Nome do evento**: `itlup-sqs-alterado` → apague tudo da caixa → cole (é o mesmo evento, só com o **primeiro `pu` trocado para `55000`**):

```json
{
  "Records": [
    {
      "messageId": "teste-console-0002",
      "receiptHandle": "teste",
      "body": "{\"tipo\": \"CURVA\", \"correlation_id\": \"teste-0001\", \"curva\": {\"codigo_curva\": \"6475\", \"nome_curva\": \"ITLUP_KLm0_RM01\", \"tipo_curva\": \"BASE\", \"data_liberacao\": \"20261126\", \"data_inclusao\": \"2026-11-26T18:05:00Z\", \"convencao_prazo\": \"DC - 360\"}, \"pilares\": [{\"data_vencimento\": \"2034-10-15\", \"dias_corridos\": 2880, \"dias_uteis\": 1988, \"pu\": 55000, \"fator\": 1.8142339043501359}, {\"data_vencimento\": \"2033-10-20\", \"dias_corridos\": 2520, \"dias_uteis\": 1740, \"pu\": 60079.60890766986, \"fator\": 1.664458238296452}, {\"data_vencimento\": \"2032-10-25\", \"dias_corridos\": 2160, \"dias_uteis\": 1491, \"pu\": 65341.29046434689, \"fator\": 1.5304258500153811}, {\"data_vencimento\": \"2031-10-31\", \"dias_corridos\": 1800, \"dias_uteis\": 1243, \"pu\": 70800.95620512792, \"fator\": 1.4124103029099666}, {\"data_vencimento\": \"2030-11-05\", \"dias_corridos\": 1440, \"dias_uteis\": 994, \"pu\": 76575.38326630939, \"fator\": 1.3059027031209998}, {\"data_vencimento\": \"2029-11-10\", \"dias_corridos\": 1080, \"dias_uteis\": 746, \"pu\": 82320.26157249945, \"fator\": 1.2147677629999998}, {\"data_vencimento\": \"2028-11-15\", \"dias_corridos\": 720, \"dias_uteis\": 497, \"pu\": 88165.92827701736, \"fator\": 1.1342249999999998}, {\"data_vencimento\": \"2027-11-21\", \"dias_corridos\": 360, \"dias_uteis\": 249, \"pu\": 94117.64705882352, \"fator\": 1.0625}, {\"data_vencimento\": \"2027-05-25\", \"dias_corridos\": 180, \"dias_uteis\": 124, \"pu\": 97059.93603072905, \"fator\": 1.0302912209661887}, {\"data_vencimento\": \"2027-02-24\", \"dias_corridos\": 90, \"dias_uteis\": 62, \"pu\": 98523.64233097389, \"fator\": 1.014984806023173}, {\"data_vencimento\": \"2027-01-25\", \"dias_corridos\": 60, \"dias_uteis\": 41, \"pu\": 99014.87870330039, \"fator\": 1.0099492249003459}, {\"data_vencimento\": \"2026-12-26\", \"dias_corridos\": 30, \"dias_uteis\": 21, \"pu\": 99507.78321306016, \"fator\": 1.004946515448806}, {\"data_vencimento\": \"2026-11-27\", \"dias_corridos\": 1, \"dias_uteis\": 1, \"pu\": 99983.81550201897, \"fator\": 1.0001618711778477}]}",
      "attributes": {
        "ApproximateReceiveCount": "1",
        "SentTimestamp": "1764180300000"
      },
      "messageAttributes": {
        "tipo": {
          "stringValue": "CURVA",
          "dataType": "String"
        }
      },
      "eventSource": "aws:sqs",
      "eventSourceARN": "arn:aws:sqs:sa-east-1:338890946726:murex-curves-queue-dev",
      "awsRegion": "sa-east-1"
    }
  ]
}
```

2. **Salvar** → **Testar** → **Detalhes**. Esperado:

```json
{
  "batchItemFailures": [
    { "itemIdentifier": "teste-console-0002" }
  ],
  "resultados": [
    {
      "message_id": "teste-console-0002",
      "status": "ERRO",
      "erro": "arquivo já existe com conteúdo diferente: ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml"
    }
  ]
}
```

3. O quadro continua **verde** ("bem-sucedida"): a função rodou, e o erro está **dentro** do resultado. Isso é o esperado.
4. **Esse ERRO é a prova** de que o arquivo do 5.1 **continua gravado no EFS** (se não existisse, teria gravado e dado `ENTREGUE`). ✅
5. **📸 Print** do resultado.

> Esses testes do console **não mexem** no DynamoDB nem na fila: o evento não tem `pk`/`sk`.

### 5.3. Fluxo real (captura → DynamoDB → fila → gravação → EFS)

Agora sim pela **captura**. Ela chama o IM8, calcula a taxa, grava no DynamoDB e manda a mensagem para a fila; a gravação é disparada sozinha pela fila.

**Qual curva usar.** Precisa ser uma curva/data **ainda não entregue** (senão dá `DUPLICADA`, que é a proteção funcionando). Tente nesta ordem e **pare no primeiro `CAPTURADA`**:

| Tentativa | Curva | `codigo_curva` | `nome_curva` | `data_liberacao` |
|---|---|---|---|---|
| A | USD 09/12 | `2305` | `USD_KLm0_RM01` | `20261209` |
| B | USD 10/12 | `2305` | `USD_KLm0_RM01` | `20261210` |
| C | ITLUP 09/12 | `6475` | `ITLUP_KLm0_RM01` | `20261209` |

> A **ITLUP 10/12** e a **CUI 09/12 e 10/12** já foram entregues (no S3): vão dar `DUPLICADA`.

**Tentativa A**
1. **Lambda** → **`obterdadoscurva`** → aba **Testar** → **Criar novo evento** → **Nome do evento**: `efs-usd-0912` → apague tudo → cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2305",
        "nome_curva": "USD_KLm0_RM01",
        "data_liberacao": "20261209",
        "data_inclusao": "2026-12-15T17:00:00Z"
      }
    }
  }
]
```

2. **Salvar** → **Testar** → **Detalhes**. Confira em `resultados[0]`:

| Campo | Esperado |
|---|---|
| `status` | **`"CAPTURADA"`** |
| `pk` | `"CURVE#2305#20261209"` |
| `sk` | `"EVENT#2026-12-15T17:00:00Z"` |
| `enviada_fila` | `true` |

- Deu **`CAPTURADA`** → vá para o **passo 3**.
- Deu **`DUPLICADA`** ou **`ERRO`** (ex.: Internal Server Error do IM8) → faça a **Tentativa B**.

**Tentativa B** (só se a A não deu `CAPTURADA`). Mesmo caminho, evento `efs-usd-1012`:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2305",
        "nome_curva": "USD_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-15T17:00:00Z"
      }
    }
  }
]
```

**Tentativa C** (só se a B não deu `CAPTURADA`). Evento `efs-itlup-0912`:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261209",
        "data_inclusao": "2026-12-15T17:00:00Z"
      }
    }
  }
]
```

> Se as três derem `DUPLICADA`/`ERRO`, pare e me mande o print: aí a gente escolhe outra data com o IM8.

3. **Espere 1 minuto** (a gravação roda sozinha pela fila).
4. **DynamoDB** → **Tabelas** → **`murex-curves-capture-dev`** → **Explorar itens da tabela**.
5. Em **Consulta**: **pk** = o `pk` do passo 2 (ex.: `CURVE#2305#20261209`) → **Executar**.
6. Abra o item com o **`sk`** do passo 2 (ex.: `EVENT#2026-12-15T17:00:00Z`). Confira (**só olhe, não edite**: se abrir "Editar", clique em **Cancelar**):

| Atributo | Esperado |
|---|---|
| `status` | **`DELIVERED`** |
| `deliveredFile` | **`/mnt/murex/USD_KLm0_RM01_20261209_v1_20261215T170000Z.xml`** ✅ (o nome muda conforme a tentativa) |
| `deliveredBytes` | um número (alguns milhares) |
| `templateSource` | começa com `s3://mx3-murex-curvas-dev/templates/...` |

| Nomes de arquivo esperados por tentativa |
|---|
| A: `/mnt/murex/USD_KLm0_RM01_20261209_v1_20261215T170000Z.xml` |
| B: `/mnt/murex/USD_KLm0_RM01_20261210_v1_20261215T170000Z.xml` |
| C: `/mnt/murex/ITLUP_KLm0_RM01_20261209_v1_20261215T170000Z.xml` |

7. **📸 Print** do item.

**Se o status não for `DELIVERED`:**
- **`QUEUED`** ou **`TRANSFORMING`**: espere mais 1 minuto e atualize (↻).
- **`ERROR`**: leia o **`lastError`** e veja a tabela **"Se der erro"** no fim deste arquivo.

### 5.4. Conferir as filas

1. **SQS** → lista de filas → **`murex-curves-queue-dev-dlq`** → **Mensagens disponíveis = 0** ✅
2. **SQS** → clique em **`murex-curves-queue-dev`** → aba **Monitoramento** → atualize (↻): **Mensagens enviadas** e **Mensagens excluídas** sobem juntas (+1).

> **Não** use **"Enviar e receber mensagens" → "Pesquisar mensagens"** na fila principal: isso tira a mensagem do caminho da gravação.

### Voltar para o S3 (se algo der errado)
**Configuração** → **Variáveis de ambiente** → **Editar** → `DESTINO` = `s3` → **Salvar**. Tudo volta a gravar no bucket como antes.

---

## Se der erro

| Teste | O que aparece | O que fazer |
|---|---|---|
| 5.1 | `arquivo` começa com `s3://` | `DESTINO` ainda está `s3`: troque para `efs` |
| 5.1 | **Timeout** (25 s) | **EC2** → **Grupos de segurança** → `mx3-efs-curvas-murex-dev` → regra **NFS 2049** tem que ter como origem o **SG atual** da gravação (Lambda → **Configuração** → **VPC**) |
| 5.1 | `EFSMountConnectivityException` / `EFSMountTimeoutException` | Igual ao de cima |
| 5.1 | `Permission denied` | Ponto de acesso: UID/GID `1000`, proprietário `1000`, permissão `755` |
| 5.1 | `No such file or directory` | `SAIDA_DIR` tem que ser `/mnt/murex` (igual ao caminho de montagem) |
| 5.2.b | `ENTREGUE` em vez de `ERRO` | O 5.1 não gravou no EFS: confira se o `arquivo` do 5.1 começou com `/mnt/murex/` |
| 5.3 | `DUPLICADA` | Curva/data já entregue: próxima tentativa da tabela |
| 5.3 | `ERRO` com Internal Server Error | IM8 sem pontos para essa data: próxima tentativa |
| 5.3 | `ERROR` no DynamoDB com `lastError` de EFS/timeout | Mesmas correções do 5.1 |
| 5.4 | Mensagem na DLQ | Me mande o print do `lastError` do item no DynamoDB |

---

## Checklist

- [ ] 5.1: `ENTREGUE` em `/mnt/murex/...` (📸)
- [ ] 5.2.a: mesmo `hash` ao repetir
- [ ] 5.2.b: `ERRO` "arquivo já existe com conteúdo diferente" (📸)
- [ ] 5.3: `CAPTURADA` + item `DELIVERED` com `deliveredFile` em `/mnt/murex/...` (📸)
- [ ] 5.4: DLQ = 0
- [ ] Depois: avisar o Well (Passo 6 do `CONTINUAR_EFS_POS_DEPLOY.md`)
