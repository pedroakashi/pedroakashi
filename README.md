# Corrigir os testes da `obterdadoscurva` (repo novo)

**Erro:**
```
ImportError: cannot import name 'HttpRequestError' from 'src.http_request_error'
ERROR app/tests/test_app.py
ERROR app/tests/test_lambda_function.py
ERROR app/tests/test_servicos_http.py
3 errors during collection
```

**Causa:** o `app/src/http_request_error.py` do repo novo não tem a classe `HttpRequestError` (veio do template ou com outro conteúdo). A `lambda_function.py` e o `im8_curvas_service.py` importam essa classe, então nenhum teste carrega.

---

## Passo 1: Corrigir `app/src/http_request_error.py`

1. VS Code → abra `app/src/http_request_error.py`.
2. **Ctrl+A** → **Delete** (arquivo vazio).
3. Passe o mouse no bloco abaixo → clique no ícone **Copiar** (canto superior direito do bloco). Não selecione com o mouse.
4. **Ctrl+V** → **Ctrl+S**.

### `app/src/http_request_error.py`
```python
class HttpRequestError(Exception):
    def __init__(self, message, status_code, url_called, detalhe=None):
        super().__init__(message)
        self.message = message
        self.status_code = status_code
        self.url_called = url_called
        self.detalhe = detalhe or {}      # diagnóstico: corpo da resposta, x-amzn-ErrorType, x-amzn-RequestId
```

**Conferir:** são 7 linhas, a primeira começa com `class HttpRequestError(Exception):` e as outras com 4 ou 8 espaços.

---

## Passo 2: Apagar `app/tests/test_app.py`

É o teste do template do repositório (não testa a captura).

1. Explorer do VS Code → `app` → `tests` → **`test_app.py`**.
2. Botão direito → **Delete** → **Move to Recycle Bin**.

---

## Passo 3: Rodar os testes

Terminal do VS Code, **na raiz** do repo (o caminho termina em `...\itau-mx3-app-obterdadoscurva>`):

```
python -m pytest app\tests -q
```

**Esperado:** só `passed`, sem `ERROR` nem `failed`.

---

## Passo 4: Branch certa antes do commit

No canto inferior esquerdo do VS Code aparece **`main*`**. Não faça commit na `main`.

1. **GitHub Desktop** → **Current branch** → selecione **`develop`**.
2. Se ele perguntar o que fazer com as alterações: **Bring my changes to develop** → **Switch branch**.
3. **Current branch** → **New branch** → nome: `feature/hom-obterdadoscurva` → **Create branch** (base: `develop`).
4. Se perguntar de novo: **Bring my changes to feature/hom-obterdadoscurva**.
5. Confira: no topo do Desktop, **Current branch** = `feature/hom-obterdadoscurva`.

Depois siga o **Passo 4** do `HOM_TERRAFORM_OBTERDADOSCURVA.md` (commit, PR para `develop`, DEV, release, HOM).

---

## Se der erro

| O que aparece | O que fazer |
|---|---|
| `ImportError: cannot import name '<outro nome>' from 'src.<arquivo>'` | Outro arquivo do `src` também veio do template: me mande o print com o nome |
| `No module named 'src'` | Rodou fora da raiz: volte para `...\itau-mx3-app-obterdadoscurva>` |
| `No module named 'boto3'` / `'loguru'` / `'requests'` | `pip install -r app\requirements-tests.txt` |
| `IndentationError` no `http_request_error.py` | Colou com espaços errados: refaça o Passo 1 pelo botão **Copiar** |
| Algum `failed` | Me mande o print do nome do teste e da mensagem |

---

## Checklist

- [ ] Passo 1: `http_request_error.py` com a classe `HttpRequestError`
- [ ] Passo 2: `test_app.py` apagado
- [ ] Passo 3: testes só com `passed`
- [ ] Passo 4: branch `feature/hom-obterdadoscurva` criada a partir da `develop`
