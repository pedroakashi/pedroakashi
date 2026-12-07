availability_zones = ["sa-east-1a", "sa-east-1b", "sa-east-1c"]
function_name      = "obterdadoscurva"
runtime            = "python3.12"
handler            = "lambda_function.lambda_handler"
description        = "Captura de curvas IM8 para o Murex Uruguai"
account_name       = "Tesourariamurex-dev"
environment_variables = {
  "ENVIRONMENT"          = "DEV",
  "VALIDATE"             = "TRUE",
  "AWS_REGION_NAME"      = "sa-east-1",
  "SECRET_MANAGER_NAME"  = "InfraSecretsMX3",
  "AWS_LAMBDA_CLIENT_ID" = "CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA",
  "AWS_LAMBDA_SECRET_ID" = "SECRET_ID_LAMBDA_OBTER_DADOS_CURVA",
  "URLSts"               = "https://des-sts-int.mbi.cloud.ihf",
  "URL_IM8_CURVAS"       = "https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf",
  "CA_CERT_PATH"         = "/opt/certs/ca_bundle.crt",
  "FILA_CURVAS_URL"      = "https://sqs.sa-east-1.amazonaws.com/338890946726/<NOME-DA-FILA>",
  "TABLE_NAME"           = "",
  "CURVAS_PERMITIDAS"    = "*",
  "LOG_JSON"             = "true"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
squad_id         = "Plataforma Offshore"
sigla            = "mx3"

memory_size = 512
timeout     = 240
layers      = ["arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15"]

datadog_configuration = {
  enable = false        # true quando tiver a api_key do serviço (OllyUtils)
  tags = {
    "sigla"          = "mx3"
    "squad"          = "Plataforma Offshore"
    "condominio"     = "devops"
    "produto"        = "Tesourariamurex"
    "jornada"        = "integracao-curvas"
    "fluxo"          = "obterdadoscurva"
    "cloud_provider" = "aws"
    "account_id"     = "338890946726"
    "sigla_app"      = "MX3-L1001"
    "repo_url"       = "https://github.com/itau-corp/itau-mx3-app-lambdacurvas"
  }
  api_key       = "<api key do OllyUtils>"
  service       = "curvas-mx3-obterdadoscurva"
  trace_enabled = false
}
