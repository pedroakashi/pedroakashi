# Configurar o DynamoDB em DEV (captura + gravação)

Tabela: **`murex-curves-capture-dev`**. Ela já foi criada pelo console em 11/12, com PK e SK do tipo String, capacidade sob demanda e proteção contra exclusão ativada.

Ordem: **ativar o TTL e o PITR → ligar a tabela na gravação → ligar a tabela na captura → testar → atualizar o tfvars.**

> A gravação liga **antes** da captura. Com a tabela ligada, a captura passa a mandar pela fila só as chaves do registro (mensagem leve). A gravação entende os dois formatos de mensagem, a completa e a leve.

---

## PASSO 1: Ativar o TTL e o PITR na tabela

1. Console → pesquise **DynamoDB** → clique em **DynamoDB**.
2. Menu da esquerda → **Tabelas** → clique em **`murex-curves-capture-dev`**.

### 1.1. TTL (limpeza automática dos registros antigos)
1. Nas abas do topo da tabela, clique em **Configurações adicionais**.
2. Role até **Tempo de vida (TTL)** → clique em **Ativar**.
3. **Nome do atributo TTL**: digite `ttl` (minúsculo).
4. Clique em **Ativar TTL**.

### 1.2. PITR (backup contínuo)
1. Aba **Backups**.
2. Seção **Recuperação em um ponto anterior no tempo (PITR)** → **Editar**.
3. Marque a opção para ativar → **Salvar alterações**.

**Conferir:** na visão geral da tabela, **Tempo de vida (TTL)** e **PITR** aparecem como **Ativado**.

---

## PASSO 2: Ligar a tabela na gravação (primeiro)

1. Console → **Lambda** → **`gravardadosmurexuruguai`** → aba **Configuração** → menu da esquerda **Variáveis de ambiente** → **Editar**.
2. Ache a linha **`TABLE_NAME`** (o valor está vazio) → no campo **Valor**, digite:
   ```
   murex-curves-capture-dev
   ```
3. Clique em **Salvar**.
4. **Conferir:** na lista, `TABLE_NAME` = `murex-curves-capture-dev`.

---

## PASSO 3: Ligar a tabela na captura

1. **Lambda** → **`obterdadoscurva`** → **Configuração** → **Variáveis de ambiente** → **Editar**.
2. Linha **`TABLE_NAME`** → valor:
   ```
   murex-curves-capture-dev
   ```
3. Clique em **Adicionar variável de ambiente**:
   - **Chave**: `TTL_DIAS`
   - **Valor**: `90`
4. Clique em **Salvar**.
5. **Conferir:** `TABLE_NAME` = `murex-curves-capture-dev` e `TTL_DIAS` = `90`.

> Mudar variável de ambiente pelo console **não** remove a layer do CA. Mas o próximo deploy pelo pipeline volta as variáveis para o que está no tfvars. Por isso tem o **Passo 7**.

---

## PASSO 4: Testar a captura

1. **`obterdadoscurva`** → aba **Testar** → marque **Criar novo evento** → **Nome do evento**: `dynamo-itlup`.
2. Em **JSON do evento**, apague tudo e cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-14T12:30:00Z"
      }
    }
  }
]
```

3. Clique em **Salvar** → **Testar** → abra **Detalhes**.

### O que tem que aparecer

| Campo | Valor esperado |
|---|---|
| `resultados[0].status` | `"CAPTURADA"` |
| `resultados[0].enviada_fila` | `true` |
| `resultados[0].pk` | `"CURVE#6475#20261210"` |
| `resultados[0].sk` | `"EVENT#2026-12-14T12:30:00Z"` |
| `resultados[0].mensagem_sqs` | **só** `correlation_id`, `pk`, `sk` e `curva`, **sem** `pilares` (mensagem leve = DynamoDB ligado) |

**Se der `ERRO` com "sem pontos" ou "HTTP 204":** troque `20261210` por `20261209` e o horário do `data_inclusao` (por exemplo, `12:31:00Z`), e teste de novo.

---

## PASSO 5: Ver o registro na tabela

Espere **1 minuto** depois do Passo 4.

1. **DynamoDB** → **Tabelas** → **`murex-curves-capture-dev`** → botão **Explorar itens da tabela** (canto superior direito).
2. Tem que aparecer **1 item**:

| Coluna | Valor esperado |
|---|---|
| **PK** | `CURVE#6475#20261210` |
| **SK** | `EVENT#2026-12-14T12:30:00Z` |
| **status** | **`DELIVERED`** |

