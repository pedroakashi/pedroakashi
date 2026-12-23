###########################################################################
# Configurações básicas do recurso no ambiente de Desenvolvimento
###########################################################################
availability_zones = ["sa-east-1a", "sa-east-1b", "sa-east-1c"]           # Availability Zones da função
custom_subnet_ids  = [                                                  # Subnets PRIVATESUBNET-EKS-ECS (as VPC-PRODUCT-PRIVATE estao sem IP)
  "subnet-0d229abdbb24948a8",                                           # PRIVATESUBNET-EKS-ECS-1A
  "subnet-0c140c61a11f789c3",                                           # PRIVATESUBNET-EKS-ECS-1B
  "subnet-058854f96731a1d9c"                                            # PRIVATESUBNET-EKS-ECS-1C
]
function_name      = "mx3-captura-sftp-dev"                              # Nome da função Lambda.
runtime            = "python3.12"                                        # Versão do Runtime.
handler            = "lambda_function.lambda_handler"                    # Handler da função Lambda.
description        = "Captura de arquivos recebidos via SFTP (FTF / Squad Hubble)"
account_name       = "Tesourariamurex"                                   # Nome da conta AWS.
environment_variables = {                                                # Variáveis de ambiente da função Lambda.
  "ENVIRONMENT"             = "DEV",
  "HUBBLE_ROLE_ARN"         = "arn:aws:iam::645236067732:role/sfg-connect-direct-MX3-x-account-role",
  "SFG_BUCKET_RECEIVE"      = "b2b-receive-dev",
  "SFG_PREFIX"              = "MX3",
  "BUCKET_ENTRADA"          = "mx3-sftp-entrada-dev",
  "TRANSFORMADORA_FUNCTION" = "mx3-transformadora-sftp-dev"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"      # Email do owner da conta AWS.
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"      # Email do time técnico responsável pelo recurso.
squad_id         = "Plataforma Offshore"                                 # ID da Squad responsável pelo recurso.
sigla            = "mx3"                                                 # Sigla do time responsável pelo recurso.

###########################################################################
# O módulo já cria por padrão um security group para a lambda, use a seção abaixo se quiser adicionar
# OBS: No produto Lambda não é necessário configurar as regras de inbound
# Por padrão o módulo já adiciona regras de outbound para os seguintes IPs e portas:
# 0.0.0.0/0:443, 10.0.0.0/8:ALL, 172.16.0.0/12:ALL, 192.168.0.0/16:ALL
###########################################################################
# egress_rules = [
#   {
#     description     = "Regra de outbound adicional"
#     from_port       = 443
#     to_port         = 443
#     protocol        = "tcp"
#     cidr_blocks     = ["192.168.0.0/16"]
#     self            = false
#     security_groups = null
#     prefix_list_ids = null
#   }
# ]

###########################################################################
# Configuração do CodeDeploy
###########################################################################
deployment_alias                   = "dev"                               # Alias do ambiente de deploy.
deployment_auto_rollback_using_cw  = false                               # Habilita auto rollback.
deployment_auto_rollback_using_cw_mode = "CONSERVATIVE"                  # CONSERVATIVE (default).
deployment_strategy                = "CodeDeployDefault.LambdaAllAtOnce" # Estratégia de deploy.

###########################################################################
# Configuração do Datadog Agent
# OBS: em dev e hom a api_key é obrigatória e precisa começar com 'org-itau-<ambiente>-'
###########################################################################
datadog_configuration = {
  enable = false
  tags = {
    "sigla"      = "mx3"
    "condominio" = "devops"
  }
  api_key       = "org-itau-dev-mx3-tesourariamurex-captura-sftp"
  service       = "mx3-tesourariamurex-captura-sftp"
  trace_enabled = false
}

###########################################################################
# Configurações avançadas
# CloudWatch Logs habilitado (obrigatório enquanto o Datadog estiver com enable = false)
###########################################################################
disable_cloudwatch_logs = false
