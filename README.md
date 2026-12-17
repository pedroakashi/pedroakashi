# Corrigir `subnet ... is out of IP addresses` (`obterdadoscurvav2` em DEV)

**Erro no `deploy-infra-terraform` → Execute Terraform IAC - apply:**
```
Error: creating Lambda Function (obterdadoscurvav2): operation error Lambda: CreateFunction,
StatusCode: 400, InvalidParameterValueException:
The subnet subnet-0202984f4591ab224 is out of IP addresses.
```

**Boa notícia:** o log group, o SG e a role da v2 **passaram**. O conflito de nome com a Lambda antiga está resolvido. Agora falta só a rede.

**Causa:** a `subnet-0202984f4591ab224` é a **`VPC-PRODUCT-PRIVATE-1-C`**, sem IP livre (o mesmo problema que já tivemos na captura antiga e na gravação). O tfvars de DEV do repo novo ainda está com a zona **`1c`**.

**Sub-redes de DEV (VPC `vpc-0b3f3fd41c3639a25`):**

| Sub-rede | ID | Zona | IP livre? |
|---|---|---|---|
| `VPC-PRODUCT-PRIVATE-1-A` | — | `sa-east-1a` | ❌ |
| `VPC-PRODUCT-PRIVATE-1-B` | `subnet-0624e91ad8d912053` | `sa-east-1b` | ⚠️ quase nada (é a que as Lambdas usam hoje) |
| `VPC-PRODUCT-PRIVATE-1-C` | `subnet-0202984f4591ab224` | `sa-east-1c` | ❌ (o erro de agora) |
| `PRIVATESUBNET-EKS-ECS-1A/1B/1C` | ex.: `subnet-0c140c61a11f789c3` (1B) | — | ✅ ~16 mil |
| `TGW-NAO-UTILIZAR-*` | — | — | 🚫 não usar |

---

## PASSO 1: Deixar só a zona `1b` no tfvars de DEV

**Por quê:** a Lambda cria uma placa de rede em **cada** zona listada. Com `1c` na lista, ela tenta pegar IP na `1-C` e falha. Com só `1b`, usa a `VPC-PRODUCT-PRIVATE-1-B`, onde a captura e a gravação já rodam.

1. VS Code → repo **novo** `itau-mx3-app-obterdadoscurva` (confira o título da janela).
2. Abra `infra` → `inventories` → `dev` → **`terraform.tfvars`**.
3. **Ctrl+F** → `availability_zones`.
4. Troque a linha:
   ```hcl
   availability_zones = ["sa-east-1b", "sa-east-1c"]
   ```
   por:
   ```hcl
   availability_zones = ["sa-east-1b"]
   ```
   > Se estiver com `"sa-east-1a"` também, tire. Tem que ficar **só** `["sa-east-1b"]`.
5. Confira no mesmo arquivo: `function_name = "obterdadoscurvav2"`.
6. **Ctrl+S**.

> **Não mexa** no `infra/inventories/hom/terraform.tfvars`: em HOM as 3 zonas têm IP.

---

## PASSO 2: Subir

1. **GitHub Desktop** → **Current repository** = `itau-mx3-app-obterdadoscurva`.
2. **Current branch**:
   - PR da sua branch **ainda aberto** → continue nela;
   - PR **já mergeado** → **`develop`** → **Fetch origin** / **Pull origin** → **New branch** `feature/dev-v2-zona-1b` → **Create branch**.
3. Aba **Changes** → marque **só** `infra/inventories/dev/terraform.tfvars`.
4. **Summary:**
   ```
   DEV: obterdadoscurvav2 só na zona 1b (1c sem IP)
   ```
5. **Commit to <branch>** → **Push origin** / **Publish branch**.
6. Branch nova: **Create Pull Request** → **base:** `develop` ← **compare:** `feature/dev-v2-zona-1b` → **Create pull request**.
7. **1-[FEAT] Build & PR** verde → **Merge pull request** → **Confirm merge**.
8. **Actions** → **2-[DEV] Build & Deploy** → job de infra → **Execute Terraform IAC - apply**.

---

## PASSO 3: Ler o resultado do deploy

No log do **apply**, use **Search logs**:

| Procure | Resultado | Significa | Próximo |
|---|---|---|---|
| `aws_lambda_function.this: Creation complete` | Apareceu | **Deu certo** ✅ | `POS_DEPLOY_OBTERDADOSCURVAV2_DEV.md` |
| `out of IP addresses` com `subnet-0624e91ad8d912053` | Apareceu | A `1-B` também está sem IP | **PASSO 4** |
| `out of IP addresses` com `subnet-0202984f4591ab224` | Apareceu | A `1c` ainda está no tfvars | Refaça o PASSO 1 (o commit/merge pegou?) |
| Outro erro | — | — | Me mande o print |

---

## PASSO 4: Só se a `1-B` também estiver sem IP

**Por quê pode acontecer:** cada combinação **sub-rede + SG** precisa de **um IP próprio**. As Lambdas antigas já têm o delas; a v2 tem **SG novo** (`obterdadoscurvav2-lambda-sg`) e precisa de mais um IP na `1-B`. No dia 15 a `1-B` já não tinha IP para o EFS (por isso o destino de montagem foi para a `PRIVATESUBNET-EKS-ECS-1B`).

**Não tente outras sub-redes pelo console** e **não use as `TGW-NAO-UTILIZAR-*`**. As saídas são:

### Opção A: Destroy do repo antigo (libera o IP da Lambda antiga)

Com o **OK do Well**, siga o `DEPLOY_DEV_JA_EXISTE_OBTERDADOSCURVA.md` (Passos 1 e 2: destroy do repo `itau-mx3-app-lambdacurvaobterdadoscurva`). A AWS libera a placa de rede da antiga na `1-B` (pode levar de alguns minutos até ~20 min) e depois:
- **Actions** do repo novo → **2-[DEV] Build & Deploy** → **Re-run all jobs**.

### Opção B: Pedir ao Well rede com IP para as Lambdas de DEV

Vale para a v2 e para **qualquer Lambda nova** do time em DEV. Mensagem pronta:

> Oi, Well! O deploy da `obterdadoscurvav2` (repo novo da captura) em DEV falhou com `out of IP addresses`: as sub-redes `VPC-PRODUCT-PRIVATE-1-A/1-B/1-C` (`subnet-0624e91ad8d912053`, `subnet-0202984f4591ab224`) estão sem IP livre, e cada Lambda nova com SG próprio precisa de um IP. As `PRIVATESUBNET-EKS-ECS-1A/1B/1C` (mesma VPC `vpc-0b3f3fd41c3639a25`) têm ~16 mil IPs livres.
> Tem como o módulo da Lambda usar essas sub-redes em DEV (ex.: uma variável de `subnet_ids` ou filtro por tag), ou liberar IP nas `VPC-PRODUCT-PRIVATE`? Outra saída seria fazer o destroy do repo antigo da captura (`itau-mx3-app-lambdacurvaobterdadoscurva`) em DEV, que libera o IP da Lambda antiga.

---

## Checklist

- [ ] PASSO 1: `availability_zones = ["sa-east-1b"]` só no tfvars de **DEV**
- [ ] PASSO 2: commit + PR + merge
- [ ] PASSO 3: `aws_lambda_function.this: Creation complete`
- [ ] (Se precisou) PASSO 4: destroy do antigo com OK do Well **ou** rede com IP pelo Well
- [ ] Depois: `POS_DEPLOY_OBTERDADOSCURVAV2_DEV.md` (layer, variáveis, testes)
