# DEV: colocar a `obterdadoscurvav2` na sub-rede `PRIVATESUBNET-EKS-ECS-1B`

**Situação:** as 3 sub-redes `VPC-PRODUCT-PRIVATE` estão com **0 IP livre**, e a v2 (SG novo) precisa de um IP novo. As `PRIVATESUBNET-EKS-ECS` têm ~16 mil IPs livres e **podem** ser usadas (só as `TGW-NAO-UTILIZAR-*` são proibidas).

**Achado:** o `infra/variables.tf` do repo novo já tem a variável **`custom_subnet_ids`** ("List of subnets to connect your lambda to", padrão `[]`). Com ela dá para escolher a sub-rede **pelo tfvars**, sem depender do Well.

| | DEV | HOM |
|---|---|---|
| `custom_subnet_ids` | `["subnet-0c140c61a11f789c3"]` (EKS-ECS-1B) | **não colocar** (fica `[]`: o módulo escolhe como sempre) |
| `availability_zones` | `["sa-east-1b"]` | não muda |

**Sub-rede escolhida:**

| Nome | ID | Zona | IPs livres |
|---|---|---|---|
| `PRIVATESUBNET-EKS-ECS-1B` | **`subnet-0c140c61a11f789c3`** | `sa-east-1b` | 16321 |

> Por que a 1B: é a mesma zona onde a captura e a gravação já rodam, e é a mesma sub-rede do destino de montagem do EFS (que já funciona com a gravação).

---

## PASSO 1: Ver se o `main.tf` repassa a variável para o módulo

**Por quê:** a variável existir no `variables.tf` não basta. O `main.tf` precisa **entregar** o valor para o `module "lambda"`. Na sua busca por `subnet`, só o `variables.tf` apareceu, então provavelmente essa linha **não existe** no `main.tf`.

1. VS Code → abra **`infra/main.tf`**.
2. **Ctrl+F** → `custom_subnet_ids`.
3. Resultado:
   - **Achou** uma linha `custom_subnet_ids = var.custom_subnet_ids` dentro do `module "lambda" { ... }` → **pule para o PASSO 3**.
   - **Não achou** → **PASSO 2**.

---

## PASSO 2: Repassar a variável no `main.tf`

1. No `infra/main.tf`, **Ctrl+F** → `module "lambda"`.
2. Dentro das chaves desse bloco, ache a linha do `availability_zones` (ou do `timeout`/`memory_size` que colocamos antes).
3. Logo **abaixo** dela, acrescente:

### `infra/main.tf` (dentro do `module "lambda" { ... }`)
```hcl
  custom_subnet_ids  = var.custom_subnet_ids
```

Exemplo de como fica (o seu bloco tem mais linhas; só a última é nova):
```hcl
module "lambda" {
  ...
  availability_zones = var.availability_zones
  timeout            = var.timeout
  memory_size        = var.memory_size
  custom_subnet_ids  = var.custom_subnet_ids
  ...
}
```

4. **Ctrl+S**.

> **Atenção:** a linha vai **dentro** do `module "lambda"`, não no fim do arquivo nem em outro `module`.
> Como o padrão da variável é `[]`, **HOM não muda nada**: sem valor no tfvars de HOM, o módulo continua escolhendo a sub-rede como antes.

---

## PASSO 3: tfvars de DEV

1. Abra **`infra/inventories/dev/terraform.tfvars`**.
2. Confira/ajuste a linha das zonas:
   ```hcl
   availability_zones = ["sa-east-1b"]
   ```
3. Logo **abaixo** dela, acrescente:

### `infra/inventories/dev/terraform.tfvars`
```hcl
custom_subnet_ids  = ["subnet-0c140c61a11f789c3"]   # PRIVATESUBNET-EKS-ECS-1B: as VPC-PRODUCT-PRIVATE estão sem IP
```

4. Confira também: `function_name = "obterdadoscurvav2"`.
5. **Ctrl+S**.

> **Não** coloque `custom_subnet_ids` no tfvars de **HOM**.
> **Nunca** use IDs das `TGW-NAO-UTILIZAR-*` (`subnet-0b8da22e5d5098085`, `subnet-0a607229f34599384`, `subnet-0d69716b58293d4df`).

---

## PASSO 4: Testes locais

Terminal, na raiz do repo:
```
python -m pytest app\tests -q
```
Esperado: `54 passed` (o Terraform não entra nos testes; é só para garantir que nada quebrou).

---

## PASSO 5: Subir

