"repo_url"       = "https://github.com/itau-corp/itau-mx3-app-obterdadoscurva"


# Passo a passo: captura do repo novo em DEV como `obterdadoscurvav2`

Guia completo, do VS Code até o teste no console, explicando **o que** fazer, **por que** e **o que tem que aparecer** em cada passo.

---

## Antes de começar: entendendo o problema (2 minutos)

Na AWS de DEV já existe uma Lambda chamada **`obterdadoscurva`**. Ela foi criada pelo **repo antigo** (`itau-mx3-app-lambdacurvaobterdadoscurva`), e junto com ela o Terraform criou:

| Recurso | Nome | Para que serve |
|---|---|---|
| Lambda | `obterdadoscurva` | O código da captura |
| Log group | `/aws/lambda/obterdadoscurva` | Onde ficam os logs |
| Security group (SG) | `obterdadoscurva-lambda-sg` | O "firewall" da Lambda dentro da VPC |
| Role (IAMSR) | `role-obterdadoscurva-iamsr` | As permissões da Lambda |

O Terraform anota **o que criou** num arquivo de estado que é **separado por repositório**. Quando o **repo novo** (`itau-mx3-app-obterdadoscurva`) roda, o estado dele está vazio: ele não sabe que esses recursos existem e tenta criar de novo com o **mesmo nome**. A AWS recusa (`already exists`), e o IAMSR diz que a role é de "outro repositório".

**A solução deste guia:** em **DEV**, dar outro nome para a Lambda do repo novo: **`obterdadoscurvav2`**. Como os outros recursos são batizados a partir do nome da função, todos nascem com nome novo e não brigam com os antigos.

**O que fica igual:** a tabela `murex-curves-capture-dev`, a fila `murex-curves-queue-dev`, o secret, o bucket, o EFS e a Lambda de gravação. A captura só **escreve** na tabela e **publica** na fila (os nomes estão no tfvars), então a gravação continua recebendo as mensagens normalmente.

**Em HOM o nome continua `obterdadoscurva`:** lá não existe Lambda antiga, então não há conflito.

| Passo | O quê | Onde | Tempo |
|---|---|---|---|
| 1 | Procurar onde o nome aparece no `infra` | VS Code | 3 min |
| 2 | Entender o resultado da busca | VS Code | 2 min |
| 3 | Trocar o nome no tfvars de DEV | VS Code | 2 min |
| 4 | (Só se precisar) trocar nome fixo por variável | VS Code | 5 min |
| 5 | Rodar os testes locais | VS Code | 1 min |
| 6 | Commit, push e PR | GitHub Desktop + GitHub | 5 min |
| 7 | Acompanhar o deploy | GitHub (Actions) | 5–10 min |
| 8 | Configurar e testar a v2 | Console AWS (DEV) | 10 min |
| 9 | Avisar o Well | Teams | 1 min |

---

## PASSO 1: Procurar onde o nome aparece no `infra`

**Por quê:** a troca do nome só resolve se os recursos forem batizados a partir da variável `function_name`. Se algum nome estiver **escrito à mão** em outro arquivo, ele continua igual e o conflito volta. A busca mostra isso.

1. Abra o **VS Code** na pasta do repo **novo** `itau-mx3-app-obterdadoscurva`.
   - Confira no topo da janela ou no Explorer que é o repo **novo** (e não o `...lambdacurvaobterdadoscurva`).
2. Aperte **Ctrl+Shift+F**. Abre a busca em todos os arquivos, no painel da esquerda.
3. No campo **Search**, digite:
   ```
   obterdadoscurva
   ```
4. Logo abaixo do campo, clique nos **três pontinhos `...`** (*Toggle Search Details*). Aparecem dois campos novos.
5. No campo **files to include**, digite:
   ```
   infra
   ```
6. Aperte **Enter**.

**O que aparece:** uma lista de arquivos, cada um com as linhas onde o nome aparece, por exemplo:
```
infra/inventories/dev/terraform.tfvars
    function_name = "obterdadoscurva"
    "fluxo" = "obterdadoscurva"
infra/inventories/hom/terraform.tfvars
    ...
infra/main.tf
    ...
```

7. **📸 Tire um print da lista inteira** (role a lista se precisar de mais de um print).

---

## PASSO 2: Entender o resultado da busca

Para cada linha da lista, veja em qual caso ela se encaixa:

