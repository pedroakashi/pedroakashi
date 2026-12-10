Teste 1: varrer datas (~10 minutos)

Esse evento pede a ITLUP e a USD_KLm0 em 12 dias úteis, de 24/11 a 09/12, de uma vez só (24 consultas, menos de 1 minuto):

[
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261209", "data_inclusao": "2026-12-09T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261208", "data_inclusao": "2026-12-08T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261207", "data_inclusao": "2026-12-07T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261204", "data_inclusao": "2026-12-04T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261203", "data_inclusao": "2026-12-03T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261202", "data_inclusao": "2026-12-02T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261201", "data_inclusao": "2026-12-01T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261130", "data_inclusao": "2026-11-30T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261127", "data_inclusao": "2026-11-27T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261126", "data_inclusao": "2026-11-26T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261125", "data_inclusao": "2026-11-25T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "6475", "nome_curva": "ITLUP_KLm0_RM01", "data_liberacao": "20261124", "data_inclusao": "2026-11-24T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261209", "data_inclusao": "2026-12-09T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261208", "data_inclusao": "2026-12-08T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261207", "data_inclusao": "2026-12-07T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261204", "data_inclusao": "2026-12-04T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261203", "data_inclusao": "2026-12-03T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261202", "data_inclusao": "2026-12-02T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261201", "data_inclusao": "2026-12-01T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261130", "data_inclusao": "2026-11-30T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261127", "data_inclusao": "2026-11-27T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261126", "data_inclusao": "2026-11-26T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261125", "data_inclusao": "2026-11-25T18:00:00Z"}}},
  {"payload": {"key": null, "value": {"codigo_curva": "2305", "nome_curva": "USD_KLm0_RM01", "data_liberacao": "20261124", "data_inclusao": "2026-11-24T18:00:00Z"}}}
]

Rode em modo Síncrono, para ver o resultado na tela. Se alguma data voltar CAPTURADA, achamos uma data com pontos e está resolvido para teste.

Teste 2: desligar o filtro de vértices (~5 minutos)

Hoje a Lambda pede os pontos com filtro_vertices=true, para a API devolver só os vértices. Uma hipótese é que essas curvas não têm vértices configurados em DEV, e aí a API responde "sem pontos" por causa do filtro. A BRL_BRm0, que foi cadastrada para teste, pode ter.

1. Vá em Configuração > Variáveis de ambiente > Editar > Adicionar variável de ambiente.
2. Chave: FILTRO_VERTICES. Valor: false.
3. Clique em Salvar e rode o mesmo evento do teste 1 de novo.

Essa alteração é só para o teste. O próximo deploy pelo Terraform apaga a variável sozinho, mas, se preferir, remova na mão depois.

Interpretando

* Teste 2 deu certo e o teste 1 não: a causa é o filtro de vértices. Eu ajusto a Lambda para buscar todos os pontos e separar os pilares no código, e vai num PR hoje.
* Teste 1 deu certo em alguma data: a Lambda está certa, só precisávamos da data. Uso essa data nos testes e na Lambda do XML.
* Nada deu certo: confirmado que é dado do IM8 em DEV. O caminho é pedir ao time do IM8, a mesma pessoa que cadastrou a BRL_BRm0, para gerar pontos de 2 ou 3 curvas do guia (sugiro a ITLUP, a CUI e a USD_KLm0) numa data, do mesmo jeito que fizeram com a BRL. Se chegar nisso, eu te monto a mensagem.

Me manda o resultado do teste 1 primeiro.
