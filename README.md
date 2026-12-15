# Passo 5.3: Fluxo real até o EFS

**Fluxo:** `obterdadoscurva` (IM8 + taxa) → DynamoDB → fila SQS → `gravardadosmurexuruguai` → XML no EFS (`/mnt/murex`)

**Já feito:** EFS montado na gravação, `DESTINO = efs`, 5.1 e 5.2 ok.

| Etapa | Onde | O que esperar |
|---|---|---|
| 1 | Lambda `obterdadoscurva` | `CAPTURADA` |
| 2 | DynamoDB | `DELIVERED` com arquivo em `/mnt/murex/` |
| 3 | SQS | DLQ = 0 |

---

## 1. Rodar a captura

1. Na **barra de pesquisa** do topo do console, digite **`Lambda`** → clique em **Lambda**.
2. Menu da esquerda → **Funções** → clique em **`obterdadoscurva`**.
3. Clique na aba **Testar**.
4. Marque **Criar novo evento**.
5. **Nome do evento**: `efs-usd-0912`
6. **Compartilhamento do evento**: Privado
7. Apague tudo da caixa **JSON do evento** e cole o **evento A**:

**Evento A: USD 09/12**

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

8. Clique em **Salvar** → depois em **Testar**.
9. No quadro verde **"Executando a função: bem-sucedida"**, clique em **Detalhes**.
10. Em `resultados[0]`, confira:

| Campo | Esperado |
|---|---|
| `status` | **`CAPTURADA`** |
| `pk` | `CURVE#2305#20261209` |
| `sk` | `EVENT#2026-12-15T17:00:00Z` |
| `enviada_fila` | `true` |

- Deu **`CAPTURADA`**: anote o `pk` e o `sk` e vá para a **Etapa 2**.
- Deu **`DUPLICADA`** ou **`ERRO`**: faça o **evento B**, abaixo.

---

### Evento B (só se o A não deu `CAPTURADA`)

Mesmo caminho: **Testar** → **Criar novo evento** → **Nome do evento**: `efs-usd-1012` → cole:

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

**Salvar** → **Testar** → esperado **`CAPTURADA`**, com `pk` = `CURVE#2305#20261210`.

- Deu **`DUPLICADA`** ou **`ERRO`**: faça o **evento C**.

---

### Evento C (só se o B não deu `CAPTURADA`)

**Testar** → **Criar novo evento** → **Nome do evento**: `efs-itlup-0912` → cole:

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

**Salvar** → **Testar** → esperado **`CAPTURADA`**, com `pk` = `CURVE#6475#20261209`.

> Se os três derem `DUPLICADA` ou `ERRO`: pare e me mande o print. A gente escolhe outra data.

---

## 2. Conferir no DynamoDB

1. **Espere 1 minuto.** A gravação roda sozinha pela fila.
2. Na **barra de pesquisa** do topo, digite **`DynamoDB`** → clique em **DynamoDB**.
3. Menu da esquerda → **Tabelas** → clique em **`murex-curves-capture-dev`**.
4. Clique no botão **Explorar itens da tabela** (canto superior direito).
5. Marque **Consulta**.
6. No campo **pk**, cole o `pk` da Etapa 1:

| Evento que deu certo | pk |
|---|---|
| A | `CURVE#2305#20261209` |
| B | `CURVE#2305#20261210` |
| C | `CURVE#6475#20261209` |

7. Clique em **Executar**.
8. Clique no item com **sk** = **`EVENT#2026-12-15T17:00:00Z`**.
9. **Só olhe.** Se abrir a tela de edição, clique em **Cancelar**.
10. Confira:

| Atributo | Esperado |
|---|---|
| `status` | **`DELIVERED`** |
| `deliveredFile` | começa com **`/mnt/murex/`** ✅ |
| `deliveredBytes` | um número (alguns milhares) |
| `templateSource` | começa com `s3://mx3-murex-curvas-dev/templates/` |

**Nome do arquivo esperado em `deliveredFile`:**

| Evento | deliveredFile |
|---|---|
| A | `/mnt/murex/USD_KLm0_RM01_20261209_v1_20261215T170000Z.xml` |
| B | `/mnt/murex/USD_KLm0_RM01_20261210_v1_20261215T170000Z.xml` |
| C | `/mnt/murex/ITLUP_KLm0_RM01_20261209_v1_20261215T170000Z.xml` |

11. **📸 Print** do item.

**Se o `status` não for `DELIVERED`:**

| Status | O que fazer |
|---|---|
| `QUEUED` ou `TRANSFORMING` | Espere mais 1 minuto e clique em **Executar** de novo |
| `ERROR` | Leia o atributo **`lastError`** e me mande o print |

---

## 3. Conferir a DLQ

1. Na **barra de pesquisa** do topo, digite **`SQS`** → clique em **Simple Queue Service**.
2. Na lista de filas, olhe a linha **`murex-curves-queue-dev-dlq`**.
3. A coluna **Mensagens disponíveis** tem que estar **0**. ✅

> **Não** clique em **"Enviar e receber mensagens"** → **"Pesquisar mensagens"** na fila principal (`murex-curves-queue-dev`). Isso tira a mensagem do caminho da gravação.

---

## Se der erro

| Onde | O que aparece | O que fazer |
|---|---|---|
| Etapa 1 | `DUPLICADA` | Curva/data já entregue: próximo evento (B ou C) |
| Etapa 1 | `ERRO` com Internal Server Error | IM8 sem pontos para essa data: próximo evento |
| Etapa 2 | `ERROR` com `lastError` de EFS / timeout | Confira na gravação: **Configuração** → **Sistemas de arquivos** (EFS em `/mnt/murex`) e `DESTINO = efs` |
| Etapa 2 | `deliveredFile` começa com `s3://` | `DESTINO` voltou para `s3`: troque para `efs` |
| Etapa 3 | Mensagem na DLQ | Me mande o print do `lastError` do item no DynamoDB |

---

## Checklist

- [ ] Etapa 1: `CAPTURADA` (📸)
- [ ] Etapa 2: `DELIVERED` com `deliveredFile` em `/mnt/murex/...` (📸)
- [ ] Etapa 3: DLQ = 0
- [ ] Depois: avisar o Well (Passo 6 do `CONTINUAR_EFS_POS_DEPLOY.md`)
