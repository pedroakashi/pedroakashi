######################################
# Parametros obrigatorios NAO ALTERAR
######################################

env    = "dev"
region = "sa-east-1"

description             = "KMS key to be used in the IFaaS"
alias                   = "alias/mx3-captura-sftp-dev"
deletion_window_in_days = 10
enable_key_rotation     = true

tags = {
    Environment         = "dev"
    Automation          = "Terraform"
    tech-team-email     = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    owner-contact-email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    FeatureName         = "mx3-captura-sftp"
    kms_type            = "internal"
}

######################################
# Parametros para o deploy do SQS
######################################

sqsname        = "mx3-captura-sftp-dev"  ## Nome do SQS na sua conta
account_id     = 338890946726            ## Conta de desenvolvimento (Tesourariamurex)
account_id_sns = 645236067732            ## NAO ALTERAR (conta Hubble dev)

######################################
# TAGs necessarias
######################################

tech_team_email         = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"  ## usado na tag da fila (main.tf)
sqs_data_classification = "Interna"    # Os valores permitidos sao: "Restrita", "Interna", "Confidencial", "Publica"
