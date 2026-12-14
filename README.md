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

---

## PASSO 1: Readicionar a layer do CA na captura (obrigatório depois de todo deploy)

1. Console → **Lambda** → **`obterdadoscurva`** → aba **Código** → role até o fim → seção **Camadas**.
2. Se **não** aparecer `cloudsec-itau-ca-bundle-lambda-layer`:
   1. **Adicionar uma camada**
   2. Marque **Especificar um ARN**
   3. Cole:
      ```
      arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15
      ```
   4. **Verificar** → **Adicionar**.
3. **Conferir:** em **Camadas** aparece `cloudsec-itau-ca-bundle-lambda-layer`, versão **15**.

---

## PASSO 2: Conferir as variáveis da captura

**`obterdadoscurva`** → aba **Configuração** → menu da esquerda **Variáveis de ambiente**. Tem que estar assim:

| Chave | Valor |
|---|---|
| `TABLE_NAME` | `murex-curves-capture-dev` |
| `TTL_DIAS` | `90` |
| `CAPITALIZACAO` | `exponencial` |

Se alguma estiver faltando ou diferente, o tfvars não foi aplicado como esperado: **pare e mande o print**.

---

## PASSO 3: Conferir a gravação (sem mudar nada)

**Lambda** → **`gravardadosmurexuruguai`** → **Configuração** → **Variáveis de ambiente**:

| Chave | Valor |
|---|---|
| `TABLE_NAME` | `murex-curves-capture-dev` |

Se estiver **vazio**: **Editar** → coloque `murex-curves-capture-dev` → **Salvar**. Sem isso a gravação falha com a mensagem leve.

---

## PASSO 4: Testar a captura

1. **`obterdadoscurva`** → aba **Testar** → marque **Criar novo evento**.
2. **Nome do evento**: `pos-deploy-itlup`
3. Em **JSON do evento**, apague tudo e cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-14T13:30:00Z"
      }
    }
  }
]
```

4. **Salvar** → **Testar** → abra **Detalhes**.

### O que tem que aparecer

| Campo | Valor esperado |
|---|---|
| `resultados[0].status` | `"CAPTURADA"` |
| `resultados[0].enviada_fila` | `true` |
| `resultados[0].pk` | `"CURVE#6475#20261210"` |
| `resultados[0].sk` | `"EVENT#2026-12-14T13:30:00Z"` |

> Se aparecer `"DUPLICADA"`, esse `data_inclusao` já foi usado. Troque o horário (por exemplo, `13:31:00Z`) e teste de novo.

---

## PASSO 5: Conferir na tabela, com a taxa

Espere **1 minuto** depois do Passo 4.

1. Console → **DynamoDB** → **Tabelas** → **`murex-curves-capture-dev`** → botão **Explorar itens da tabela**.
2. Ache o item:
   - **PK**: `CURVE#6475#20261210`
   - **SK**: `EVENT#2026-12-14T13:30:00Z`
3. **status** tem que ser **`DELIVERED`**.
4. Clique no item → campo **`pillars`** → abra um pilar. Tem que ter:

| Campo do pilar | O que é |
|---|---|
| `data_vencimento` | data do vértice |
| `dias_corridos` / `dias_uteis` | prazo |
| `pu` | valor do ponto vindo do IM8 |
| `fator` | 100000 / PU |
| **`taxa`** | **taxa em %** (ex.: `6.25`) ← **novidade deste deploy** |

5. **Tire um print desse pilar com a `taxa`, para mostrar ao Nath.**

---

## PASSO 6: Persistir o `TABLE_NAME` no repo da gravação

Sem isso, o **próximo deploy da gravação** apaga o `TABLE_NAME` que está no console.

### 6.1. Branch
1. GitHub Desktop → **Current repository** → selecione o repo da **gravação** (`itau-mx3-app-lambdagravardadosmurexuruguai`).
2. **Current branch** → **`develop`** → **Fetch origin** → **Pull origin** (se aparecer).
3. **Current branch** → **New branch** → nome `feature/dynamo-dev` → em "based on", escolha **`develop`** → **Create branch**.

### 6.2. tfvars
No VS Code:

**tfvars de DEV**, dentro do bloco das variáveis de ambiente, troque a linha do `TABLE_NAME`:
```hcl
"TABLE_NAME" = "murex-curves-capture-dev",
```
E confira, **fora** do bloco:
```hcl
availability_zones = ["sa-east-1b"]
```

**tfvars de HOM**: deixe como está:
```hcl
"TABLE_NAME" = "",
```

### 6.3. Testes
No terminal, dentro da pasta `app`:
```
python -m pytest tests -q
```
Tudo tem que dar `passed`.

### 6.4. Subir
1. GitHub Desktop → **confira que o Current branch é `feature/dynamo-dev`** (não pode ser a `develop`).
2. Commit: `DynamoDB no tfvars de DEV` → **Commit to feature/dynamo-dev**.
3. **Publish branch** → **Create Pull Request** → no GitHub, **base: `develop`** ← **compare: `feature/dynamo-dev`** → **Create pull request**.
4. Espere o **1-[FEAT] Build & PR** ficar verde → **merge** → acompanhe o **2-[DEV] Build & Deploy**.

### 6.5. Depois do deploy da gravação
**`gravardadosmurexuruguai`** → **Configuração** → **Variáveis de ambiente** → `TABLE_NAME` continua `murex-curves-capture-dev`.

---

## Se der erro

| Passo | O que aparece | O que fazer |
|---|---|---|
| 4 | Erro de SSL / `ca_bundle.crt` | A layer do CA não foi readicionada (Passo 1) |
| 4 | `AccessDeniedException ... dynamodb` | A policy da captura não tem permissão na tabela: print |
| 4 | `"DUPLICADA"` | Troque o horário do `data_inclusao` |
| 4 | `"ERRO"` com "sem pontos" / HTTP 204 | Troque `20261210` por `20261209` |
| 5 | Pilares **sem** o campo `taxa` | O código da taxa não entrou no deploy: confira no `lambda_function.py` se está `filtrar_pilares(resposta, curva.convencao_prazo)` |
| 5 | `taxa: null` | A convenção da curva não veio do cadastro do IM8: print do item |
| 5 | Status parado em `QUEUED` | O `TABLE_NAME` da gravação está vazio (Passo 3) ou a mensagem foi para a DLQ |
| 5 | Status `ERROR` | Abra o item → campo `lastError` → print |
| 6.4 | `Protected branch update failed` | O commit foi feito na `develop`: crie a branch `feature/dynamo-dev` a partir dela e publique |
| 6.4 | `502 Bad Gateway` do Artifactory | Instabilidade: **Re-run failed jobs** |
| 6.4 | `out of IP addresses` | Confira o `availability_zones = ["sa-east-1b"]` |

---

## Checklist

- [ ] Passo 1: layer do CA na captura
- [ ] Passo 2: `TABLE_NAME`, `TTL_DIAS` e `CAPITALIZACAO` na captura
- [ ] Passo 3: `TABLE_NAME` na gravação
- [ ] Passo 4: `CAPTURADA` + `enviada_fila: true`
- [ ] Passo 5: item `DELIVERED` com `taxa` nos pilares (**print para o Nath**)
- [ ] Passo 6: PR do tfvars da gravação mergeado e deploy feito
