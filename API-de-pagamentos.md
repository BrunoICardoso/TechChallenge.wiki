### Criar requisição de pagamento

A criação de uma requisição de pagamento é realizado pelo endpoint de pagamentos, informando qual o valor a ser pago, o identificador do pedido e a URL que será chamada quando o pagamento for feito.

`POST /api/payments`

```json
{
  "amount": "<double>",
  "clientIdentifier": "<uuid>",
  "callbackUrl": "<string>",
}
```
### Consulta de requisição de pagamento

É possível ver os detalhes de uma requisição de pagamento informando o identificador da requisição de pagamento.

`GET /api/payments/{paymentRequesterId}`

### Efetuar pagamento

Para efetuar um pagamento é necessário informar qual o identificador da requisição de pagamento.

`POST/api/payments/{paymentRequesterId}:pay`

