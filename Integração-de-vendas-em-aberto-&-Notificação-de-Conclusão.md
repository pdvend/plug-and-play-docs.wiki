Este caso considera a necessidade de disponibilizar vendas em aberto (a.k.a. pedidos) na solução da PDVend através de um sistema externo e receber notificações de faturamento ou cancelamento.

### Agentes 
- Sistema que envia pedidos e recebe notificações de conclusão/cancelamento (`Backoffice`)
- PDVend Plug and Play (`Plug and Play`, `PnP`)
- Ponto de Venda (`Ponto de Venda`, `PDV`)

### Premissas
- Existe uma empresa cadastrada no PnP para que a integração seja configurada.
- Existe, nesta empresa, um usuário cadastrado para integração.
- O Backoffice gerou um token de acesso através da configuração do usuário.
- Existe uma webhook cadastrada para o recebimento de atualizações de vendas na empresa

### Passos p/ Integração

##### Seleção dos itens
O Backoffice selecionará os itens que devem ser faturados pelo PDV na própria interface. Nesse passo, não há interferência do PnP.

##### Registro da venda em aberto (pedido)
Após o término da escolha, o Backoffice fará a primeira chamada para o PnP, registrando que uma venda foi iniciada mas ainda não finalizada. Para isso, enviará a seguinte requisição para a API:

```
POST /v1/sales.json

{
  "uuid": "a44486a0-2151-48da-b6e8-c4688e4dfed2",
  "status": "open",
  "cart_items": [
    {
      "quantity": 10,
      "discount": 0,
      "sellable": {
        "code": "COD",
        "taxes": {
          "cest": "0000000",
          "cfop": "5405",
          "csosn": "500",
          "ncm": "00000000",
          "pis": "49",
          "cofins": "49",
          "origin": "0",
          "use_default_configuration": false
        },
        "name": "Nome do Produto",
        "sell_value": 10000,
        "type": "product",
        "unit_label": "UNID",
        "uuid": "a37d9353-3b4b-4104-abc1-b1966636569c"
      }
    }
  ],
  "customer": {
    "uuid": "8dcd70cb-be2e-4a38-834f-9f1dc9038487",
    "name": "Nome do Cliente",
    "identification": "67614546628",
    "email": "felipe.cabral@email.com"
  }
}
```

É interessante ressaltar alguns pontos em relação à requisição feita:
- O UUID do pedido e dos produtos são gerado pelo Backoffice, preferencialmente no formato UUID v4 segundo a [RFC 4122](https://www.ietf.org/rfc/rfc4122.txt), no entanto, podendo ser um identificador único do produto em outro formato.
- O atributo `status` como `open` indica que a entidade é um pedido e não venda já finalizada no momento da requisição.
- `cart_items` é uma array de itens que serão vendidos, contendo a quantidade, o valor do desconto (centavos) e o produto que será vendido. É possível enviar, no nó `cart_items[].sellable` apenas o UUID (`cart_items[].sellable.uuid`) ou toda a entidade `Sellable`, que, caso não exista (a checagem é feita pelo UUID), será criada.
- `customer` é o objeto que identifica o cliente daquela venda e não é obrigatório. Caso já exista o cadastro do cliente, é possível enviar apenas o UUID no nó `customer.uuid`.

Para detalhes acerca do retorno desta requisição, consulte a [Documentação da API](http://docs.plug-and-play.pdvend.com.br/).

##### Finalizando a Venda
Seguindo o fluxo do caso de uso, a venda será faturada/finalizada no PDV. Nesse ponto, o aplicativo android do PnP irá realizar a finalização da venda e emissão do documento fiscal.

Quando isto ocorrer, o Backoffice será notificado através da URL cadastrada na webhook anteriormente configurada. 

### Leia mais sobre
- [Autenticando requisições via API](https://github.com/pdvend/plug-and-play-docs/wiki/Autenticando-requisi%C3%A7%C3%B5es-via-API)
- [Cadastrando e autenticando Webhooks](https://github.com/pdvend/plug-and-play-docs/wiki/Cadastrando-e-autenticando-Webhooks)