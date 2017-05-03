Este caso considera que seja que o cliente utilize, em primeiro momento, um terminal de auto-atendimento para selecionar quais os itens que ele deseja adquirir. 

Na sequência, o cliente vai até o caixa que, com ajuda de um PDV, identifica a venda que o cliente iniciou, recebe os pagamentos e finaliza o atendimento entregando os produtos.

### Agentes 
- Terminal de Auto-Atendimento (`Terminal`)
- Sistema que controla o terminal de auto-atendimento (`Backoffice`)
- PDVend Plug and Play (`Plug and Play`, `PnP`)
- Ponto de Venda (`Ponto de Venda`, `PDV`)

### Premissas
- O Backoffice possui o registro no Plug and Play, portanto, possui `Application Key` e Application Secret
- O Backoffice cadastrou a empresa (Ver `Companies` na [Documentação da API](http://docs.plug-and-play.pdvend.com.br/)) que possui os produtos que serão vendidos.
- O Backoffice cadastrou os produtos que serão vendidos (Ver `Sellables` na [Documentação da API](http://docs.plug-and-play.pdvend.com.br/)).
- O Backoffice cadastrou, no mínimo, um usuário na empresa na qual os produtos serão vendidos. Para fins de exemplo, 
- O Ponto de Venda já realizou login com o usuário do passo anterior.

Para fins de exemplo, considera-se que os recursos criados têm esses UUIDs e URL de Webhook:
- Empresa: `7a991ba5-2a00-4346-8124-b5eec764de04`
- Produto: `f573987c-3ea7-4d4f-a3b8-4d4224e4877b`
- Parceiro: `https://api.acme.co/plug-and-play-webhooks`

### Passos p/ Integração

##### Seleção dos itens
O Terminal irá exibir as opções para o cliente escolher quais os itens que deseja. Nesse passo, não há interferência do PnP.

##### Registro da venda em aberto
Após o término da escolha, o Backoffice fará a primeira chamada para o PnP, registrando que uma venda foi iniciada mas ainda não finalizada. Para isso, enviará a seguinte requisição para a API:

```
POST /v1/companies/7a991ba5-2a00-4346-8124-b5eec764de04/sales.json

{
  "uuid": "a44486a0-2151-48da-b6e8-c4688e4dfed2",
  "status": "open",
  "cart_items": [
    {
      "quantity": 10,
      "discount": 0,
      "sellable": { "uuid": "f573987c-3ea7-4d4f-a3b8-4d4224e4877b" }
    }
  ],
  "customer": {
    "uuid": "8dcd70cb-be2e-4a38-834f-9f1dc9038487",
    "name": "Felipe Cabral",
    "cpf": "67614546628",
    "email": "felipe.cabral@email.com"
  }
}
```

É interessante ressaltar alguns pontos em relação à requisição feita:
- O UUID da venda é gerado pelo Backoffice, no formato UUID v4 segundo a [RFC 4122](https://www.ietf.org/rfc/rfc4122.txt).
- O atributo `status` como `open` indica que a venda não será finalizada no momento da requisição.
- `cart_items` é uma array de itens que serão vendidos, contendo a quantidade, o valor do desconto e o produto que será vendido. É possível enviar, no nó `cart_items[].sellable` apenas o UUID (`cart_items[].sellable.uuid`) ou toda a entidade `Sellable`, que, caso não exista (a checagem é feita pelo UUID), será criada.
- `customer` é o objeto que identifica o cliente daquela venda. Caso já exista o cadastro do cliente, é possível enviar apenas o UUID no nó `customer.uuid`.

Para detalhes acerca do retorna desta requisição, a [Documentação da API](http://docs.plug-and-play.pdvend.com.br/).

##### Finalizando a Venda
Seguindo o fluxo do caso de uso, o cliente se dirigirá ao PDV para finalizar a venda e retirar o produto. Nesse ponto, o aplicativo android do PnP irá realizar a finalização da venda e emissão do documento fiscal.

Quando isto ocorrer, o Backoffice será notificado através da URL cadastrada no atributo `webhooks_url`. O payload será um `WebhookEvent` (Checar a [Documentação da API](http://docs.plug-and-play.pdvend.com.br/)):

```
POST https://api.acme.co/plug-and-play-webhooks/

{
  "uuid": "a44486a0-2151-48da-b6e8-c4688e4dfed2",
  "type": "sale-completed",
  "data": {
    "uuid": "a44486a0-2151-48da-b6e8-c4688e4dfed2",
    "status": "active",
    "created_at": "2010-04-17T21:21:37Z",
    "updated_at": "2017-04-17T21:28:11Z",
    "document": {
      "name": "NFCe",
      "type": "nfce",
      "number": 512
    },
    "cart_items": [
      {
        "quantity": 10,
        "discount": 1000,
        "sellable": {
          "uuid": "f573987c-3ea7-4d4f-a3b8-4d4224e4877b",
          "company_uuid": "7a991ba5-2a00-4346-8124-b5eec764de04",
          "name": "Camiseta Polo",
          "image_url": "http://i.imgur.com/dufVgMI.jpg",
          "sell_value": "512",
          "updated_at": "2017-04-17T21:20:37Z",
          "status": "enable",
          "type": "product",
          "deleted": "false",
          "code": "123456",
          "barcode": [
            "123456789",
            "987654321"
          ],
          "inventory_count": "3",
          "unit_label": "UND",
          "category": {
            "uuid": "string",
            "name": "Camisas",
            "category_uuid": null
          },
          "taxes": {
            "cest": "10",
            "cfop": "5102",
            "csosn": "102",
            "cst": "00",
            "ncm": "000000",
            "tax_sum": "0",
            "tax_id": "00000000DF"
          },
          "variation": [
            {
              "uuid": "99c9594c-3906-440c-8fec-689636adb9d8",
              "selected": "PP"
            }
          ]
        }
      }
    ],
    "payments": [
      {
        "uuid": "0ae07412-d8ed-474d-963c-c15847d54a31",
        "sale_uuid": "a44486a0-2151-48da-b6e8-c4688e4dfed2",
        "company_uuid": "7a991ba5-2a00-4346-8124-b5eec764de04",
        "type": "credit_card",
        "customer_email": "customer@customer.com",
        "status": "done",
        "real_amount": 512,
        "paid_amount": 512,
        "processed_at": "2010-04-17T21:21:37Z",
        "metadata": [
          {
            "key": "brand",
            "value": "VISA"
          },
          {
            "key": "installments",
            "value": "4"
          },
          {
            "key": "authorization_number",
            "value": "0931OJ08213"
          }
        ]
      }
    ],
    "customer": {
      "uuid": "8dcd70cb-be2e-4a38-834f-9f1dc9038487",
      "company_uuid": "7a991ba5-2a00-4346-8124-b5eec764de04",
      "name": "Felipe Cabral",
      "cpf": "67614546628",
      "phone": null,
      "email": "felipe.cabral@email.com",
      "birth_date": null
    },
    "email": "institucional.felipe.cabral@email.com",
    "cpf": "67614546628",
    "company_uuid": "7a991ba5-2a00-4346-8124-b5eec764de04",
    "total_value": "512"
  }
}
```

- Nota-se a existência dos atributos `data.payments[].customer_email`, `data.email` e `data.customer.email`. O primeiro indica para que email determinado comprovante de pagamento foi enviado, o segundo para que email foi enviado o documento fiscal da venda e o último segundo indica qual o email cadastrado para o cliente.