1. **GitHub Desktop** → repo `itau-mx3-app-obterdadoscurva` → **Current branch**:
   - PR da sua branch **aberto** → continue nela;
   - PR **mergeado** → **`develop`** → **Pull origin** → **New branch** `feature/dev-v2-subnet-eks` → **Create branch**.
2. **Changes** → marque **só**:
   - `infra/main.tf` (se fez o PASSO 2)
   - `infra/inventories/dev/terraform.tfvars`
3. **Summary:**
   ```
   DEV: obterdadoscurvav2 na PRIVATESUBNET-EKS-ECS-1B (custom_subnet_ids)
   ```
4. **Commit** → **Push origin** / **Publish branch** → PR para **`develop`** → **1-[FEAT] Build & PR** verde → **Merge**.

---

## PASSO 6: Ler o deploy

**Actions** → **2-[DEV] Build & Deploy** → job de infra → **Execute Terraform IAC - apply** → **Search logs**:

| Procure | Esperado / significado | O que fazer |
|---|---|---|
| `aws_lambda_function.this: Creation complete` | ✅ Lambda criada | Passo 7 |
| `subnet-0c140c61a11f789c3` | Aparece na config da Lambda | ok |
| `Unsupported argument` + `custom_subnet_ids` | O **módulo** não aceita essa entrada (a variável é só do template) | Tire a linha do `main.tf`, me mande o print; aí o caminho é o Well ou o destroy do repo antigo |
| `out of IP addresses` com `subnet-0624e91ad8d912053` | O módulo **ignorou** o `custom_subnet_ids` e voltou para a `VPC-PRODUCT-PRIVATE-1-B` | Print: conferir o PASSO 2 |
| `security group ... and subnet ... belong to different networks` | Não deve acontecer (mesma VPC) | Print |

---

## PASSO 7: Primeiro teste (é ele que valida a rota)

**Por quê:** as `EKS-ECS` usam **outra tabela de rotas** (`rtb-08a6b120ed7d4309c` na 1B) que a `VPC-PRODUCT-PRIVATE` (`rtb-03902220c46a3517e`). O deploy passar não garante que a Lambda **alcança** o STS e o IM8 por ela. O teste mostra.

1. Faça os Passos 1 a 5 do **`POS_DEPLOY_OBTERDADOSCURVAV2_DEV.md`** (layer do CA, variáveis, permissões).
2. No **Passo 4** de lá (rede), o esperado agora é: **Sub-redes** = `subnet-0c140c61a11f789c3` (`sa-east-1b`).
3. Faça o **teste de captura** (Passo 6 de lá).

| Resultado | Significa | O que fazer |
|---|---|---|
| `CAPTURADA` ou `DUPLICADA` | A rota da EKS-ECS alcança STS, IM8, DynamoDB e SQS ✅ | Seguir com o Passo 7 de lá (DELIVERED) |
| `Task timed out` / erro de conexão no **STS** ou **IM8** | A rota da EKS-ECS **não** chega na rede interna | Print para o Well (mensagem abaixo) |
| Timeout só no **DynamoDB/SQS/Secrets** | Falta rota/endpoint para os serviços da AWS | Print para o Well |

### Mensagem para o Well (só se der timeout)

> Oi, Well! Para contornar a falta de IP nas `VPC-PRODUCT-PRIVATE` (as 3 com 0 IP), coloquei a `obterdadoscurvav2` em DEV na `PRIVATESUBNET-EKS-ECS-1B` (`subnet-0c140c61a11f789c3`) via `custom_subnet_ids`. O deploy passou, mas a Lambda dá timeout ao chamar o <STS / IM8>. Essa sub-rede usa a tabela de rotas `rtb-08a6b120ed7d4309c` (a das `VPC-PRODUCT-PRIVATE` é a `rtb-03902220c46a3517e`). Ela tem rota para a rede interna? Se não, qual sub-rede você recomenda para Lambdas novas em DEV?

---

## Checklist

- [ ] PASSO 1/2: `custom_subnet_ids = var.custom_subnet_ids` dentro do `module "lambda"`
- [ ] PASSO 3: tfvars de **DEV** com `custom_subnet_ids = ["subnet-0c140c61a11f789c3"]` e `availability_zones = ["sa-east-1b"]`
- [ ] HOM **sem** `custom_subnet_ids`
- [ ] PASSO 4: `54 passed`
- [ ] PASSO 5: commit + PR + merge
- [ ] PASSO 6: `aws_lambda_function.this: Creation complete`
- [ ] PASSO 7: `POS_DEPLOY_OBTERDADOSCURVAV2_DEV.md` + teste `CAPTURADA`/`DUPLICADA`
