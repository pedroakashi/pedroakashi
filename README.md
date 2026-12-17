# `obterdadoscurvav2`: corrigir o TAAC e configurar a Lambda em DEV

A Lambda foi deployada ✅, mas o **TAAC** foi reprovado porque o repo novo está sem os arquivos de teste dele (`tests/testspec-*.yml`).

| Parte | O quê | Onde |
|---|---|---|
| **A** | Corrigir o TAAC (testspec) | VS Code + GitHub |
| **B** | Configurar e testar a Lambda | Console AWS (DEV) |

As duas partes são **independentes**: dá para fazer a **B** já, enquanto a esteira da **A** roda.

---

# PARTE A: Corrigir o TAAC

**O que é o TAAC:** etapa da esteira que roda os testes num CodeBuild e guarda o resultado. Ele procura **`tests/testspec-dev.yml`** (e `tests/testspec-hom.yml` para HOM) na **raiz** do repo. Sem o arquivo, ou com o do template, ele reprova. **Sem TAAC verde em DEV, não abre o PR para a release (HOM).**

> Atenção: é a pasta **`tests`** da **raiz** do repo, e **não** a `app/tests` (onde ficam os testes Python).

```
itau-mx3-app-obterdadoscurva\
├── app\
│   └── tests\              ← testes Python (não mexer)
├── infra\
├── tests\                  ← AQUI ficam os testspec do TAAC
│   ├── testspec-dev.yml
│   └── testspec-hom.yml
└── .iupipes.yml
```

## A.1. Criar/substituir os dois arquivos

1. VS Code → Explorer → na **raiz** do repo, veja se existe a pasta **`tests`**.
   - **Não existe:** clique com o botão direito no espaço vazio do Explorer → **New Folder** → `tests`.
2. Dentro de `tests`:
   - Se já existir `testspec-dev.yml`: abra → **Ctrl+A** → **Delete**.
   - Se não existir: botão direito em `tests` → **New File** → `testspec-dev.yml`.
3. Cole o conteúdo abaixo (pelo botão **Copiar** do bloco) → **Ctrl+S**.
4. Repita para **`testspec-hom.yml`** com **o mesmo conteúdo**.

### `tests/testspec-dev.yml` e `tests/testspec-hom.yml` (iguais)
```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      python: 3.12
    commands:
      - cd "$CODEBUILD_SRC_DIR"
      - mkdir -p reports
      - ls
      - python --version
      - pip install -r app/requirements-tests.txt
  build:
    commands:
      - cd "$CODEBUILD_SRC_DIR/app"
      - python -m pytest tests -q --junitxml="$CODEBUILD_SRC_DIR/reports/junit-obterdadoscurva.xml"

reports:
  testes-obterdadoscurva:
    files:
      - 'junit-obterdadoscurva.xml'
    base-directory: 'reports'
    file-format: 'JUNITXML'

artifacts:
  files:
    - '**/*'
  base-directory: 'reports'
```

**O que ele faz:** instala as dependências de teste, roda os **54 testes** de `app/tests` e entrega o resultado em formato JUnit para o TAAC.

**Conferir:**
- Indentação com **espaços** (2 por nível), nunca Tab. Barra de baixo do VS Code: **Spaces: 2**.
- O `app/requirements-tests.txt` tem `pytest`, `pytest-cov`, `requests`, `loguru` e `boto3`.

## A.2. (Recomendado) Validar antes de subir

Abra o validador do TAAC: https://iuquali.cloud.itau.com.br/taac-mfe/validate → cole o conteúdo → tem que dizer que a sintaxe é válida.

## A.3. Subir

1. **GitHub Desktop** → repo `itau-mx3-app-obterdadoscurva` → **Current branch**:
   - **`develop`** → **Fetch origin** / **Pull origin** → **New branch** `feature/taac-testspec` → **Create branch**.
