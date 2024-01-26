## Descrição

Nosso projeto é composto de uma API representando o serviço de gestão da lanchonete e um banco de dados SQL Server.

Adicionalmente, pensando em representar o ciclo de vida completo de um pedido, optamos por criar um serviço de pagamento _fake_ para simular o processamento de pagamento por um serviço externo. Esse serviço de pagamento também faz uso de um banco de dados SQL Server.

A comunicação entre os dois serviços acontece de maneira direta, via requisições HTTP, onde a API da lanchonete faz uma requisição de pagamento, informando uma URL para o serviço de pagamento comunique quando o pagamento for processado.

![Architecture_v3 drawio](https://github.com/BrunoICardoso/TechChallenge/assets/15067098/cde845e8-b088-41d0-9e42-cf4aad66700c)

## Arquitetura k8s

A arquitetura de kubernetes é composta por 3 serviços:
- Serviço para API do BurgerRoyale
- Serviço para API do serviço de pagamento _fake_
- Servidor de banco de dados (Existem maneira mais eficazes para lidar com servidor de banco de dados, mas por facilitar a configuração e execução do mesmo para fins de testes, optamos por executá-lo também dentro de um container)

Os dois serviços de API possuem características similares. Ambos possuem HPA que utiliza métricas de servidor com base em CPU e memória, podendo possuir 1 ou 2 pods em execução.
Já o servidor de banco de dados é executado em apenas 1 pod. Possuímos apenas uma instância de servidor de banco de dados, porém com bancos separados.

O deployment dos 3 serviços obtém as imagens do DockerHub, inclusive das APIs desenvolvidas.

![Architecture_v2 drawio](https://github.com/BrunoICardoso/TechChallenge/assets/15067098/3ab88cd8-0661-442a-bde2-1e99638a048c)

## Explicação da arquitetura e demonstrativo de execução
[Link para o vídeo](https://youtu.be/Eky5FDs3v8A)