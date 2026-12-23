# Preencher todos os campos com (Obrigatorio)

project:
  language: python

build:
  python-version: '3.12'      # Default: '3.11'. Versao que o projeto sera buildado
  working-directory: 'app'    # Default: '.'. Pasta onde se encontra o projeto
  architecture: 'x64'         # Default: 'x64'. Arquitetura a qual sera feito o build
  requirement-path: 'requirements.txt'

test:
  working-directory: 'app'
  requirement-path: 'requirements-tests.txt'

publish:
  exclude-folder-or-file: 'off'
  deploy-only: '.'
  copy-all-dependency: true
  install-dependency-path: '.'

infra:
  terraform:
    version: "1.5.7"                    # Versao do Terraform a ser utilizada
    working-directory: 'infra/'         # Obrigatorio informar o Path de infraestrutura
    aws-statefile-acl: "private"
    aws-s3-data-retention: 0
    aws-s3-data-classification: "Interna"
    aws-tech-team-email: "<<EMAIL_TIME_TECNICO>>"        # mesmo valor do tech_team_email do terraform.tfvars
    aws-owner-contact-email: "<<EMAIL_OWNER_DA_CONTA>>"  # mesmo valor do owner_team_email do terraform.tfvars
    destroy: "false"

deploy:
  aws:
    dev:
      account: "<<CONTA_DEV_12_DIGITOS>>"     # ID numerico da conta de DEV, sem tracos
      region: "sa-east-1"
    hom:
      account: "<<CONTA_HOM_12_DIGITOS>>"     # ID numerico da conta de HOM, sem tracos
      region: "sa-east-1"
    prod:
      account: "<<CONTA_PROD_12_DIGITOS>>"    # ID numerico da conta de PROD, sem tracos
      region: "sa-east-1"

quality:
  sonar:
    language: python
    working-directory: 'app'
    projectPropertiesPath: ''
    parameters: ''

security:
  fortify:
    environment-analyse: 'public_cloud'
    sigla-app: '<<SIGLA_APP_NO_BOH>>'        # codigo da app cadastrada no BOH (copiar do repo de curvas)
    sigla: 'MX3'
    nome-aws: '<<NOME_DA_APLICACAO_NO_BOH>>' # nome da aplicacao no BOH (copiar do repo de curvas)
    produto-aws: 'Tesourariamurex'           # nome da conta AWS (mesmo account_name do terraform.tfvars)

taac:
  dev:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"

p4all:
  dev:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
  hom:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
