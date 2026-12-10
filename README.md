[{"payload": {"key": null, "value": {"codigo_curva": "1216", "nome_curva": "BRL_BRm0", "data_liberacao": "20261202", "data_inclusao": "2026-12-02T18:00:00Z"}}}]

#################################################################################
# Configurações básicas do recurso no ambiente de Desenvolvimento
#################################################################################
availability_zones = ["sa-east-1b", "sa-east-1c"]
function_name      = "gravardadosmurexuruguai"
runtime            = "python3.12"
handler            = "lambda_function.lambda_handler"
description        = "Consome a SQS de curvas e gera o XML do Murex Uruguai"
account_name       = "Tesourariamurex"
environment_variables = {
  "ENVIRONMENT"         = "DEV",
  "VALIDATE"            = "TRUE",
  "AWS_REGION_NAME"     = "sa-east-1",
  "TABLE_NAME"          = "",
  "DESTINO"             = "local",
  "SAIDA_DIR"           = "/tmp/curvas_xml",
  "TEMPLATES_BUCKET"    = "",
  "CURVAS_MUREX_CONFIG" = "curvas_murex_dev_teste.json",
  "LOG_JSON"            = "true"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
squad_id         = "Plataforma Offshore"
sigla            = "mx3"

timeout         = 25
memory_size     = 512
fila_curvas_arn = "arn:aws:sqs:sa-east-1:338890946726:murex-curves-queue-dev"
