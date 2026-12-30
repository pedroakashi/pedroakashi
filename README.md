# Depois do deploy: conferir tudo na AWS e validar com o arquivo do Uruguai

**Quando usar:** as duas correções (filtro `VU/` → `MX3/` na SQS e formato EventBridge na Lambda) já subiram pela esteira e estão em dev.

**Quem manda o arquivo:** alguém do **Uruguai**, via SFTP, para a caixa postal da MX3 em dev. O arquivo cai em `b2b-receive-dev/MX3/` (conta da Hubble) e daí em diante é automático:

```
Uruguai (SFTP) → SFG → b2b-receive-dev/MX3/ → SNS sfg_eventbridge (filtro MX3/)
   → SQS mx3-captura-sftp-dev → Lambda mx3-captura-sftp-dev → mx3-sftp-entrada-dev/MX3/
```

| Parte | O que você faz |
|---|---|
| 1 | Conferir a **Lambda** |
| 2 | Conferir o **gatilho** (e só criar se não existir) |
| 3 | Conferir a **SQS** |
| 4 | Conferir o **bucket de entrada** |
| 5 | Teste rápido com mensagem simulada (sem arquivo) |
| 6 | Pedir o arquivo para o Uruguai |
| 7 | Acompanhar a chegada do arquivo |
| 8 | Se o arquivo não aparecer: diagnóstico |

## Valores usados

| O quê | Valor |
|---|---|
| Conta dev | `338890946726` · região **América do Sul (São Paulo)** |
| Lambda | `mx3-captura-sftp-dev` |
| Fila | `mx3-captura-sftp-dev` |
| Bucket da Hubble | `b2b-receive-dev`, pasta `MX3/` |
| Bucket de entrada (nosso) | `mx3-sftp-entrada-dev` |
| Grupo de logs | `/aws/lambda/mx3-captura-sftp-dev` |

---

## Parte 1: Conferir a Lambda

Console → barra de busca → **Lambda** → **Funções** → `mx3-captura-sftp-dev`.

| # | Onde | Esperado |
|---|---|---|
| 1.1 | Topo da página | Nome `mx3-captura-sftp-dev`, sem aviso vermelho |
| 1.2 | Aba **Código** → `lambda_function.py` → clique dentro do código → **Ctrl+F** → `formato EventBridge` | Encontra `# 1. formato EventBridge` (código novo) |
| 1.3 | **Configuração** → **Configuração geral** | Memória **1024 MB** · Tempo limite **15 min 0 s** |
| 1.4 | **Configuração** → **Variáveis de ambiente** | `HUBBLE_ROLE_ARN` = `arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role` · `SFG_BUCKET_RECEIVE` = `b2b-receive-dev` · `SFG_PREFIX` = `MX3` · `BUCKET_ENTRADA` = `mx3-sftp-entrada-dev` · **sem** `TRANSFORMADORA_FUNCTION` |
| 1.5 | **Configuração** → **Permissões** | **Nome da função** (role) = `sfg-connect-direct-MX3-x-account-role` |

> Se a memória voltou para 256 MB (a esteira sobrescreve o que foi mudado no console): **Configuração geral** → **Editar** → **Memória** `1024` → **Salvar**, e me avise para deixarmos fixo no Terraform.

---

## Parte 2: Conferir o gatilho

**O gatilho já foi criado pela esteira** (bloco `aws_lambda_event_source_mapping` no `infra/main.tf` da Lambda). Normalmente é **só conferir**.

1. Lambda `mx3-captura-sftp-dev` → **Visão geral da função**: do lado esquerdo do desenho aparece **SQS** ligada à Lambda.
2. **Configuração** → **Gatilhos**:

| Campo | Esperado |
|---|---|
| Origem | **SQS: mx3-captura-sftp-dev** |
| Estado | **Enabled** (Habilitado) |
| Tamanho do lote | **1** |
| Relatar falhas de itens em lote | **Sim** |

### 2.1 Se o gatilho estiver **desabilitado**

Marque o gatilho → **Editar** → marque **Ativar gatilho** → **Salvar**.

### 2.2 Se o gatilho **não existir** (lista vazia)

Primeiro confira a última esteira da Lambda no GitHub (aba **Actions**): se o **Apply** ficou vermelho, me mande o erro. Para não travar o teste com o Uruguai, dá para criar pelo console:

1. **Visão geral da função** → **+ Adicionar gatilho**.
2. Preencha:

