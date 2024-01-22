Este guia tem o objetivo de orientar em ordem as chamadas a cada endpoint, de modo que simule o fluxo de um pedido da lanchonete.

Verificar as URLs que as APIs estão sendo executadas, mas a princípio estarão executando em:
- Burger Royale: http://localhost:30000 
- Fake Payment Service: http://localhost:30001 (Única requisição desse tutorial a ser executada nessa API é a realização de pagamento do pedido)

## Identificação do cliente (Opcional)

1. [Cadastro de cliente](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale#cadastrareditar-cliente)
2. [Identifcação do cliente](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale#identifica%C3%A7%C3%A3o-do-cliente-via-cpf)

    a. Este endpoint retorna o id do usuário. Copiar essa informação caso queira realizar o pedido com o usuário identificado.

## Consulta de produtos

3.  [Consulta de produtos disponíveis](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale#listar-produtos)
    
    a. Os produtos podem ser filtrados por tipo
    
    b. Copiar o id dos produtos desejados no pedido

## Realização do pedido

4. [Realizar pedido](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale#criar-pedido)

    a. Se deseja identificar o usuário, informar o id obtido anteriormente

    b. Passar os ids dos produtos desejados no pedido, junto a quantidade

    c. Na realização do pedido, será retornado o id do pedido, assim como o id da requisição de pagamento. Ambas informações são importantes: a primeira para consulta do status do pedido e a segunda para simularmos o pagamento e seguimento do fluxo do pedido.

    d. O status do pedido estará como "Recebido"

5. [Listar todos pedidos](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale#listar-pedidos)

6. [Detalhes do pedido realizado](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale#detalhes-do-pedido)

    a. Este endpoint pode ser utilizado após qualquer um dos passos seguintes a fim de verificar o status do pedido

## Realização de pagamento

7. [Realizar pagamento do pedido](https://github.com/BrunoICardoso/TechChallenge/wiki/API-de-pagamentos#efetuar-pagamento)

    a. Utilizar id da requisição de pagamento retornado na realização do pedido

    b. A realização do pagamento deve atualizar automaticamente o status do pedido para

    c. Neste momento o status do pedido deverá estar como "Pagamento aprovado"

## Atualizações de status do pedido

8. [Atualização de status do pedido](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale#atualizar-status-do-pedido)

    a. Atualizar o pedido para "Em preparação", status 2

    b. Atualizar o pedido para "Pronto", status 3

    c. Atualizar o pedido para "Finalizado/Entregue", status 4

## Observações

Para consultar a documentação completa das APIs, verificar as seguintes documentações:

- [Burger Royale API](https://github.com/BrunoICardoso/TechChallenge/wiki/API-BurgerRoyale)

- [Fake Payment Service API](https://github.com/BrunoICardoso/TechChallenge/wiki/API-de-pagamentos)