2. **Changes** → marque **só** `tests/testspec-dev.yml` e `tests/testspec-hom.yml`.
3. **Summary:** `TAAC: testspec de DEV e HOM` → **Commit to feature/taac-testspec** → **Publish branch**.
4. **Create Pull Request** → **base:** `develop` ← **compare:** `feature/taac-testspec` → **Create pull request**.
5. **1-[FEAT] Build & PR** verde → **Merge**.
6. **Actions** → **2-[DEV] Build & Deploy** → confira o step/job do **TAAC** verde e, no fim, o **`open-pr-to-release-branch`** executado.

> O novo deploy de DEV **desfaz a layer** do console: depois dele, refaça o **B.2**.

## A.4. Plano B: se o TAAC não aceitar o pytest

Se o TAAC falhar no `pip install` (Artifactory) ou disser que exige teste integrado, use o **bypass** (troque o conteúdo dos 2 arquivos por este):

```yaml
version: 0.2

phases:
  build:
    commands:
      - echo 'Testes executados manualmente'
```

> Com o bypass o TAAC passa em DEV, mas para promover será pedido o **ID do plano de teste do Hopper na GMUD**. Prefira o primeiro (pytest).

---

# PARTE B: Configurar e testar a Lambda em DEV

Console na conta **DEV** (`338890946726`), região **América do Sul (São Paulo)**.

## B.1. Conferir que nasceu certa

1. Barra de pesquisa → **`Lambda`** → **Funções** → busque `obterdadoscurva` → clique em **`obterdadoscurvav2`**.
2. **Configuração** → **Configuração geral**: **Tempo limite** `4 min 0 s` · **Memória** `512 MB`.
3. **Configuração** → **VPC**:

| Campo | Esperado |
|---|---|
| VPC | `vpc-0b3f3fd41c3639a25` |
| Sub-redes | **`subnet-0c140c61a11f789c3`** (`sa-east-1b`, `PRIVATESUBNET-EKS-ECS-1B`) |
| Grupo de segurança | `obterdadoscurvav2-lambda-sg` |

## B.2. Layer do certificado (obrigatório, a cada deploy)

**Por quê:** sem o certificado do Itaú em `/opt/certs/ca_bundle.crt`, as chamadas ao STS e ao IM8 falham.

1. Aba **Código** → seção **Camadas** → **Adicionar uma camada**.
2. **Especificar um ARN** → cole:
   ```
   arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15
   ```
3. **Verificar** → **Adicionar**.
4. **Esperado:** `cloudsec-itau-ca-bundle-lambda-layer` versão **15** em **Camadas**.

## B.3. Variáveis de ambiente

**Configuração** → **Variáveis de ambiente**. Confira:

| Chave | Valor |
|---|---|
| `ENVIRONMENT` | `DEV` |
| `SECRET_MANAGER_NAME` | `InfraSecretsMX3` |
| `AWS_LAMBDA_CLIENT_ID` | `CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA` |
| `AWS_LAMBDA_SECRET_ID` | `SECRET_ID_LAMBDA_OBTER_DADOS_CURVA` |
| `URLSts` | `https://des-sts-int.mbi.cloud.ihf` |
| `URL_IM8_CURVAS` | `https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf` |
| `CA_CERT_PATH` | `/opt/certs/ca_bundle.crt` |
| `FILA_CURVAS_URL` | `https://sqs.sa-east-1.amazonaws.com/338890946726/murex-curves-queue-dev` |
| `TABLE_NAME` | `murex-curves-capture-dev` |
| `TTL_DIAS` | `90` |
| `CAPITALIZACAO` | `exponencial` |

> **Dica:** compare com a antiga `obterdadoscurva` (**só olhe**): `URLSts`, `URL_IM8_CURVAS`, `FILA_CURVAS_URL`, `TABLE_NAME` e as chaves do secret têm que ser **iguais**.
> Se corrigir algo no console, corrija também no `infra/inventories/dev/terraform.tfvars` (o próximo deploy sobrescreve).

## B.4. Permissões (só olhar)

1. **Configuração** → **Permissões** → clique no nome da role (`role-obterdadoscurvav2-iamsr`).
2. Expanda a policy → **JSON**. Tem que ter: `ControleCurvasDynamoDB`, `LerCredenciaisDeCurvas`, `DecifrarSegredoEFila`, `PublicarNaFilaDeCurvas` e o bloco de `logs`/`ec2`.