| Arquivo | Como a linha está | O que significa | Mexer? |
|---|---|---|---|
| `infra/inventories/dev/terraform.tfvars` | `function_name = "obterdadoscurva"` | É o nome da Lambda em DEV | **Sim** (Passo 3) |
| `infra/inventories/dev/terraform.tfvars` | `"fluxo" = "obterdadoscurva"`, `service = "..."`, `repo_url = "..."` | Só etiqueta do Datadog | **Não** |
| `infra/inventories/hom/...` ou `prod/...` | qualquer | Configuração de HOM/PROD | **Não** |
| `infra/main.tf`, `variables.tf` ou pasta `infra/iamsr` | `"role-obterdadoscurva-iamsr"`, `"obterdadoscurva-lambda-sg"` **escritos por extenso** | Nome **fixo**: não segue o `function_name` | **Sim, com cuidado** (Passo 4) |
| `infra/main.tf` | `"role-${var.function_name}-iamsr"` (com `${var.function_name}`) | Já segue o `function_name` | **Não** |
| Nenhuma linha no `main.tf` / `iamsr` | — | Tudo segue o `function_name` | Pule o Passo 4 |

**Resumo:**
- Se só aparecerem linhas nos **tfvars**, faça o **Passo 3** e **pule o Passo 4**.
- Se aparecer nome **por extenso** no `main.tf` ou na pasta `iamsr`, **me mande o print antes** e faça o Passo 4 com o que eu te passar.

---

## PASSO 3: Trocar o nome no tfvars de DEV

**Por quê:** é aqui que a esteira de DEV lê o nome da Lambda. Mudando só no arquivo de **DEV**, HOM continua com `obterdadoscurva`.

1. No Explorer do VS Code, abra: `infra` → `inventories` → `dev` → **`terraform.tfvars`**.
2. Aperte **Ctrl+F** e procure `function_name`.
3. Na linha encontrada, troque:
   ```hcl
   function_name      = "obterdadoscurva"
   ```
   por:
   ```hcl
   function_name      = "obterdadoscurvav2"
   ```
4. Ainda nesse arquivo, confira estas linhas (**não troque**, só confira):

   Fora do bloco de variáveis:
   ```hcl
   availability_zones = ["sa-east-1b"]
   ```
   > **Por quê:** em DEV as sub-redes das zonas `1a` e `1c` estão **sem IP livre**. Se aparecer `["sa-east-1b", "sa-east-1c"]`, troque para `["sa-east-1b"]`, senão o deploy falha com `out of IP addresses`.

   Dentro do `environment_variables = { ... }`:
   ```hcl
     "FILA_CURVAS_URL"      = "https://sqs.sa-east-1.amazonaws.com/338890946726/murex-curves-queue-dev",
     "TABLE_NAME"           = "murex-curves-capture-dev",
     "TTL_DIAS"             = "90",
     "CAPITALIZACAO"        = "exponencial",
   ```
   > **Por quê:** são esses valores que fazem a v2 gravar na **mesma tabela** e publicar na **mesma fila** que a gravação já lê. Se alguma linha não existir, acrescente dentro do bloco (com a vírgula no final).

5. **Ctrl+S**.

**Não abra** o `infra/inventories/hom/terraform.tfvars` neste passo.

---

## PASSO 4: (Só se o Passo 2 mandou) trocar nome fixo por variável

**Por quê:** se a role ou o SG estiverem escritos por extenso, o Terraform vai tentar criar **com o nome antigo** e o conflito continua. A troca certa é usar a **variável**, e não escrever `obterdadoscurvav2` à mão: assim o mesmo `main.tf` gera `...v2...` em DEV e o nome normal em HOM.

**Exemplo** (o seu arquivo pode ser diferente: siga o que eu te passar pelo print):

Antes:
```hcl
"role-obterdadoscurva-iamsr"
```

Depois:
```hcl
"role-${var.function_name}-iamsr"
```

> **Não faça este passo sem me mandar o print do Passo 1.** Trocar o lugar errado pode mudar nomes em HOM ou quebrar o IAMSR.

---

## PASSO 5: Rodar os testes locais

**Por quê:** a esteira roda os mesmos testes. Se falharem aqui, falham lá, e você perde a rodada.

1. No VS Code, abra o terminal: menu **Terminal** → **New Terminal**.
2. Confira que o caminho termina em:
   ```
   ...\itau-mx3-app-obterdadoscurva>
   ```
   Se terminar em `\app>` ou `\infra>`, digite `cd ..` e Enter.
3. Rode:
   ```
   python -m pytest app\tests -q
   ```
4. **Esperado:** uma linha final só com `passed` (ex.: `57 passed`). Nenhum `ERROR` nem `failed`.

> O teste não olha o tfvars: ele serve para garantir que o código continua ok.

---

## PASSO 6: Commit, push e PR

**Por quê:** a `develop` é protegida: toda mudança entra por **branch + Pull Request**. Commit direto na `develop` é recusado (`GH006 Protected branch`).

