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

Quando isto ocorrer, o Backoffice será notificado através da URL cadastrada na webhook anteriormente configurada. O payload será similar ao seguinte, que possui todas as informações da venda:

```
{
  "action": "sale",
  "data": {
    "uuid": "5150dffd-b81e-4412-b444-0c730a4f46ac",
    "company_uuid": "ae245bf1-3ce8-4d1a-8e16-5a0d311ef359",
    "pos_operator_uuid": "0645b090-89d5-4bc4-b6ce-3c7cd0bec5d1",
    "status": "active",
    "cpf": null,
    "created_at": "2018-04-06T18:04:04.099Z",
    "activated_at": "2018-04-06T18:17:45.076Z",
    "customer": null,
    "cart_items": [
      {
        "quantity": "1.0",
        "sellable": {
          "type": "product",
          "category_uuid": null,
          "code": "TEST8096",
          "company_uuid": "ae245bf1-3ce8-4d1a-8e16-5a0d311ef359",
          "name": "Teste Webhooks",
          "sell_value": 5000,
          "is_snapshot": true,
          "updated_at": "2018-04-06T15:34:25.881Z",
          "uuid": "5150dffd-b81e-4412-b444-0c730a4f46ac:5150dffd-b81e-4412-b444-0c730a4f46ac:e5a48338-2ecf-4502-8e55-0d893144efec",
          "stock_count": "-11.0",
          "unit_label": "UNID",
          "variations": [],
          "image_url": null,
          "custom_sell_value": false,
          "deleted": false,
          "created_at": "2018-04-06T15:33:56.173Z",
          "account_uuid": "ad9e9e42-95a3-406f-866d-ad76ed6de5da",
          "restock_count": 0,
          "taxes": null,
          "cost_value": null,
          "origin": "retail",
          "featured_images": [],
          "metadata": {},
          "stock_value": -55000,
          "products_uuids": null
        },
        "returned_quantity": "0.0",
        "discount": 0
      }
    ],
    "payments": [
      {
        "amount": 5000,
        "company_uuid": "ae245bf1-3ce8-4d1a-8e16-5a0d311ef359",
        "metadata": {
          "installments": "1",
          "cashback": 0
        },
        "type": "money",
        "processed_at": "2018-04-06T18:17:57.794Z",
        "status": "done",
        "uuid": "7f38c9bb-b29d-49a1-a389-20edff4dc044",
        "sale_uuid": "5150dffd-b81e-4412-b444-0c730a4f46ac",
        "account_uuid": "ad9e9e42-95a3-406f-866d-ad76ed6de5da",
        "real_amount": 5000,
        "sale": {
          "type": "receipt",
          "number": 26,
          "status": "active"
        }
      }
    ],
    "updated_at": "2018-04-06T18:17:45.050Z",
    "salesman_uuid": "0645b090-89d5-4bc4-b6ce-3c7cd0bec5d1",
    "account_uuid": "ad9e9e42-95a3-406f-866d-ad76ed6de5da",
    "document": {
      "type": "receipt",
      "account_uuid": "ad9e9e42-95a3-406f-866d-ad76ed6de5da",
      "company_uuid": "ae245bf1-3ce8-4d1a-8e16-5a0d311ef359",
      "number": 26,
      "serie": 1,
      "status": "issued",
      "uuid": "d6d23142-b1a3-461d-90e8-5c029f8961b9",
      "sale_uuid": "5150dffd-b81e-4412-b444-0c730a4f46ac",
      "is_contingency": false
    },
    "email": null,
    "device_uuid": "e4b86cf176f8ecd6",
    "notes": null,
    "processed_integrations": [],
    "cash_register_report_uuid": null,
    "tip": 0,
    "total_value": 5000,
    "service_rate": 0,
    "origin": "retail",
    "delivery_address": {},
    "cotation": null
  }
}
``` 

### Leia mais sobre
- [Autenticando requisições via API](https://github.com/pdvend/plug-and-play-docs/wiki/Autenticando-requisi%C3%A7%C3%B5es-via-API)
- [Cadastrando e autenticando Webhooks](https://github.com/pdvend/plug-and-play-docs/wiki/Cadastrando-e-autenticando-Webhooks)