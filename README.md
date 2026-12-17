# Corrigir `No module named 'boto3'` na esteira (`obterdadoscurva`)

**Erro no job `app / ci-python / Test`:**
```
ModuleNotFoundError: No module named 'boto3'
ERROR tests/test_controle_service.py
ERROR tests/test_lambda_function.py
ERROR tests/test_pilares_service.py
ERROR tests/test_servicos_http.py
ERROR tests/test_sqs_service.py
5 errors during collection
```

**Causa:** a esteira instala **só o `app/requirements.txt`** antes de rodar os testes. No repo novo, o `boto3` está faltando (ou comentado) nesse arquivo. Na sua máquina passou porque o `boto3` já estava instalado.

> O `boto3` já vem no runtime da Lambda, mas precisa estar no `requirements.txt` para a esteira conseguir rodar os testes. É o mesmo padrão do repo da gravação.

---

## Passo 1: `app/requirements.txt` (substituir tudo)

VS Code → `app/requirements.txt` → **Ctrl+A** → **Delete** → cole (pelo botão **Copiar** do bloco) → **Ctrl+S**.

### `app/requirements.txt`
```
# Lambda de captura de curvas (obterdadoscurva) — mesmo padrão da obterdadospreco
requests>=2.31
loguru>=0.7
# boto3 já vem no runtime da Lambda, mas a esteira instala só este arquivo antes dos testes: deixar descomentado.
boto3>=1.28
```

**Conferir:** a linha `boto3>=1.28` **não** começa com `#`.

---

## Passo 2: `app/requirements-tests.txt` (conferir; se diferente, substituir)

### `app/requirements-tests.txt`
```
pytest>=7
pytest-cov>=4
requests>=2.31
loguru>=0.7
boto3>=1.28
```

---

## Passo 3: Testar local

Terminal do VS Code, **na raiz** do repo:
```
python -m pytest app\tests -q
```
Esperado: só `passed`.

---

## Passo 4: Subir na mesma branch do PR

O PR já está aberto. Basta um commit novo **na mesma branch**: o PR atualiza sozinho e a esteira roda de novo.

1. **GitHub Desktop** → confira: **Current branch** = `feature/hom-obterdadoscurva` (**não** a `develop`).
2. Em **Changes**, marque `app/requirements.txt` (e o `requirements-tests.txt`, se mudou).
3. **Summary**: `boto3 no requirements para os testes da esteira` → **Commit to feature/hom-obterdadoscurva**.
4. **Push origin**.
5. No GitHub → o PR → aba **Checks** / **Actions**: espere o **1-[FEAT] Build & PR** ficar verde → **Merge**.

---

## Se der erro

| O que aparece | O que fazer |
|---|---|
| `No module named 'requests'` / `'loguru'` | Confira se o `requirements.txt` ficou igual ao do Passo 1 |
| `No module named 'pytest_cov'` / erro de `--cov` | Me mande o print: a esteira pode instalar o `requirements-tests.txt` em outro passo |
| Artifactory 502 no `pip install` | Instabilidade: **Re-run failed jobs** |
| `Protected branch update failed for refs/heads/develop` | Commit foi para a `develop`: refaça na `feature/hom-obterdadoscurva` |

---

## Checklist

- [ ] `boto3>=1.28` no `app/requirements.txt` (sem `#`)
- [ ] `app/requirements-tests.txt` conferido
- [ ] testes locais `passed`
- [ ] commit + push na `feature/hom-obterdadoscurva`
- [ ] **1-[FEAT] Build & PR** verde
