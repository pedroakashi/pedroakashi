Sim. Esse curl dá para rodar no Insomnia (ou no Postman), e é uma boa forma de consultar a API do IM8 direto, sem passar pela Lambda. São duas chamadas: primeiro o token, depois os pontos.

1. Gere o token no STS

Crie uma requisição:

* Método: GET (é como a nossa Lambda faz e funciona)
* URL: https://des-sts-int.mbi.cloud.ihf/api/oauth/token
* Body: escolha Form URL Encoded e adicione:

Nome	Valor
grant_type	client_credentials
client_id	o client ID do app lambdacurva (DEV)
client_secret	o secret do app, copiado do Portal de Credenciais

Clique em Send. A resposta traz um access_token. Copie o valor dele.

2. Consulte os pontos

Crie outra requisição:

* Método: GET
* URL: https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf/curvas/v1/pontoscurvas/BRL_BRm0?data_execucao=20261202&filtro_vertices=true
* Headers:

Header	Valor
Authorization	Bearer <o access_token do passo 1>
x-itau-apikey	o client ID (o mesmo do passo 1)
x-itau-correlationID	qualquer UUID, por exemplo 11111111-2222-3333-4444-555555555555
Accept-Encoding	gzip

Ao clicar em Send, deve voltar o JSON com "success": true e os 53 pontos.

Para que serve

Dá para testar rápido outras curvas e datas, só trocando o nome e a data na URL, sem rodar a Lambda. O cadastro também funciona:

https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf/curvas/v1/cadastrocurvas?NomCurv=ITLUP_KLm0_RM01&ApenasUltimaVersao=true