| Campo | Valor |
|---|---|
| **Selecione uma origem** | `SQS` |
| **Fila SQS** | `mx3-captura-sftp-dev` |
| **Ativar gatilho** | marcado |
| **Tamanho do lote** | `1` |
| **Janela de lote** | `0` |
| **Configuração adicional** → **Relatar falhas de itens em lote** | marcado |

3. **Adicionar** → em **Gatilhos**, estado **Enabled**.

> ⚠️ Se criar pelo console, **me avise**: na próxima esteira da Lambda o Terraform vai tentar criar o mesmo gatilho e dar `ResourceConflictException`. Aí apagamos o do console antes de subir.

---

## Parte 3: Conferir a SQS

Console → **SQS** → **Filas** → `mx3-captura-sftp-dev`.

| # | Onde | Esperado |
|---|---|---|
| 3.1 | **Detalhes** | ARN `arn:aws:sqs:sa-east-1:338890946726:mx3-captura-sftp-dev` · Criptografia **SSE-KMS** |
| 3.2 | **Detalhes** → **Mais** | **Tempo limite de visibilidade:** `1 hora 30 minutos` |
| 3.3 | **Detalhes** → **Mais** | **Mensagens disponíveis:** `0` · **Mensagens em trânsito:** `0` (se não, botão **Limpar**) |
| 3.4 | Aba **Políticas de filas** → role a caixa | Os 2 `"Resource"` terminam em `:mx3-captura-sftp-dev` · tem o bloco com `"Service": "sns.amazonaws.com"` e `sfg_eventbridge` |
| 3.5 | Aba **Assinaturas do SNS** | `arn:aws:sns:sa-east-1:645236067732:sfg_eventbridge` · status **Confirmado** |
| 3.6 | Aba **Assinaturas do SNS** → clique na assinatura → **Política de filtro de assinatura** | contém `"prefix": "MX3/"` (e **não** `VU/`) |
| 3.7 | Aba **Triggers do Lambda** | `mx3-captura-sftp-dev` com estado **Enabled** |

---

## Parte 4: Conferir o bucket de entrada

Console → **S3** → **Buckets** → `mx3-sftp-entrada-dev`.

| # | Onde | Esperado |
|---|---|---|
| 4.1 | Lista de buckets | `mx3-sftp-entrada-dev` · região **América do Sul (São Paulo)** |
| 4.2 | Aba **Objetos** | Vazio ou só arquivos de testes antigos (anote o que já tem, para saber o que é novo depois) |

---

## Parte 5: Teste rápido com mensagem simulada (antes do arquivo real)

Prova que **fila → Lambda → conta Hubble** funciona com o formato do FTF.

1. **SQS** → `mx3-captura-sftp-dev` → **Enviar e receber mensagens**.
2. **Corpo da mensagem** → cole:
   ```json
   {"version": "0", "detail-type": "Object Created", "source": "aws.s3", "detail": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/teste-eventbridge.txt"}}}
   ```
3. **Enviar mensagem** → espere **1 minuto**.
4. **CloudWatch** → **Logs** → **Logs Insights**:
   - **Classe de log:** `Essentials (Formerly Infrequent Access)`
   - **Grupo de logs:** `/aws/lambda/mx3-captura-sftp-dev`
   - **Período:** `5 min`
   ```
   fields @timestamp, @message
   | sort @timestamp desc
   | limit 50
   ```
   → **Executar consulta**.
5. **Esperado:**
   ```
   [ERROR] mensagem <código>: An error occurred (NoSuchKey) when calling the GetObject operation: The specified key does not exist.
   ```
   ✅ Está certo: a Lambda entendeu a mensagem, entrou na Hubble e procurou o arquivo (que não existe).

| Se aparecer | O que fazer |
|---|---|
| `Formato de mensagem não reconhecido` | Código novo não subiu: conferir 1.2 |
| `key fora da pasta da sigla` | `SFG_PREFIX` errado: conferir 1.4 |
| `AccessDenied ... AssumeRole` | Role: conferir 1.5 e me mandar o log |
| Nada depois de 1 min | Gatilho: conferir Parte 2 |

6. **Limpe a fila:** **SQS** → `mx3-captura-sftp-dev` → **Limpar** → digite `limpar` → **Limpar**.

---

## Parte 6: Pedir o arquivo para o Uruguai

Mensagem sugerida (ajuste o nome de quem vai enviar):

