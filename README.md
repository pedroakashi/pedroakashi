Bom dia, Danillo! Tudo bem?

Obrigado pelo atendimento do RITM. A role sfg-connect-direct-MX3-x-account-role
já está funcionando: a nossa Lambda (mx3-captura-sftp-dev) consegue assumir a role e
acessar o bucket b2b-receive-dev em dev.

Agora estou validando a captura dos arquivos, mas por enquanto a Lambda não encontrou
nada para ler. Para conferir, estou subindo uma versão nova da Lambda que lista o
conteúdo da pasta da MX3. Só que a pipeline está falhando por instabilidade no
Artifactory (timeout ao baixar pacotes), então ainda não consegui validar.

Enquanto isso, poderia me ajudar com três pontos?

1. Hoje existe algum arquivo dentro de b2b-receive-dev/MX3/?
2. O nome da pasta da sigla é "MX3/" (maiúsculo) ou "mx3/"?
3. Caso a pasta esteja vazia, conseguiria colocar um arquivo de teste
   (ex.: b2b-receive-dev/MX3/teste-mx3.txt, com qualquer conteúdo) para eu validar a leitura?

Obrigado!
