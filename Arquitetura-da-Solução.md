Nosso projeto é composto de uma API representando o serviço de gestão da lanchonete e um banco de dados SQL Server.

Adicionalmente, pensando em representar o ciclo de vida completo de um pedido, optamos por criar um serviço de pagamento _fake_ para simular o processamento de pagamento por um serviço externo. Esse serviço de pagamento também faz uso de um banco de dados SQL Server.

A comunicação entre os dois serviços acontece de maneira direta, via requisições HTTP, onde a API da lanchonete faz uma requisição de pagamento, informando uma URL para o serviço de pagamento comunique quando o pagamento for processado.

![Architecture_v3 drawio](https://github.com/BrunoICardoso/TechChallenge/assets/15067098/cde845e8-b088-41d0-9e42-cf4aad66700c)