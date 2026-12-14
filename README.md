# obterdadoscurva — cálculo da taxa nos pilares

Alteração pedida pelo Nath na daily de 11/12/2026: além de PU e fator, a captura passa a trazer a **taxa (%)** de cada pilar.

A API do IM8 devolve só o PU (`vlr_pont` / `valorPonto`). A taxa é **calculada** com a convenção da curva que vem do `cadastrocurvas` (`DC - 360`, `DU - 252`):

- Fator = 100000 / PU
- Exponencial (padrão): taxa = (fator ^ (base / dias) − 1) × 100
- Linear (variável `CAPITALIZACAO = "linear"`): taxa = (fator − 1) × base / dias × 100
- DC usa dias corridos; DU usa dias úteis. Convenção desconhecida: `taxa = null` (não inventa valor).

**Pendente:** confirmar com o Alex se a capitalização de cada curva é exponencial ou linear.

A Lambda de gravar dados já usa o campo `taxa` do pilar quando ele vem preenchido (mesma fórmula), então não precisa mexer nela.

**Testes:** 57 passed (4 novos).

---

## 1. `app/src/pilares_service.py` (substituir o arquivo inteiro)

```python
import os
import re
from datetime import datetime

from src.logger_config import logger

FATOR_BASE = 100000      # documentação: Fator = 100000 / PU (cálculo feito pelo sistema consumidor)


class RespostaPontosInvalida(ValueError):
    pass


def _convencao(convencao_prazo):
    """'DC - 360' -> ('dias_corridos', 360); 'DU - 252' -> ('dias_uteis', 252); desconhecida -> None."""
    m = re.search(r"(DC|DU)\D*(\d{3})", str(convencao_prazo or "").upper())
    if not m:
        return None
    return ("dias_uteis" if m.group(1) == "DU" else "dias_corridos"), int(m.group(2))


def calcular_taxa(pilar, convencao_prazo):
    """Taxa em % a partir do PU (a API do IM8 só devolve o PU; a taxa é calculada).
    Fator = 100000 / PU. Base e prazo vêm da convenção da curva (cadastrocurvas: 'DC - 360', 'DU - 252').
      exponencial (padrão): taxa = (fator ** (base / dias) - 1) * 100
      linear (CAPITALIZACAO=linear): taxa = (fator - 1) * base / dias * 100
    PENDENTE (Alex): confirmar a capitalização de cada curva. Convenção desconhecida -> None (não inventa taxa)."""
    convencao = _convencao(convencao_prazo)
    if not convencao:
        return None
    campo_dias, base = convencao
    try:
        dias = int(pilar.get(campo_dias))
    except (TypeError, ValueError):
        return None
    if dias <= 0:
        return None
    fator = pilar["fator"]
    if os.getenv("CAPITALIZACAO", "exponencial").lower() == "linear":
        return (fator - 1) * base / dias * 100
    return (fator ** (base / dias) - 1) * 100


def _data_iso(texto):
    """'2024-11-12' (pricing) ou '07/08/2022 00:00:00' (transfer) -> '2024-11-12'."""
    texto = str(texto or "").strip()
    for formato in ("%Y-%m-%d", "%d/%m/%Y %H:%M:%S", "%d/%m/%Y", "%Y-%m-%dT%H:%M:%S"):
        try:
            return datetime.strptime(texto[:19] if "T" in texto else texto, formato).strftime("%Y-%m-%d")
        except ValueError:
            continue
    return texto or None


def extrair_pontos(resposta):
    """Normaliza a resposta das duas APIs para uma lista de pontos no mesmo formato.

    Pricing (pontoscurvas):         {"success", "request", "result": [{dataVencimento, valorPonto, qtdDiasCorridos,
                                     qtdDiasUteis, indicadorVertice}], "errors"}
    Transfer (pontotransferencias): {"cod_curv", ..., "txt_objt_vlr_curv": [{dat_vcto, vlr_pont, qtd_dia_crri,
                                     qtd_dia_util, ind_vrte}]}
    """
    if not isinstance(resposta, dict):
        raise RespostaPontosInvalida("resposta de pontos não é um objeto JSON")

    if "result" in resposta:                                       # pricing (BASE / COMPOSTA)
        if resposta.get("success") is False:
            raise RespostaPontosInvalida(f"API de pontos retornou success=false: {resposta.get('errors')}")
        brutos, chaves = resposta.get("result") or [], ("dataVencimento", "valorPonto", "qtdDiasCorridos",
                                                         "qtdDiasUteis", "indicadorVertice")
    elif "txt_objt_vlr_curv" in resposta:                          # transfer
        brutos, chaves = resposta.get("txt_objt_vlr_curv") or [], ("dat_vcto", "vlr_pont", "qtd_dia_crri",
                                                                    "qtd_dia_util", "ind_vrte")
    else:
        raise RespostaPontosInvalida(f"formato de resposta desconhecido (chaves: {list(resposta)[:10]})")

    data, valor, corridos, uteis, vertice = chaves
    pontos = []
    for p in brutos:
        if not isinstance(p, dict):
            continue
        pontos.append({"data_vencimento": _data_iso(p.get(data)), "pu": p.get(valor),
                       "dias_corridos": p.get(corridos), "dias_uteis": p.get(uteis),
                       "vertice": int(p.get(vertice) or 0) == 1})
    return pontos


def filtrar_pilares(resposta, convencao_prazo=None):
    """Mantém só os vértices (indicadorVertice = 1), calcula o Fator = 100000 / PU e a taxa (%) pela convenção.
    Guia, seção 6.3: PU zerado (ou inválido) é ERRO FUNCIONAL da curva inteira, nunca descarte nem divisão
    automática; assim a curva não vai para o Murex com pilar faltando. Vértice com prazo 0 (o próprio dia) não
    é vencimento e fica de fora. Devolve (pontos_normalizados, pilares)."""
    pontos = extrair_pontos(resposta)
    pilares = []
    for p in pontos:
        if not p["vertice"]:
            continue                                               # ponto interpolado
        try:
            dias = int(p["dias_corridos"])
        except (TypeError, ValueError):
            raise RespostaPontosInvalida(f"vértice com prazo inválido: venc {p['data_vencimento']}, dias {p['dias_corridos']!r}")
        if dias <= 0:
            continue                                               # D0: não é vencimento
        try:
            pu = float(p["pu"])
        except (TypeError, ValueError):
            pu = None
        if pu is None or pu <= 0:
            raise RespostaPontosInvalida(f"vértice com PU zerado ou inválido (erro funcional, guia 6.3): "
                                         f"venc {p['data_vencimento']}, {dias} dc, PU {p['pu']!r}")
        pilar = {"data_vencimento": p["data_vencimento"], "dias_corridos": dias,
                 "dias_uteis": p["dias_uteis"], "pu": pu, "fator": FATOR_BASE / pu}
        pilar["taxa"] = calcular_taxa(pilar, convencao_prazo)
        pilares.append(pilar)
    sem_taxa = sum(1 for p in pilares if p["taxa"] is None)
    if sem_taxa:
        logger.warning("Pilares sem taxa calculada (convenção de prazo desconhecida ou prazo inválido).",
                       convencao_prazo=convencao_prazo, pilares_sem_taxa=sem_taxa)
    logger.info("Pilares filtrados.", total_pontos=len(pontos), total_pilares=len(pilares),
                convencao_prazo=convencao_prazo, capitalizacao=os.getenv("CAPITALIZACAO", "exponencial"))
    return pontos, pilares
```

