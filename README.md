# `.iupipes.yml` da `obterdadoscurva`: o que ainda falta

O bloco `deploy:` ficou **certo** (338890946726 / 494148151653 / 140871378767). ✅

Ainda tem **texto do template** em 3 lugares:

| Linha | Campo | Está | Tem que ser |
|---|---|---|---|
| 29 | `aws-tech-team-email` | `EMAIL@itau-unibanco.com.br` | `CRTRTProdOpsNovosProdutos@correio.itau.com.br` |
| 30 | `aws-owner-contact-email` | `EMAIL@itau-unibanco.com.br` | `CRTRTProdOpsNovosProdutos@correio.itau.com.br` |
| 55 | `sigla-app` | `APP_CODE` | a Sigla-App **deste** repo (ver 2.1) |
| 56 | `sigla` | `SIGLA` | `MX3` |
| 57 | `nome-aws` | `AWS_APP` | copiar da `obterdadospreco` (ver 2.2) |
| 58 | `produto-aws` | `ACCOUNT_NAME` | `Tesourariamurex` |
| 60–64 | `taac` | só `dev` | `dev` **e** `hom` (sem o `hom`, a ida para HOM pode falhar no TAAC) |

> Antes de tudo: o `requirements.txt` está com a **bolinha** de não salvo na aba. Clique nele → **Ctrl+S**.

---

## 1. Bloco `infra:` (substituir do `infra:` até o `destroy`)

```yaml
infra:
  terraform:
    version: "1.5.7"            # Versão do Terraform a ser utilizada
    working-directory: 'infra/' # Obrigatorio informar o Path de infraestrutura
    aws-statefile-acl: "private"
    aws-s3-data-retention: 0
    aws-s3-data-classification: "Interna"
    aws-tech-team-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    aws-owner-contact-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    destroy: "false"
```

---

## 2. Bloco `security:` (substituir do `security:` até o `produto-aws`)

**Antes de colar, troque os 2 valores marcados `TROCAR`:**

```yaml
security:
  fortify:
    environment-analyse: 'public_cloud' # Default: 'private_cloud'. Associado a instancia do fortify (Obrigatorio)
    sigla-app: 'TROCAR'                 # Sigla-App propria deste repositorio (Obrigatorio)
    sigla: 'MX3'                        # Sigla cadastrada no BOH (Obrigatorio)
    nome-aws: 'TROCAR'                  # Nome da aplicacao no BOH (Obrigatorio)
    produto-aws: 'Tesourariamurex'      # Nome da conta AWS (Obrigatorio)
```

### 2.1. `sigla-app`

É a Sigla-App **da `obterdadoscurva`** (cada repo tem a sua: a `obterdadospreco` é `MX3-L1001`, a gravação é `MX3-L1072`).
- Use **a mesma** que está no `sigla_app` do `datadog_configuration` do `infra/inventories/dev/terraform.tfvars` **deste** repo.
- Se lá estiver `MX3-O1000` e a esteira der **`17513` Sigla-App associada a outro repositório**, essa sigla já está presa a outro repo: confirme com quem cadastrou qual é a da captura. **Não** use a da `obterdadospreco` nem a da gravação.

### 2.2. `nome-aws`

Abra o `.iupipes.yml` da **`obterdadospreco`** → bloco `security` → `fortify` → copie o valor de **`nome-aws`** igual.

---

## 3. Bloco `taac:` (substituir do `taac:` até antes do `p4all:`)

```yaml
taac:
  dev:
    failOnError: false ##Em caso de teste com falha, o step do taac apresenta erro(fica vermelho)
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL" ##Tipo de maquina codebuild provisionado para executar o teste
  hom:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
```

O `p4all:` já está com `dev` e `hom`: não mexa.

---

## 4. Conferir

1. **Ctrl+F** no `.iupipes.yml` e procure, um por vez: `EMAIL@`, `APP_CODE`, `SIGLA'`, `AWS_APP`, `ACCOUNT`, `TROCAR`.
   - `ACCOUNT` só pode aparecer nas 3 linhas `account:` do `deploy`.
   - Os outros: **0 resultados**.
2. Indentação com **espaços** (2 por nível). Na barra de baixo do VS Code tem que estar **Spaces: 2**.
3. **Ctrl+S**.

---

## 5. Subir

1. **GitHub Desktop** → **Current branch** = `feature/hom-obterdadoscurva`.
2. Em **Changes**: `.iupipes.yml` e `app/requirements.txt`.
3. **Summary**: `iupipes: contas, emails, fortify e taac hom` → **Commit to feature/hom-obterdadoscurva**.
4. **Push origin** → acompanhe o **1-[FEAT] Build & PR** no PR.

---

## Se der erro

| O que aparece | O que fazer |
|---|---|
| `17513` Sigla-App associada a outro repositório | `sigla-app` errada ou já usada: ver 2.1 |
| Erro de YAML / `mapping values are not allowed` | Indentação: refaça o bloco pelo botão **Copiar** |
| Fortify / AppSec reclamando de `nome-aws` | Valor diferente do BOH: copie de novo da `obterdadospreco` (2.2) |
| `ACCOUNT_ID_...-statefile-terraform` | O `deploy:` voltou com texto do template: confira o commit |

---

## Checklist

- [ ] `requirements.txt` salvo
- [ ] `infra`: os 2 e-mails
- [ ] `security.fortify`: `sigla-app`, `sigla`, `nome-aws`, `produto-aws`
- [ ] `taac`: `dev` e `hom`
- [ ] Ctrl+F sem texto do template
- [ ] Commit + push na `feature/hom-obterdadoscurva`
