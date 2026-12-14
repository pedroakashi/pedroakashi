# Teste 3.3: a gravação lendo o template do S3

**Pré-requisito (Partes 3.1 e 3.2 do `VER_XML_NO_S3_E_PROXIMOS_PASSOS.md`):**
- o template está em `s3://mx3-murex-curvas-dev-338890946726/templates/dev/BASE/curva/v1/curva_template.xml`;
- a gravação está com `TEMPLATES_BUCKET`, `TEMPLATES_PREFIX` e `TEMPLATE_CURVA` preenchidos.

Dois testes:

| Teste | O que prova | Onde ver |
|---|---|---|
| **A**: só a gravação (rápido) | Que a gravação lê o template do S3 | Saída do log do teste |
| **B**: fluxo real | Captura → fila → gravação com o template do S3 | Item na tabela (`templateSource`) + XML no S3 |

> **Importante para o Teste B:** a CUI e a USD de **10/12** e a ITLUP de **10/12** já foram **entregues**. Um evento novo para elas dá **`DUPLICADA`**, porque os pontos são os mesmos, e aí a gravação nem é chamada. Por isso o Teste B usa a data **09/12**, que ainda não foi entregue com o DynamoDB ligado.

---

## PASSO 0: Conferir as variáveis da gravação

**Lambda** → **`gravardadosmurexuruguai`** → **Configuração** → **Variáveis de ambiente**:

| Chave | Valor |
|---|---|
| `TABLE_NAME` | `murex-curves-capture-dev` |
| `CURVAS_MUREX_CONFIG` | `curvas_murex_dev_teste.json` |
| `DESTINO` | `s3` |
| `SAIDA_BUCKET` | `mx3-murex-curvas-dev-338890946726` |
| `SAIDA_PREFIX` | `saida/dev/` |
| `TEMPLATES_BUCKET` | `mx3-murex-curvas-dev-338890946726` |
| `TEMPLATES_PREFIX` | `templates/dev/BASE/curva/v1/` |
| `TEMPLATE_CURVA` | `curva_template.xml` |

E no **S3**, confirme que o arquivo existe:
**S3** → `mx3-murex-curvas-dev-338890946726` → `templates/` → `dev/` → `BASE/` → `curva/` → `v1/` → **`curva_template.xml`**.

> Se o seu bucket tiver outro nome, use o seu em todos os lugares deste guia.

---

## TESTE A: Só a gravação (o mais rápido)

1. **`gravardadosmurexuruguai`** → aba **Testar**.
2. Marque **Criar novo evento**.
3. **Nome do evento**: `itlup-sqs-ok`
   > Se já existir um evento com esse nome, use `itlup-sqs-s3`.
4. **Configurações de compartilhamento de eventos**: **Privado**.
5. Em **JSON do evento**, **apague tudo** e cole o evento abaixo **inteiro** (do primeiro `{` ao último `}`).
   Ele simula a mensagem que a captura manda pela fila, com a ITLUP e 13 vértices.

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

6. **Salvar** → confira que o seletor mostra **`itlup-sqs-ok`** → **Testar** → **Detalhes**.

### O que tem que aparecer

**Em Response:**
```json
"status": "ENTREGUE",
"arquivo": "s3://mx3-murex-curvas-dev-338890946726/saida/dev/ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml",
```

**Na Saída do log**, na linha **"XML da curva entregue."**, procure o campo **`template`**:
```
'template': 's3://mx3-murex-curvas-dev-338890946726/templates/dev/BASE/curva/v1/curva_template.xml'
```
- Mostrou **`s3://...`**: ✅ **a gravação está lendo o template do S3.**
- Mostrou **`/var/task/src/curva_template.xml`**: o `TEMPLATES_BUCKET` está vazio ou não foi salvo (Passo 0).

---

## TESTE B: Fluxo real (captura → fila → gravação)

