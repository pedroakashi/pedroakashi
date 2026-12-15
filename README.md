"""Gera no seu computador o MESMO XML que a gravardadosmurexuruguai gerou na AWS.

Uso (na raiz do repo da gravação):
    python AAAA/gerar_xml_local.py item_usd.json

item_usd.json = o item da tabela murex-curves-capture-dev copiado do console do DynamoDB
(aceita o JSON normal ou o "JSON do DynamoDB", com {"S": ...}, {"N": ...}).
Usa o mesmo código, o mesmo template e a mesma configuração Murex da Lambda.
Só para conferência local: não precisa (nem deve) ir no commit.
"""
import hashlib
import json
import os
import sys
from decimal import Decimal

RAIZ = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
sys.path.insert(0, os.path.join(RAIZ, "app"))
os.environ.setdefault("CURVAS_MUREX_CONFIG", "curvas_murex_dev_teste.json")
os.environ.pop("TEMPLATES_BUCKET", None)              # usa o template local (app/src/curva_template.xml)

from src.mensagem_model import ler_mensagem          # noqa: E402
from src.template_service import obter_template      # noqa: E402
from src.xml_curva_service import gerar_xml          # noqa: E402

TIPOS = {"S", "N", "BOOL", "NULL", "M", "L", "SS", "NS"}


def _eh_tipado(v):
    return isinstance(v, dict) and len(v) == 1 and next(iter(v)) in TIPOS


def _desembrulhar(v):
    """Converte o "JSON do DynamoDB" ({"S": "x"}, {"N": "1"}, {"M": {...}}, {"L": [...]}) para valores normais."""
    if _eh_tipado(v):
        tipo, valor = next(iter(v.items()))
        if tipo == "S":
            return valor
        if tipo == "N":
            return Decimal(valor)
        if tipo == "BOOL":
            return valor
        if tipo == "NULL":
            return None
        if tipo == "M":
            return {k: _desembrulhar(x) for k, x in valor.items()}
        if tipo == "L":
            return [_desembrulhar(x) for x in valor]
        return valor
    if isinstance(v, dict):
        return {k: _desembrulhar(x) for k, x in v.items()}
    if isinstance(v, list):
        return [_desembrulhar(x) for x in v]
    return v


def main(caminho):
    with open(caminho, encoding="utf-8-sig") as f:
        item = _desembrulhar(json.load(f))
    if "Item" in item and isinstance(item["Item"], dict):
        item = item["Item"]
    evento = item.get("sourceEvent") or {}
    if isinstance(evento, str):
        evento = json.loads(evento)
    curva = {"codigo_curva": str(item.get("curveCode") or evento.get("codigo_curva") or ""),
             "nome_curva": item.get("curveName") or evento.get("nome_curva"),
             "tipo_curva": item.get("curveType") or evento.get("tipo_curva"),
             "data_liberacao": str(item.get("releaseDate") or evento.get("data_liberacao") or item.get("executionDate") or ""),
             "data_execucao": str(item.get("executionDate") or evento.get("data_execucao") or ""),
             "data_inclusao": evento.get("data_inclusao") or item.get("SK", "").replace("EVENT#", ""),
             "convencao_prazo": item.get("conventionPrazo") or evento.get("convencao_prazo")}
    _, curva, pilares = ler_mensagem({"correlation_id": item.get("correlationId"), "curva": curva,
                                      "pilares": item.get("pillars")})
    template, origem = obter_template()
    conteudo = gerar_xml(template, curva, pilares)
    nome = f"{curva['nome_curva']}_{curva['data_execucao']}.xml"
    saida = os.path.join(os.path.dirname(os.path.abspath(caminho)), nome)
    with open(saida, "w", encoding="utf-8", newline="\n") as f:
        f.write(conteudo)
    dados = conteudo.encode("utf-8")
    print(f"XML gerado: {saida}")
    print(f"  pilares: {len(pilares)}")
    print(f"  bytes:   {len(dados)}   (compare com deliveredBytes do item)")
    print(f"  sha256:  {hashlib.sha256(dados).hexdigest()}   (compare com deliveredFileHash do item)")


if __name__ == "__main__":
    if len(sys.argv) != 2:
        sys.exit("Uso: python AAAA/gerar_xml_local.py item_usd.json")
    main(sys.argv[1])
