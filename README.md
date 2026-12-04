Validei a chamada da API de pontos usando a curva do exemplo da documentação (BRL_BRm0). O cadastro e os pontos vieram normalmente, então a autenticação e a chamada estão certas. As curvas do nosso escopo (CUD, CUI, ITLUP) continuam sem pontos em DEV.
• Falei com o Matias, e ele orientou pedir acesso ao Kafka. Encontrei o formulário no ServiceNow: Shared - Preços e Cálculos > Curvas > Solicitar Acesso Kafka. O tópico é o ASSET CURVAS (gestao-de-riscos-informacao-calculo-curva-disponibilizada), com consumo por Connector, que é o formato que a nossa Lambda de captura já espera.
• Na SQS, montei o teste da fila: um script que publica, consome e manda para a DLQ, mais o passo a passo pelo console. Na simulação funcionou: a mensagem é entregue, gera o XML, e depois de 3 falhas vai para a DLQ. Na VDI, o Python não consegue acessar a AWS (a rede fecha a conexão e o PowerShell é bloqueado), então o teste real da fila vai ser pelo console ou depois do deploy.
• Ajustei o código para tratar PU zerado como erro funcional, como pede o guia, e organizei a documentação da SQS e do DynamoDB.

Próximos passos:

• Abrir a solicitação de acesso ao Kafka.
• Testar a fila pelo console com o dado real da BRL_BRm0.

Impedimentos / dúvidas:

• Para o formulário do Kafka, preciso do RITM do usuário sistêmico Consumer (criar um novo ou reaproveitar o de preços?), da sigla consumidora, do grupo de e-mail e do centro de custo. Também preciso saber se os grupos do GSI são necessários.
• Continuo sem pontos para as curvas do escopo em DEV.

Se quiser falar em menos de um minuto: "Validei a API de pontos com a curva da documentação e funcionou, então o problema é falta de pontos das nossas curvas em DEV. O Matias orientou pedir acesso ao Kafka; achei o formulário, mas preciso de algumas informações (RITM do usuário Consumer, sigla, centro de custo). Na SQS, o teste está pronto e funcionou na simulação. Na VDI o Python não acessa a AWS, então vou testar pelo console."
