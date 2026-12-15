Ontem avançamos bem na parte do XML. Agora a Lambda de gravação lê o template direto do bucket S3, e com isso conseguimos praticamente validar a geração do XML a partir dele. O arquivo foi gerado e salvo no bucket corretamente, já com a taxa calculada.

Hoje estou terminando de configurar o EFS. A permissão da Lambda para acessar o EFS já subiu pelo pipeline e está aplicada na role. Agora falta criar o ponto de montagem e o ponto de acesso, e conectar o EFS na Lambda.

Quando o EFS estiver pronto, vou validar o fluxo completo em DEV, desde a captura da curva até o XML gravado no diretório do Murex.

Depois disso, vou subir tudo para homologação para fazer o teste assíncrono. Em DEV não conseguimos fazer esse teste, porque a publicação dos eventos pelo Kafka só vai acontecer em HOM. Para isso vou precisar alinhar com o Iago a publicação no tópico.
