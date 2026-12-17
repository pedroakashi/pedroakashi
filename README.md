# DEV: subir a captura com outro nome (`obterdadoscurvav2`) sem destroy

**Problema:** o deploy do repo novo em DEV falha com `already exists` (log group, SG) e a role aparece como **"Recurso de outro repositório"**, porque a Lambda `obterdadoscurva` de DEV pertence ao repo antigo `itau-mx3-app-lambdacurvaobterdadoscurva`.

**Contorno:** em **DEV**, dar outro nome para a Lambda do repo novo. O log group, o SG e a role saem do nome da função, então o Terraform cria tudo novo e não esbarra no repo antigo.

| | DEV | HOM |
|---|---|---|
| Nome da Lambda | **`obterdadoscurvav2`** | `obterdadoscurva` (não muda: lá não existe a antiga) |
| Tabela | `murex-curves-capture-dev` (a mesma) | `murex-curves-capture-hom` |
| Fila | `murex-curves-queue-dev` (a mesma) | `murex-curves-queue-hom` |

**O que NÃO muda:** a gravação (`gravardadosmurexuruguai`), a fila, a tabela, o secret, o bucket e o EFS. A captura não tem gatilho de entrada em DEV: ela só **publica** na fila e **grava** na tabela pelo que está no tfvars.

> A Lambda antiga `obterdadoscurva` continua em DEV até o destroy do repo antigo (depois, com o OK do Well). **Teste só a nova** para não ter as duas publicando na fila.

---

## PASSO 1: Descobrir onde o nome aparece no `infra`

1. VS Code → repo **novo** `itau-mx3-app-obterdadoscurva`.
2. **Ctrl+Shift+F** (busca em todos os arquivos).
3. No campo de busca: `obterdadoscurva`.
4. Clique nos **`...`** abaixo da busca → em **files to include** digite: `infra`
5. Anote cada arquivo e linha que aparecer e classifique pela tabela:

| Onde aparece | Exemplo | Mexer? |
|---|---|---|
| `infra/inventories/dev/terraform.tfvars` → `function_name` | `function_name = "obterdadoscurva"` | **Sim** (Passo 2) |
| `infra/inventories/hom/...` ou `prod/...` | qualquer | **Não** |
| `main.tf` / `variables.tf` / pasta `iamsr` com o nome **escrito à mão** | `"role-obterdadoscurva-iamsr"`, `name = "obterdadoscurva-lambda-sg"` | **Sim, mas com cuidado** (Passo 3) |
| `main.tf` montando com variável | `"role-${var.function_name}-iamsr"` | **Não** (já segue o `function_name`) |
| Tags do Datadog (`fluxo`, `service`, `repo_url`) | `"fluxo" = "obterdadoscurva"` | **Não** (só rótulo) |

> **📸 Me mande o print do resultado da busca** antes do Passo 3. Se o nome da role estiver fixo, eu te passo a troca exata.

---

## PASSO 2: `infra/inventories/dev/terraform.tfvars`

Troque **só** esta linha:

```hcl
function_name      = "obterdadoscurva"
```

por:

```hcl
function_name      = "obterdadoscurvav2"
```

E confira, no mesmo arquivo:

```hcl
availability_zones = ["sa-east-1b"]
```

e dentro do `environment_variables`:

```hcl
  "FILA_CURVAS_URL"      = "https://sqs.sa-east-1.amazonaws.com/338890946726/murex-curves-queue-dev",
  "TABLE_NAME"           = "murex-curves-capture-dev",
  "TTL_DIAS"             = "90",
  "CAPITALIZACAO"        = "exponencial",
```

> Em DEV a `1a` e a `1c` estão sem IP: tem que ser **só** `["sa-east-1b"]`.
> **Não** mexa no `infra/inventories/hom/terraform.tfvars`: em HOM o nome continua `obterdadoscurva`.

---

## PASSO 3: Só se o Passo 1 achou nome fixo no `main.tf` ou no `iamsr`

**Não altere antes de me mandar o print do Passo 1.** Dependendo de como o arquivo está, trocar o nome fixo muda também o nome em **HOM**, e lá não precisa.

O caminho seguro, se a role estiver fixa, é trocar o texto fixo pela variável, por exemplo:

```hcl
"role-obterdadoscurva-iamsr"
```

vira:

```hcl
"role-${var.function_name}-iamsr"
```

Assim em DEV fica `role-obterdadoscurvav2-iamsr` e em HOM continua `role-obterdadoscurva-iamsr`.

---

## PASSO 4: Subir

1. **GitHub Desktop** → repo **novo** → **Current branch**:
   - se o PR da `feature/hom-obterdadoscurva` **ainda não** foi mergeado: use ela;
   - se **já** foi mergeado: **`develop`** → **Pull origin** → **New branch** `feature/dev-obterdadoscurvav2` (base: `develop`).