```
Olá! A recepção de arquivos da MX3 via SFTP está pronta em DEV para teste.
Vocês poderiam enviar um arquivo de teste para a caixa postal da MX3 no SFTP de desenvolvimento?

- Pode ser um arquivo pequeno, ex.: teste-mx3-<data>.txt (qualquer conteúdo)
- Ambiente: DEV
- Por favor me avisem o nome do arquivo e o horário do envio, para eu acompanhar do nosso lado.

Obrigado!
```

> Se perguntarem host/usuário da caixa postal: são do cadastro do cliente no SFG (Squad Hubble). Se você não tiver, pergunte ao Danillo ou ao Well.

---

## Parte 7: Acompanhar a chegada do arquivo

Assim que o Uruguai avisar que enviou, espere **2 a 3 minutos** e confira, nesta ordem:

### 7.1 O arquivo chegou na Hubble?

**Lambda** → aba **Testar** → **Criar novo evento** → nome `listar-hubble` → **JSON do evento**:

```json
{
  "acao": "listar"
}
```

→ **Salvar** → **Testar**. Na **Response**:

| Resultado | Significado |
|---|---|
| `quantidade_arquivos` ≥ 1 e o nome do arquivo em `arquivos` | ✅ Chegou em `b2b-receive-dev/MX3/` |
| `quantidade_arquivos: 0` | O arquivo ainda não chegou na Hubble (problema do lado SFTP/SFG: confirmar com o Uruguai/Hubble) |
| `pastas_na_raiz` mostra `mx3/` (minúsculo) | A pasta é minúscula: me avise (ajustar `SFG_PREFIX` e filtro) |

### 7.2 A Lambda foi acionada sozinha?

**Logs Insights** (mesma consulta da Parte 5, período **30 min**). Esperado:

```
[INFO] recebendo arquivo 'MX3/<nome-do-arquivo>' modificado em ... (N bytes)
[INFO] arquivo copiado para s3://mx3-sftp-entrada-dev/MX3/<nome-do-arquivo>
[INFO] TRANSFORMADORA_FUNCTION vazia - transformadora nao chamada (fase 1)
```

### 7.3 O arquivo está no nosso bucket?

**S3** → `mx3-sftp-entrada-dev` → pasta `MX3/` → o arquivo está lá, com o **mesmo tamanho** mostrado no log (`N bytes`).

✅ **Se 7.1, 7.2 e 7.3 deram certo, a recepção está validada de ponta a ponta em dev.**

---

## Parte 8: Se algo não aparecer (diagnóstico)

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| 7.1 mostra o arquivo, mas **nada** no log da Lambda | O aviso não chegou na fila (SNS/filtro) | Conferir 3.5 e 3.6. **SQS** → **Monitoramento** → gráfico *Mensagens recebidas*: se zero, mandar print para o Danillo ("o arquivo está em b2b-receive-dev/MX3/ mas o SNS sfg_eventbridge não entregou na nossa fila") |
| Log mostra `Formato de mensagem não reconhecido: {...}` | O formato real do FTF é diferente | **Copie o JSON do log** e me mande: eu ajusto o código. A mensagem fica na fila e é reprocessada depois |
| Log mostra `key fora da pasta da sigla` | Arquivo foi para outra pasta | Ver o `key` no log e confirmar com o Uruguai/Hubble a caixa postal |
| `AccessDenied` no `GetObject` | Role da Hubble sem leitura nessa pasta | Avisar o Danillo com o log |
| `AccessDenied` no `PutObject` ou `KMS` | Policy da Lambda | Me mandar o log |
| `Task timed out` | Arquivo grande | Me avisar com o tamanho |

**Forçar a cópia de um arquivo que já está na Hubble** (ex.: chegou antes de tudo estar pronto): mande na fila, trocando o nome:

```json
{"version": "0", "detail-type": "Object Created", "source": "aws.s3", "detail": {"bucket": {"name": "b2b-receive-dev"}, "object": {"key": "MX3/COLOQUE-AQUI-O-NOME-DO-ARQUIVO"}}}
```

---

## Checklist

- [ ] Parte 1: Lambda com código novo, 1024 MB, 15 min, variáveis e role certas
- [ ] Parte 2: gatilho SQS **Enabled**, lote 1
- [ ] Parte 3: fila com visibilidade 90 min, vazia, SNS **Confirmado**, filtro `MX3/`
- [ ] Parte 4: bucket `mx3-sftp-entrada-dev` ok
- [ ] Parte 5: mensagem simulada → `NoSuchKey` → fila limpa
- [ ] Parte 6: arquivo pedido ao Uruguai
- [ ] Parte 7: arquivo na Hubble → log da Lambda → arquivo em `mx3-sftp-entrada-dev/MX3/`