> Não edite pelo console (IAMSR: só pelo JSON do repo).

## B.5. Teste da captura (valida também a rota da sub-rede EKS-ECS)

Eventos de teste são **por função**: crie de novo na v2.

1. Aba **Testar** → **Criar novo evento** → **Nome:** `v2-usd-1012` → **Privado**.
2. Apague tudo e cole:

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

3. **Salvar** → **Testar** → **Detalhes**.

| `resultados[0].status` / erro | Significa | Próximo |
|---|---|---|
| **`CAPTURADA`** | STS, IM8, tabela e fila ok pela EKS-ECS ✅ | B.6 |
| **`DUPLICADA`** | Também ok: a v2 leu a tabela (essa curva/data já foi entregue) | Troque `data_liberacao` para `"20261209"` e teste de novo para ver o B.6 |
| `ERRO` + Internal Server Error | IM8 sem pontos nessa data | Outra data |
| `Could not find a suitable TLS CA certificate bundle` | Sem layer | B.2 |
| `Task timed out after 240 seconds` / erro de conexão no STS ou IM8 | A rota da `PRIVATESUBNET-EKS-ECS-1B` não chega na rede interna | Mensagem para o Well (abaixo) |
| `AccessDenied` no Secrets Manager | O secret pode aceitar só a role antiga | Print para o Well |

4. **📸 Print**.

## B.6. Fluxo completo (só se deu `CAPTURADA`)

1. Anote o `pk` e o `sk` do resultado.
2. **Espere 1 minuto**.
3. **DynamoDB** → **Tabelas** → `murex-curves-capture-dev` → **Explorar itens da tabela** → **Consulta** → **pk** = o anotado → **Executar** → abra o item com o `sk` anotado (**só olhe**).
4. Esperado: `status` = **`DELIVERED`** e `deliveredFile` começando com **`/mnt/murex/`**.
5. **SQS** → `murex-curves-queue-dev-dlq` → **Mensagens disponíveis = 0**.
6. **📸 Print** do item.

### Mensagem para o Well (só se o B.5 der timeout)

> Oi, Well! Para contornar a falta de IP nas `VPC-PRODUCT-PRIVATE` (as 3 com 0 IP), coloquei a `obterdadoscurvav2` em DEV na `PRIVATESUBNET-EKS-ECS-1B` (`subnet-0c140c61a11f789c3`) via `custom_subnet_ids`. O deploy passou, mas a Lambda dá timeout ao chamar o <STS / IM8>. Essa sub-rede usa a tabela de rotas `rtb-08a6b120ed7d4309c` (a das `VPC-PRODUCT-PRIVATE` é a `rtb-03902220c46a3517e`). Ela tem rota para a rede interna? Se não, qual sub-rede você recomenda para Lambdas novas em DEV?

---

## Cuidados

- **Teste só na `obterdadoscurvav2`.** A antiga `obterdadoscurva` continua em DEV até o destroy do repo antigo (com o OK do Well).
- **A cada deploy** da v2: refaça o **B.2** (layer) e confira o **B.3**.

---

## Checklist

**Parte A (TAAC)**
- [ ] `tests/testspec-dev.yml` e `tests/testspec-hom.yml` na **raiz** (pasta `tests`, não `app/tests`)
- [ ] Validados no validador do TAAC
- [ ] PR + merge → **TAAC verde** e `open-pr-to-release-branch` executado
- [ ] Layer refeita depois do novo deploy

**Parte B (Lambda)**
- [ ] B.1: 240 s, 512 MB, sub-rede `subnet-0c140c61a11f789c3`
- [ ] B.2: layer do CA
- [ ] B.3: variáveis iguais às da antiga
- [ ] B.4: role com os 4 blocos
- [ ] B.5: `CAPTURADA`/`DUPLICADA` (📸)
- [ ] B.6: `DELIVERED` em `/mnt/murex/...` + DLQ = 0 (📸)
