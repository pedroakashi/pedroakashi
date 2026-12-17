# Corrigir `InvalidBucketName ACCOUNT_ID_DEV-statefile-terraform` (`obterdadoscurva`)

**Erro no job `app / ci-infra-terraform / terraform` → Setup Terraform Backend:**
```
An error occurred (InvalidBucketName) when calling the CreateBucket operation: The specified bucket is not valid.
Bucket Backend: ACCOUNT_ID_DEV-statefile-terraform
NoSuchBucket ... PutBucketVersioning / PutBucketPolicy
```

**Causa:** o `.iupipes.yml` do repo novo ainda está com o texto do template **`ACCOUNT_ID_DEV`** no lugar do número da conta. A esteira monta o nome do bucket do Terraform com esse valor (`<conta>-statefile-terraform`) e o nome fica inválido.

**Correção:** colocar as contas reais no bloco `deploy:` do `.iupipes.yml` (arquivo na **raiz** do repo).

---

## Passo 1: Bloco `deploy:` do `.iupipes.yml`

1. VS Code → abra o **`.iupipes.yml`** da **raiz** do repo (fora da pasta `app`).
2. Ache o bloco que começa com `deploy:` (vai ter `ACCOUNT_ID_DEV`, `ACCOUNT_ID_HOM`, `ACCOUNT_ID_PROD` ou parecido).
3. Selecione **do `deploy:` até a última linha de `region` do `prod`** → **Delete**.
4. No lugar, cole (pelo botão **Copiar** do bloco):

```yaml
deploy:
  aws:
    dev:
      account: "338890946726"   # Tesourariamurex-dev
      region:  "sa-east-1"      # Região utilizada para deploy
    hom:
      account: "494148151653"   # Tesourariamurex-hom
      region:  "sa-east-1"      # Região utilizada para deploy
    prod:
      account: "140871378767"   # Tesourariamurex-prod
      region:  "sa-east-1"      # Região utilizada para deploy
```

5. **Ctrl+S**.

**Conferir:**
- `deploy:` fica **colado na margem esquerda** (sem espaço antes), igual aos outros blocos (`build:`, `infra:`...).
- Indentação com **espaços** (2 por nível), nunca Tab.
- As contas são as **mesmas** do `.iupipes.yml` da `obterdadospreco` / da gravação (abra o de um deles e compare).

---

## Passo 2: Procurar outros textos do template no mesmo arquivo

Ainda no `.iupipes.yml`: **Ctrl+F** e procure, um por vez:

| Procurar | Se achar |
|---|---|
| `ACCOUNT_ID` | Não pode sobrar nenhum: troque pela conta do Passo 1 |
| `TROCAR` | Copie o valor do mesmo campo do `.iupipes.yml` da `obterdadospreco` (ex.: `nome-aws`) |
| `<` | Algum campo ainda com `<...>`: me mande o print |

Confira também estes campos (compare com o `.iupipes.yml` da gravação, que já passou na esteira):

| Bloco | Campo | Valor esperado |
|---|---|---|
| `build` | `working-directory` | `'app'` |
| `build` | `requirement-path` | `'requirements.txt'` |
| `test` | `working-directory` | `'app'` |
| `test` | `requirement-path` | `'requirements-tests.txt'` |
| `infra.terraform` | `working-directory` | `'infra/'` |
| `security.fortify` | `sigla-app` | a Sigla-App **deste** repo (não mexa se já estiver preenchida) |

---

## Passo 3: Subir na mesma branch do PR

1. **GitHub Desktop** → **Current branch** = `feature/hom-obterdadoscurva` (**não** a `develop`).
2. Em **Changes**, marque o `.iupipes.yml`.
3. **Summary**: `contas AWS no .iupipes.yml` → **Commit to feature/hom-obterdadoscurva**.
4. **Push origin**.
5. No GitHub → o PR → acompanhe o **1-[FEAT] Build & PR**: o **Setup Terraform Backend** tem que mostrar `Bucket Backend: 338890946726-statefile-terraform`.

---

## Se der erro

| O que aparece | O que fazer |
|---|---|
| Ainda `ACCOUNT_ID_...` no log | O arquivo editado não foi o da raiz, ou não foi commitado: confira em **Changes** |
| Erro de YAML / `mapping values are not allowed` | Indentação errada no `deploy:`: refaça o Passo 1 pelo botão **Copiar** |
| `AccessDenied` no `CreateBucket` / `Assume Role` | Permissão da esteira na conta: me mande o print |
| `already exists` (Lambda, role, policy) no plan/apply | Recurso do repo antigo ainda existe em DEV: me mande o print (não apague nada sem o Well) |
| `17513` Sigla-App associada a outro repositório | Sigla-App do `fortify` já usada por outro repo: confira com quem cadastrou |

---

## Checklist

- [ ] `deploy:` com `338890946726` / `494148151653` / `140871378767`
- [ ] Nenhum `ACCOUNT_ID` nem `TROCAR` sobrando no `.iupipes.yml`
- [ ] Commit + push na `feature/hom-obterdadoscurva`
- [ ] **Setup Terraform Backend** verde com `338890946726-statefile-terraform`