3. Clique no item para ver os detalhes. Confira os campos:
   - `correlationId`: o mesmo do resultado do Passo 4
   - `curveName`: `ITLUP_KLm0_RM01`
   - `totalPillars`: `16`
   - `deliveredFile`: `/tmp/curvas_xml/ITLUP_KLm0_RM01_20261210_v1_20261214T123000Z.xml`
   - `deliveredFileHash`, `deliveredBytes`
   - `ttl`: um número grande (a data de expiração, daqui a 90 dias)

**`DELIVERED` significa que:**
1. a captura gravou a curva na tabela;
2. mandou só as chaves pela fila;
3. a gravação leu a curva da tabela, gerou o XML e marcou a entrega. ✅

Tire um print desse item como evidência.

---

## PASSO 6: Testar a duplicidade

1. Volte na **`obterdadoscurva`** → aba **Testar** → selecione o evento **`dynamo-itlup`** → **Testar** (o mesmo evento, sem mudar nada).
2. **Esperado:** `"status": "DUPLICADA"`. A captura reconhece que essa curva já foi processada e **não manda de novo** para a fila.
3. **Conferir na tabela:** continua **1 item só**, com status `DELIVERED`.

---

## PASSO 7: Atualizar o tfvars no VS Code (para não perder no próximo deploy)

No **tfvars de DEV** de cada repo, dentro do bloco de variáveis de ambiente:

**`gravardadosmurexuruguai`**
```hcl
"TABLE_NAME" = "murex-curves-capture-dev",
```

**`obterdadoscurva`**
```hcl
"TABLE_NAME" = "murex-curves-capture-dev",
"TTL_DIAS"   = "90",
```

Commit → push na branch de feature → PR para a `develop`.

> **Não** coloque o recurso `aws_dynamodb_table` no Terraform: a tabela foi criada pelo console, e o Terraform daria erro "already exists".

---

## Se der erro

| Onde | O que aparece | Causa e o que fazer |
|---|---|---|
| Passo 4 | `AccessDeniedException ... dynamodb:UpdateItem` (ou `GetItem`) | A policy da captura em DEV não tem permissão na tabela. **Volte o `TABLE_NAME` da captura para vazio** (para a captura voltar a funcionar) e fale com o Well |
| Passo 5 | Nenhum item na tabela | A captura não gravou. Confira se o `TABLE_NAME` da captura foi salvo (Passo 3) |
| Passo 5 | status parado em **`QUEUED`** | A gravação não processou. Confira o `TABLE_NAME` da gravação (Passo 2) e a DLQ |
| Passo 5 | status **`ERROR`** | Abra o item → campo **`lastError`** → print |
| DLQ | mensagem com "TABLE_NAME não está configurada" | O `TABLE_NAME` da gravação está vazio. Refaça o Passo 2 |
| Gravação | `AccessDeniedException` no DynamoDB | A policy da gravação não tem permissão na tabela. Fale com o Well |

**Para desligar tudo e voltar como estava:** deixe o `TABLE_NAME` **vazio** nas duas Lambdas, primeiro na **captura** e depois na **gravação**.

---

## Checklist final

- [ ] Passo 1: TTL (`ttl`) e PITR ativados
- [ ] Passo 2: `TABLE_NAME` na gravação
- [ ] Passo 3: `TABLE_NAME` e `TTL_DIAS` na captura
- [ ] Passo 4: `CAPTURADA` com mensagem leve (pk/sk)
- [ ] Passo 5: item com status **`DELIVERED`** (print)
- [ ] Passo 6: segundo teste deu `DUPLICADA`
- [ ] Passo 7: tfvars atualizado nos dois repos
- [ ] Avisar o Well: tabela criada pelo console e ligada nas duas Lambdas em DEV
