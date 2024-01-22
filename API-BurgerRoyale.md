Esta documentação tem como finalidade descrever os principais endpoints e sua utilização na solução do problema proposto.

## Cadastrar/editar cliente

O cadastro do cliente é realizado pelo endpoint de cadastro de usuário, informando o CPF, nome, email e tipo do usuário. Esse endpoint é responsável pelo cadastro de qualquer tipo de usuário, não exclusivamente de clientes.

`POST /api/User`
`PUT /api/User/{userId}`

```json
{
  "cpf": "<string>",
  "name": "<string>",
  "email": "<string>",
  "userType": 1
}
```

## Ver detalhes/excluir cliente

`GET /api/User/{userId}`
`DELETE /api/User/{userId}`

## Identificação do cliente via CPF

A identificação do cliente por CPF é realizado por um endpoint de login por CPF.
Este endpoint não tem a finalidade realizar um login "real" com o retorno de um token de autorização, apenas retorna as informações do usuário solicitado.

`POST /api/Login`

```json
{
  "cpf": "<string>"
}
```

## Gestão de produtos

Existe a possibilidade listar, ver detalhes, cadastrar, editar ou excluir os produtos da aplicação.

### Listar produtos

`GET /api/Product?productCategory=1`

Os produtos podem ser filtrados por categoria (lanche, acompanhamento, sobremesa ou bebida). Se nenhuma categoria for informada, todos produtos são retornados.

### Cadastrar/editar produto

`POST /api/Product`

`PUT /api/Product/{productId}`

```json
{
  "name": "<string>",
  "category": 1,
  "description": "<string>",
  "price": "<double>"
}
```

### Ver detalhes/excluir produto

`GET /api/Product/{productId}`

`DELETE /api/Product/{productId}`

## Gestão de pedidos

Existe a possibilidade listar, criar, atualizar status ou remover pedidos.

### Criar pedido

Para criar um pedido é opcional informar o id de um usuário (de acordo com a opção do usuário estar cadastrado e se identificar por CPF ou com a opção de querer realizar o pedido de maneira anônima) e deve ser informado os produtos e a quantidade de cada produto desejado.

`POST /api/Order`

```json
{
  "userId": "<uuid - optional>",
  "orderProducts": [
    {
      "productId": "<uuid>",
      "quantity": "<integer>"
    },
    {
      "productId": "<uuid>",
      "quantity": "<integer>"
    }
  ]
}
```

### Atualizar status do pedido

`PUT /api/Order/{orderId}?orderStatus=1`

### Detalhes do pedido

`GET /api/Order/{orderId}`

### Excluir pedido

`DELETE /api/Order/{orderId}`

### Listar pedidos

`GET /api/Order?orderStatus=2`

Os pedidos podem ser filtrados por status (recebido, em preparação, pronto ou finalizado). Se nenhum status for informado, todos os pedidos são retornados.

### Aprovar pedido

Para aprovar o pedido é necessário informar o id do pedido que está sendo aprovado. Ao aprovar o pedido o seu status é alterado para Pagamento Aprovado.

`POST /api/Order/{orderId}/approve`

***

Obs.: Sugerimos que, para verificar o payload completo a ser enviado em cada endpoint, assim como outros endpoints disponíveis, seja consultada a documentação do Swagger disponibilizada na API e/ou a collection do Postman disponibilizada no repositório.