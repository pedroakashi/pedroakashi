# Preencher o `infra/inventories/dev/terraform.tfvars` (Lambda de captura)

Repositório: `itau-mx3-app-lambdacaptura-sftp`
Arquivo: `infra/inventories/dev/terraform.tfvars`

O template veio com **valores de exemplo** (`python-lambda-function`, `EMAIL@itau-unibanco.com.br`, `""`, `org-itau-dev-sigla-conta-servico`...). Todos precisam ser trocados antes de a pipeline conseguir subir a Lambda.

> **Dica principal:** abra lado a lado o **mesmo arquivo do repositório de curvas** (`infra/inventories/dev/terraform.tfvars`). Ele já está preenchido para a mesma conta, sigla e squad. Os campos marcados com 📋 abaixo você **copia de lá**.

---

## 1. Bloco "Configurações básicas" (linhas 4 a 17)

Troque as linhas 5 a 17 por isto, ajustando os campos 📋:

```hcl
function_name = "mx3-captura-sftp-dev"                                  # Nome da função Lambda
runtime       = "python3.12"
handler       = "lambda_function.lambda_handler"                        # NÃO mudar
description   = "Captura de arquivos recebidos via SFTP (FTF / Squad Hubble)"
account_name  = "COPIAR-DO-REPO-DE-CURVAS"                              # 📋
environment_variables = {
  "ENVIRONMENT"             = "DEV",
  "HUBBLE_ROLE_ARN"         = "arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role",
  "SFG_BUCKET_RECEIVE"      = "b2b-receive-dev",
  "SFG_PREFIX"              = "MX3",
  "BUCKET_ENTRADA"          = "mx3-sftp-entrada-dev",
  "TRANSFORMADORA_FUNCTION" = "mx3-transformadora-sftp-dev"
}
owner_team_email = "COPIAR-DO-REPO-DE-CURVAS"                           # 📋 e-mail do owner da conta
tech_team_email  = "COPIAR-DO-REPO-DE-CURVAS"                           # 📋 e-mail do time técnico
squad_id         = "COPIAR-DO-REPO-DE-CURVAS"                           # 📋
sigla            = "COPIAR-DO-REPO-DE-CURVAS"                           # 📋 provavelmente "mx3" ou "MX3": use exatamente como está lá
```

**Sobre os nomes:**

- `function_name`: se as Lambdas do repositório de curvas seguem outro padrão (ex.: sem o `-dev` no final, porque o módulo acrescenta sozinho), **siga o padrão delas**.
- Os nomes ficam **fixos daqui em diante**. Os mesmos valores aparecem em outros lugares:
  - `mx3-captura-sftp-dev`: a Lambda de captura (e o ARN da role dela vai no pedido à Hubble);
  - `mx3-transformadora-sftp-dev`: o `function_name` do repositório da transformadora (Etapa 3);
  - `mx3-sftp-entrada-dev`: o nome do bucket de entrada (Etapa 2/3).
- O `"VALIDATE" = "TRUE"` do template foi removido, porque o nosso código não usa. Se o `test_utils.py` ou algo em `app/src/` depender dele, deixe a linha.
- O `SFG_PREFIX` está como `MX3`. Confirme com a Hubble se a pasta no bucket deles é `MX3/` ou `mx3/`.

---

## 2. Bloco do Datadog (linhas 51 a 60)

O template diz: **em dev, a `api_key` é obrigatória quando `enable = true`**. O valor `org-itau-dev-sigla-conta-servico` é só exemplo e faz a pipeline falhar.

Escolha **uma** das opções:

**Opção A (recomendada): copiar do repositório de curvas** 📋
Copie o bloco `datadog_configuration` inteiro de lá e troque só o `service`:

```hcl
datadog_configuration = {
  enable = true
  tags = {
    "sigla"      = "COPIAR-DO-REPO-DE-CURVAS"   # 📋
    "condominio" = "devops"
  }
  api_key       = "COPIAR-DO-REPO-DE-CURVAS"    # 📋
  service       = "mx3-captura-sftp"
  trace_enabled = false
}
```

> Se lá a API key for **por serviço** (o comentário do template fala em "API Key por serviço"), talvez você precise gerar uma nova para `mx3-captura-sftp` no portal de observabilidade (o link está na linha 49 do arquivo). Pergunte ao seu colega como foi feito para curvas.

**Opção B (para destravar a pipeline agora):** desligar o Datadog só em dev:

```hcl
datadog_configuration = {
  enable = false
  tags = {
    "sigla"      = "COPIAR-DO-REPO-DE-CURVAS"   # 📋
    "condominio" = "devops"
  }
  api_key       = ""
  service       = "mx3-captura-sftp"
  trace_enabled = false
}
```

> Confirme com o time se é permitido subir em dev com `enable = false`. Em hom e prod, provavelmente vai ser obrigatório.

---

## 3. Conferir o resto do arquivo (linha 62 em diante)

A partir da linha 62 tem "configurações avançadas". Procure especialmente:

| Parâmetro | Valor que queremos |
|---|---|
| `timeout` | `900` (15 min) |
| `memory_size` | `1024` |

Se esses parâmetros não existirem no arquivo, **não invente o nome**. Mande um print do resto do arquivo (linha 62 até o fim) que eu digo onde e como colocar.

---

## 4. O `ACCOUNT_ID_DEV` (erro da pipeline)

Ele **não está** neste arquivo. Deve estar no **`.iupipes.yml`** da raiz. Siga o `README_fix_pipeline_account_id.md`: **Ctrl+Shift+F**, busque `ACCOUNT_ID` e troque pelo número da conta de dev (copie também do `.iupipes.yml` do repositório de curvas).

---

## 5. Buscar outros textos de exemplo

Ainda com **Ctrl+Shift+F**, busque um por vez e veja se sobrou algo do template:

```
EMAIL@
sigla-conta-servico
python-lambda-function
Sample Python
ACCOUNT_ID
```

Cada um tem que dar **No results**. Repita isso também em `infra/inventories/hom` e `prod` mais para frente (por enquanto, dev é o que importa).

---

## 6. Subir (GitHub Desktop)

1. **Ctrl+S** em todos os arquivos alterados.
2. GitHub Desktop → aba **Changes** → **Summary**: `fix: configuracao de dev (tfvars e iupipes)`.
3. **Commit to feature/lambda-captura** → **Push origin**.
4. Acompanhe a pipeline no PR. Se falhar, mande o print do passo vermelho.