### B.1. Disparar a captura
1. **Lambda** → **`obterdadoscurva`** → aba **Testar** → marque **Criar novo evento**.
2. **Nome do evento**: `t33-cui-0912`
3. Em **JSON do evento**, apague tudo e cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6453",
        "nome_curva": "CUI_KLm0_RM01",
        "data_liberacao": "20261209",
        "data_inclusao": "2026-12-14T19:45:00Z"
      }
    }
  }
]
```

4. **Salvar** → **Testar** → **Detalhes**.

**O esperado:**

| Campo | Valor |
|---|---|
| `resultados[0].status` | **`"CAPTURADA"`** |
| `resultados[0].enviada_fila` | `true` |
| `resultados[0].pk` | `"CURVE#6453#20261209"` |
| `resultados[0].sk` | `"EVENT#2026-12-14T19:45:00Z"` |

> **Se der `ERRO`** ("Internal Server Error", "sem pontos" ou "HTTP 204"): o IM8 não tem a CUI de 09/12 agora. Use o **evento reserva** (USD 09/12), logo abaixo.
> **Se der `DUPLICADA`**: esse `data_inclusao` já foi usado. Troque para `19:46:00Z` e teste de novo.

#### Evento reserva: USD_KLm0 09/12
Nome do evento: `t33-usd-0912`
```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2305",
        "nome_curva": "USD_KLm0_RM01",
        "data_liberacao": "20261209",
        "data_inclusao": "2026-12-14T19:50:00Z"
      }
    }
  }
]
```
Esperado: `"CAPTURADA"`, com `pk` = `"CURVE#2305#20261209"`.

### B.2. Conferir na tabela
Espere **1 minuto**.
1. **DynamoDB** → **Tabelas** → **`murex-curves-capture-dev`** → **Explorar itens da tabela** → **Executar**.
2. Ache o item do teste (**PK** `CURVE#6453#20261209` / **SK** `EVENT#2026-12-14T19:45:00Z`, ou o da USD).
3. Role para a direita e confira:

| Coluna | Valor esperado |
|---|---|
| `status` | **`DELIVERED`** |
| `templateSource` | **`s3://mx3-murex-curvas-dev-338890946726/templates/dev/BASE/curva/v1/curva_template.xml`** ✅ |
| `templateVersion` | `v1` |
| `deliveredFile` | `s3://mx3-murex-curvas-dev-338890946726/saida/dev/CUI_KLm0_RM01_20261209_v1_20261214T194500Z.xml` |
| `deliveredBytes` | um número |
| `deliveredFileHash` | um hash |

### B.3. Baixar o XML
1. **S3** → `mx3-murex-curvas-dev-338890946726` → `saida/` → `dev/` → atualizar (↻).
2. Clique em **`CUI_KLm0_RM01_20261209_v1_20261214T194500Z.xml`** → **Baixar** → abra no Bloco de Notas.
3. Confira:
   - `rtsh:currency` = `UYU`, `rtsh:type` = `Dep.Gen.`, `rtsh:generator` = `TESTE UYU CUI CURVE` (o provisório)
   - um `rtsh:maturity` por vértice, com `mp:ask` e `mp:bid` = **taxa em %**
4. **📸 Print** do item `DELIVERED` com o `templateSource` = `s3://...` e do XML aberto.

---

## Se der erro

| Onde | O que aparece | Causa | O que fazer |
|---|---|---|---|
| A / B.2 | `template` / `templateSource` = `/var/task/...` | `TEMPLATES_BUCKET` vazio | Passo 0 |
| A / B.2 | `NoSuchKey` | Caminho ou nome do template diferente | Conferir o `TEMPLATES_PREFIX` (com `/` no fim) e o `TEMPLATE_CURVA` contra o S3 |
| A / B.2 | `AccessDenied` (GetObject) | A policy ou a KMS do bucket | Print → Well |
| A / B.2 | `AccessDenied` (PutObject) | Sem permissão de gravar no bucket | Print → Well |
| A / B.2 | `o template deve ter exatamente uma palavra-chave 'dadoslambda'` | O template no S3 foi alterado | Suba de novo o `app/src/curva_template.xml` direto do Explorador |
| B.1 | `ERRO` (500 / 204 / sem pontos) | IM8 | Usar o evento reserva |
| B.2 | `status` = `QUEUED` | A gravação ainda não processou | Esperar mais 1 min; se continuar, olhar a DLQ |
| B.2 | `status` = `ERROR` | Falha na gravação | Abrir o item → `lastError` → print |

---

## Checklist

- [ ] Passo 0: variáveis conferidas + template no S3
- [ ] Teste A: log com `template = s3://...`
- [ ] Teste B: item `DELIVERED` com `templateSource = s3://...`
- [ ] Teste B: XML baixado do `saida/dev/` e aberto (📸)
