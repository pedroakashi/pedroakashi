import json

import lambda_function


def test_validate_message():
    """Evento sem os campos da curva: a Lambda não quebra, marca INVALIDO."""
    retorno = lambda_function.lambda_handler({"numero": "10", "context": "Null"}, None)
    json.dumps(retorno)                                   # retorno serializável
    assert retorno["resultados"][0]["status"] == "INVALIDO"


def test_validate_message_exception():
    """Evento de curva fora do escopo: ignorado sem chamar STS/API."""
    evento = {"payload": {"value": {"codigo_curva": "9999", "nome_curva": "FORA",
                                    "data_liberacao": "20261126",
                                    "data_inclusao": "2026-11-26T18:05:00Z"}}}
    retorno = lambda_function.lambda_handler(evento, None)
    assert retorno["resultados"][0]["status"] == "IGNORADA"