### 6.1. Escolher a branch certa (GitHub Desktop)

1. Abra o **GitHub Desktop**.
2. No topo, em **Current repository**, confira: **`itau-mx3-app-obterdadoscurva`** (o novo).
3. Clique em **Current branch** e veja:
   - **O PR da `feature/hom-obterdadoscurva` ainda está aberto (não mergeado)?** → selecione **`feature/hom-obterdadoscurva`**. O commit novo entra no mesmo PR.
   - **O PR já foi mergeado?** → selecione **`develop`** → clique em **Fetch origin** e depois **Pull origin** → **Current branch** → **New branch** → nome: `feature/dev-obterdadoscurvav2` → **Create branch**.
4. Se o Desktop perguntar o que fazer com as alterações: **Bring my changes to ...** → **Switch branch**.
5. Confira no topo: **Current branch** = a branch escolhida (**nunca** `develop` nem `main`).

### 6.2. Commit

1. Aba **Changes** (à esquerda).
2. Deixe marcado **só**:
   - `infra/inventories/dev/terraform.tfvars`
   - e o arquivo do Passo 4, se mexeu nele.
3. Desmarque qualquer outra coisa (pasta `aaaa`, `item_*.json`, `.xml`, `__pycache__`...).
4. Em **Summary** (embaixo, à esquerda), escreva:
   ```
   DEV: lambda obterdadoscurvav2 (convivência com o repo antigo)
   ```
5. Clique em **Commit to <nome da branch>**.

### 6.3. Push e PR

1. Clique em **Push origin** (ou **Publish branch**, se a branch é nova).
2. **Branch nova:** clique em **Create Pull Request** → abre o GitHub no navegador:
   - **base:** `develop` ← **compare:** `feature/dev-obterdadoscurvav2`
   - **Create pull request**.
3. **Branch do PR que já existia:** não precisa criar nada: o PR atualiza sozinho com o commit novo.

---

## PASSO 7: Acompanhar o deploy

**Por quê:** é aqui que você confirma que o conflito sumiu.

1. No GitHub, abra o PR → espere o **1-[FEAT] Build & PR** ficar **verde** (✓).
   - **Artifactory 502** ou fila do runner: **Re-run failed jobs** / espere.
2. Clique em **Merge pull request** → **Confirm merge**.
3. Aba **Actions** do repo → clique na execução mais nova do **2-[DEV] Build & Deploy**.
4. Clique no job de infra (`deploy-infra-terraform` / `terraform`) → abra o step **Execute Terraform IAC - apply**.
5. Use **Search logs** (canto superior direito do log) para achar cada item:

| Procure | Tem que aparecer |
|---|---|
| `obterdadoscurvav2` | Os recursos sendo criados com o nome novo |
| `aws_cloudwatch_log_group.this` | `Creation complete` |
| `aws_security_group.this` | `Creation complete` |
| `IAMSR-OWNERSHIP` / `Dono:` | `itau-corp/itau-mx3-app-obterdadoscurva` (o **novo**) |
| `aws_lambda_function` | `Creation complete` |
| `Error` | **nada** |

6. **Esperado no fim:** o workflow inteiro **verde**.

---

## PASSO 8: Configurar e testar a v2 no console (DEV)

Entre no console da AWS na conta **DEV** (`338890946726`), região **América do Sul (São Paulo)**.

### 8.1. Adicionar a layer do certificado

**Por quê:** o módulo do Terraform não aceita layer. Sem ela, a Lambda não acha o certificado do Itaú e falha no STS com `Could not find a suitable TLS CA certificate bundle`.

1. Barra de pesquisa → **`Lambda`** → **Funções** → clique em **`obterdadoscurvav2`**.
2. Aba **Código** → desça até a seção **Camadas** → **Adicionar uma camada**.
3. Marque **Especificar um ARN** → cole:
   ```
   arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15
   ```
4. **Verificar** → **Adicionar**.
5. **Esperado:** em **Camadas** aparece `cloudsec-itau-ca-bundle-lambda-layer`, versão **15**.

### 8.2. Conferir as variáveis

**Por quê:** confirmar que o deploy levou os valores do tfvars (mesma tabela e mesma fila).

1. Aba **Configuração** → menu da esquerda **Variáveis de ambiente**.
2. Confira:

| Chave | Valor |
|---|---|
| `ENVIRONMENT` | `DEV` |
| `URLSts` | `https://des-sts-int.mbi.cloud.ihf` |
| `FILA_CURVAS_URL` | `https://sqs.sa-east-1.amazonaws.com/338890946726/murex-curves-queue-dev` |
| `TABLE_NAME` | `murex-curves-capture-dev` |
| `CAPITALIZACAO` | `exponencial` |