## 2. `app/lambda_function.py` (alterar 1 linha)

Procure:
```python
            pontos, pilares = filtrar_pilares(resposta)
```
Troque por:
```python
            pontos, pilares = filtrar_pilares(resposta, curva.convencao_prazo)
```

## 3. `app/tests/test_pilares_service.py` (adicionar no final do arquivo)

```python
def _resposta_transfer(pu, dias_corridos, dias_uteis):
    return {"cod_curv": 6475, "txt_objt_vlr_curv": [
        {"dat_vcto": "11/12/2027 00:00:00", "vlr_pont": pu, "qtd_dia_crri": dias_corridos,
         "qtd_dia_util": dias_uteis, "ind_vrte": 1}]}


def test_taxa_exponencial_dc360():
    _, pilares = filtrar_pilares(_resposta_transfer(90000.0, 360, 250), "DC - 360")
    fator = 100000 / 90000.0
    assert pilares[0]["taxa"] == pytest.approx((fator - 1) * 100)          # 1 ano: (fator^1 - 1)
    _, pilares = filtrar_pilares(_resposta_transfer(95000.0, 180, 125), "DC - 360")
    assert pilares[0]["taxa"] == pytest.approx(((100000 / 95000.0) ** 2 - 1) * 100)


def test_taxa_du252_usa_dias_uteis():
    _, pilares = filtrar_pilares(_resposta_transfer(90000.0, 365, 252), "DU - 252")
    assert pilares[0]["taxa"] == pytest.approx((100000 / 90000.0 - 1) * 100)


def test_taxa_linear(monkeypatch):
    monkeypatch.setenv("CAPITALIZACAO", "linear")
    _, pilares = filtrar_pilares(_resposta_transfer(95000.0, 180, 125), "DC - 360")
    assert pilares[0]["taxa"] == pytest.approx((100000 / 95000.0 - 1) * 360 / 180 * 100)


def test_sem_convencao_nao_inventa_taxa():
    _, pilares = filtrar_pilares(_resposta_transfer(95000.0, 180, 125), None)
    assert pilares[0]["taxa"] is None
    assert pilares[0]["fator"] == pytest.approx(100000 / 95000.0)
```

## 4. Como conferir no teste da AWS

No resultado do teste síncrono, em `resultados[].mensagem_sqs.pilares[]`, cada pilar passa a ter:
```json
{"data_vencimento": "...", "dias_corridos": 360, "dias_uteis": 250, "pu": 92000.0, "fator": 1.0869565, "taxa": 8.6956}
```