2. Em **Changes**: o `infra/inventories/dev/terraform.tfvars` (e o arquivo do Passo 3, se mexeu).
3. **Summary**: `DEV: lambda obterdadoscurvav2 (convivência com o repo antigo)` → **Commit** → **Push origin** / **Publish branch**.
4. PR para a **`develop`** → **1-[FEAT] Build & PR** verde → **Merge**.
5. Acompanhe o **2-[DEV] Build & Deploy**. No **Execute Terraform IAC - apply**, esperado:
   - `aws_cloudwatch_log_group.this: Creation complete` (`/aws/lambda/obterdadoscurvav2`)
   - `aws_security_group.this[0]: Creation complete` (`obterdadoscurvav2-lambda-sg`)
   - IAMSR: role **`role-obterdadoscurvav2-iamsr`** com **Dono** = o repo **novo** (`itau-mx3-app-obterdadoscurva`), e **não** "Recurso de outro repositório"
   - `aws_lambda_function...: Creation complete`

---

## PASSO 5: Depois do deploy (DEV, conta `338890946726`)

### 5.1. Layer do CA (obrigatório)
1. **Lambda** → **Funções** → **`obterdadoscurvav2`** → **Código** → **Camadas** → **Adicionar uma camada**.
2. **Especificar um ARN** → cole:
   ```
   arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15
   ```
3. **Verificar** → **Adicionar**.

### 5.2. Variáveis
**Configuração** → **Variáveis de ambiente**:

| Chave | Valor |
|---|---|
| `FILA_CURVAS_URL` | `https://sqs.sa-east-1.amazonaws.com/338890946726/murex-curves-queue-dev` |
| `TABLE_NAME` | `murex-curves-capture-dev` |
| `URLSts` | `https://des-sts-int.mbi.cloud.ihf` |

### 5.3. Teste (eventos de teste são por função: crie de novo na `obterdadoscurvav2`)
1. **`obterdadoscurvav2`** → **Testar** → **Criar novo evento** → nome `v2-usd-1012` → cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2305",
        "nome_curva": "USD_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-17T16:00:00Z"
      }
    }
  }
]
```

2. **Salvar** → **Testar** → **Detalhes**. Esperado: `"CAPTURADA"` (ou `"DUPLICADA"`, se essa curva/data já foi entregue: **também prova** que a v2 lê a tabela e o IM8).
3. Se deu `CAPTURADA`: espere 1 minuto → **DynamoDB** → `murex-curves-capture-dev` → item com o `pk`/`sk` do resultado → `status` = **`DELIVERED`** (a gravação continua funcionando igual).

---

## PASSO 6: Avisar o Well

> Oi, Well! Para não precisar destruir a `obterdadoscurva` de DEV agora, subi a captura do repo novo em DEV com o nome `obterdadoscurvav2` (a antiga ainda é do repo `itau-mx3-app-lambdacurvaobterdadoscurva`). Ela usa a mesma tabela e a mesma fila; a gravação não mudou. Em HOM o nome continua `obterdadoscurva`.
> Quando você puder, combinamos o destroy do repo antigo em DEV para ficar só a v2.

---

## Se der erro

| Onde | O que aparece | O que fazer |
|---|---|---|
| Deploy | Role ainda `Recurso de outro repositório` | O nome da role está fixo: Passo 3 (me mande o print) |
| Deploy | `already exists` de outro recurso | Ele tem nome fixo no `infra`: me mande o print com o nome |
| Deploy | `out of IP addresses` | `availability_zones = ["sa-east-1b"]` (Passo 2) |
| Teste | `Could not find a suitable TLS CA certificate bundle` | Layer do CA (5.1) |
| Teste | `AccessDenied` no Secrets Manager | O secret pode ter política só para a role antiga: print para o Well |
| Teste | `AccessDenied` na fila ou na tabela | Policy do repo novo: confira os 4 blocos (`ControleCurvasDynamoDB`, `LerCredenciaisDeCurvas`, `DecifrarSegredoEFila`, `PublicarNaFilaDeCurvas`) |

---

## Checklist

- [ ] Passo 1: busca por `obterdadoscurva` no `infra` (📸)
- [ ] Passo 2: `function_name = "obterdadoscurvav2"` só no tfvars de DEV + `["sa-east-1b"]`
- [ ] Passo 3: nome fixo trocado pela variável (só se precisou)
- [ ] Passo 4: deploy de DEV verde, role com dono = repo novo
- [ ] Passo 5: layer + variáveis + teste `CAPTURADA`/`DUPLICADA`
- [ ] Passo 6: Well avisado
- [ ] Depois: destroy do repo antigo em DEV (com OK do Well)