### 8.3. Teste

**Por quê:** prova que a v2 fala com o STS, o IM8, a tabela e a fila. Os eventos de teste do console são **por função**: os que você tinha na `obterdadoscurva` não aparecem na v2, crie de novo.

1. Aba **Testar** → **Criar novo evento**.
2. **Nome do evento:** `v2-usd-1012` → **Compartilhamento:** Privado.
3. Apague tudo da caixa e cole:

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

4. **Salvar** → **Testar** → no quadro verde, clique em **Detalhes**.
5. **Esperado** em `resultados[0].status`:
   - **`CAPTURADA`** → ótimo: vá para o item 6.
   - **`DUPLICADA`** → **também está certo**: a USD 10/12 já foi entregue antes, e a v2 só sabe disso porque **leu a tabela**. Para ver o fluxo completo, troque `"data_liberacao"` para `"20261209"` e teste de novo.
6. **Só se deu `CAPTURADA`:** espere **1 minuto** → **DynamoDB** → **Tabelas** → `murex-curves-capture-dev` → **Explorar itens da tabela** → **Consulta** → **pk** = o `pk` do resultado (ex.: `CURVE#2305#20261210`) → **Executar** → abra o item com o `sk` do resultado.
   - **Esperado:** `status` = **`DELIVERED`** e `deliveredFile` começando com `/mnt/murex/`.
   - **Só olhe:** se abrir a edição, clique em **Cancelar**.
7. **📸 Print** do resultado do teste e do item.

> **Teste só a v2.** A `obterdadoscurva` antiga continua existindo; não rode as duas para a mesma curva/data.

---

## PASSO 9: Avisar o Well

> Oi, Well! Para não precisar destruir a `obterdadoscurva` de DEV agora, subi a captura do repo novo (`itau-mx3-app-obterdadoscurva`) em DEV com o nome **`obterdadoscurvav2`**: a antiga ainda pertence ao repo `itau-mx3-app-lambdacurvaobterdadoscurva` e o Terraform/IAMSR não deixava recriar com o mesmo nome. A v2 usa a mesma tabela e a mesma fila, e a gravação não mudou. Em HOM o nome continua `obterdadoscurva`.
> Quando você puder, combinamos o destroy do repo antigo em DEV para ficar só a v2.

---

## Se der erro

| Passo | O que aparece | Por quê | O que fazer |
|---|---|---|---|
| 5 | `ImportError` / `No module named` | Arquivo do template ou dependência faltando | Me mande o print |
| 6 | `GH006 Protected branch update failed for refs/heads/develop` | Commit foi na `develop` | Passo 6.1: crie a branch a partir da `develop` local e publique |
| 7 | Role ainda `Recurso de outro repositório` | Nome da role fixo no `infra` | Passo 4 (me mande o print do Passo 1) |
| 7 | `already exists` de outro recurso | Esse recurso tem nome fixo | Print com o nome do recurso |
| 7 | `out of IP addresses` | Zona sem IP em DEV | `availability_zones = ["sa-east-1b"]` (Passo 3) |
| 7 | `17513` Sigla-App | Sigla-App já usada por outro repo | Confira o `sigla-app` do `.iupipes.yml` |
| 8.3 | `Could not find a suitable TLS CA certificate bundle` | Faltou a layer | Passo 8.1 |
| 8.3 | `AccessDenied` no Secrets Manager | O secret pode aceitar só a role antiga | Print para o Well |
| 8.3 | `AccessDenied` na fila ou na tabela | Policy do repo novo incompleta | Confira os 4 blocos da policy (`ControleCurvasDynamoDB`, `LerCredenciaisDeCurvas`, `DecifrarSegredoEFila`, `PublicarNaFilaDeCurvas`) |
| 8.3 | `ERRO` com Internal Server Error | IM8 sem pontos nessa data | Outra data (ex.: `20261209`) |

---

## Checklist

- [ ] 1: busca por `obterdadoscurva` no `infra` (📸)
- [ ] 2: resultado entendido (nome fixo? sim/não)
- [ ] 3: `function_name = "obterdadoscurvav2"` só no tfvars de **DEV** + `["sa-east-1b"]` + `TABLE_NAME`/`FILA_CURVAS_URL`
- [ ] 4: nome fixo trocado pela variável (só se precisou)
- [ ] 5: testes locais `passed`
- [ ] 6: commit na branch certa + PR
- [ ] 7: deploy de DEV verde, role com dono = repo novo
- [ ] 8: layer + variáveis + teste `CAPTURADA`/`DUPLICADA` (+ `DELIVERED`) (📸)
- [ ] 9: Well avisado
- [ ] Depois: destroy do repo antigo em DEV (com OK do Well)
