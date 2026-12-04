Oi, El! Tudo bem?

Queria te atualizar sobre as curvas e pedir uma ajuda com o acesso ao Kafka.

Onde estamos:
- Autenticação: o token do STS está sendo gerado com os scopes certos.
- Cadastro: a API de cadastro de curvas responde normalmente (200) para CUD, CUI e ITLUP, com tipo e convenção de prazo.
- Pontos: aqui está o problema. Para as curvas do nosso escopo, a API devolve "Curva não existe ou não possui pontos para o dia solicitado", em várias datas diferentes.
- Para descartar erro na chamada, testei com a curva do exemplo da documentação (BRL_BRm0) e funcionou: o cadastro respondeu e os pontos vieram normalmente. Então a chamada está certa, o que falta são os pontos das nossas curvas.

Falei com o Matias e ele me orientou a pedir acesso ao Kafka. Encontrei o formulário no ServiceNow (Shared - Preços e Cálculos > Curvas > Solicitar Acesso Kafka), com o tópico ASSET CURVAS (gestao-de-riscos-informacao-calculo-curva-disponibilizada) e consumo por Connector.

Só que algumas partes eu ainda não sei como preencher:
1. Lista de RITMs por tópico: é obrigatório e pede o RITM da criação de um usuário sistêmico Consumer. Esse usuário eu preciso pedir antes ou já existe algum do fluxo de preços que dá para reaproveitar?
2. Grupos do GSI (G_IM8_TITULOS_E_VALORES_MOBILIARIOS_KAFKA_CONSUMER_DEV/HML/PRD): pelo formulário, são para consumo manual. Precisamos deles, já que o consumo será pelo Connector?
3. Sigla Consumidora: coloco IM8 ou a sigla da nossa aplicação?
4. Grupo de e-mail da squad e centro de custo: quais usamos?

Se puder me ajudar com isso, ou me indicar quem já fez esse processo, eu sigo com as solicitações.

Obrigado!
