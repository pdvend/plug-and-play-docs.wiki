## Primeiros Passos

Para começar a integração com a API da PDVend, listaremos alguns pequenos passos para iniciar uma operação básica de venda via API. Para isso, precisaremos de alguns items:

1. Criar uma conta (nesse passo, também será criado a empresa e um usuário dessa empresa)
2. Gerar um Token para acesso a API
3. Criar uma categoria
4. Criar um Produto
5. Criar um Cliente
6. Fazer uma venda

Para facilitar, todos esses passos estão salvos no postman na seguinte collection: https://www.getpostman.com/collections/90167a05ab8b926ec557

Nesses exemplos foi utilizado o ambiente de homologação:

- url da API: [https://api.plug-and-play.pdvend.com.br](https://api.plug-and-play.pdvend.com.br)
- url da retaguarda web: [http://app.plug-and-play.pdvend.com.br/](http://app.plug-and-play.pdvend.com.br/)

### 1. Criar uma conta

Para criar uma conta (Account) deve-se realizar uma requisição POST para o seguinte:

https://api.plug-and-play.pdvend.com.br/v1/accounts

Com o seguinte body de exemplo:

```
{
  "user": {
    "name": "Nome",
    "username": "paso1teste@example.com",
    "password": "12345678",
    "locale": "pt_BR"
  },
  "company": {
    "name": "Empresa Teste",
    "slug": "Empresa Teste",
    "phone": "11111111111",
    "email": "teste@example.com",
    "segment": "",
    "fiscal_informations": {},
    "default_tip": {
      "code": "GORJ",
      "name": "Gorjeta",
      "amount": 0
    }
  },
  "locale": "pt_BR",
  "origin": "pdvend"
}
```
Na resposta, guarde o company_uuid, ele é o identificador da sua empresa e será importante para as requests na API.

Neste caso o company_uuid é a0c42107-350b-4e85-949f-dcfe490bab7a

Com isso, será criada a empresa (Company) e um usuário (User), para testar basta ir na retarguarda e fazer login:

http://app.dev.plug-and-play.pdvend.com.br/


### 2. Gerar um Token para acesso a API

É possível gerar um token para acesso a API através da retaguarda: https://github.com/pdvend/plug-and-play-docs/wiki/Autenticando-requisi%C3%A7%C3%B5es-via-API

Com o token adquirido, agora basta adicionar no header `Authorization: Token token=seutoken`, neste exemplo:

`Authorization: token=2cf123e9116d5325d4ea645b53036fc5`

### 3. Criar uma categoria

Para categorias (Category) basta enviar o nome da categoria caso queira adicionar uma categoria pai a categoria criada basta adicionar o category_uuid,

POST para https://api.plug-and-play.pdvend.com.br/v1/companies/a0c42107-350b-4e85-949f-dcfe490bab7a/categories, com body:

```
{"name":"doces"}
```

Resposta:

```
{
    "uuid": "ab1e2b03-c99a-4928-800c-c67ea59b7d94",
    "category_uuid": null,
    "name": "doces",
    "updated_at": "2018-10-16T17:05:42.790Z",
    "company_uuid": "a0c42107-350b-4e85-949f-dcfe490bab7a",
    "deleted": false
}
```

Caso queira criar uma categoria filha de doces basta pegar o category_uuid dela, por exemplo: quero criar uma categoria filha de doces chamada balas, o body fica:

```
{"name":"doces", category_uuid: 'ab1e2b03-c99a-4928-800c-c67ea59b7d94'}
```

### 4. Criar um Produto

Para criar um produto é um POST para https://api.plug-and-play.pdvend.com.br/v1/companies/a0c42107-350b-4e85-949f-dcfe490bab7a/sellables com o seguinte body:

```
{
  "category_uuid": null,
  "code": "BRIG2691",
  "cost_value": 1000,
  "taxes": {
    "use_default_configuration": true
  },
  "is_snapshot": false,
  "name": "brigadeiro",
  "optional_groups_uuids": [],
  "products_uuids": {},
  "stock_count": "20",
  "restock_count": 0,
  "sell_value": 2000,
  "type": "product",
  "unit_label": "UNID",
  "uuid": "c7f9d634-0fdf-4087-a58a-d3d5a083fc48"
}
```

Caso quisesse criar esse produto já com a categoria, bastaria adicionar o parâmetro category_uuid por exemplo.

### 5. Criar um Cliente

Basta um POST para https://api.plug-and-play.pdvend.com.br/v1/companies/a0c42107-350b-4e85-949f-dcfe490bab7a/customers

```
{
  "name": "thiago",
  "identification": "94862731031",
  "notes": "",
  "address": {
    "state": "",
    "zipcode": "",
    "city": "",
    "neighborhood": "",
    "street": "",
    "number": "",
    "complement": ""
  },
  "custom_fields": {},
  "phone": null,
  "email": "thiago@pdvend.com.br",
  "birth_date": null,
  "deleted": false,
  "errors": []
}
```

### 6. Fazer uma venda

Existem 4 status de uma venda `[error, cancelled, active, open]`, além de 4 tipos de documento em uma venda `[cfe, nfce, order, receipt]`. Esses status e tipos de documento devem estar combinados para que seja possível realizar vendas em aberto, vendas normais e com emissão fiscal.

Estas combinações são descritas da seguinte forma:

| Tipo de venda | Campo Type no Objeto Document  | Status da Sale | Descrição 
| ------------- | ------------- |------------- | ------------- |
| Venda com recibo  | `{ "document": { "type": "receipt"}`  | `{ "status":  "active"}` | Venda sem emissão fiscal
| Venda com emissão fiscal  | `{ "document": { "type": "nfce"}`  | `{ "status":  "active"}` | Venda com emissão fiscal (via aplicativo PDVend)
| Venda com SAT  | `{ "document": { "type": "cfe"}`  | `{ "status":  "active"}` | Venda com emissão via SAT (via Aplicativo da PDVend)
| Venda em aberto   | `{ "document": { "type": "order"}`  | `{ "status": "open"}` | Venda em aberto / orçamentos para clientes.

As vendas em aberto devem ser finalizadas posteriormente, ou seja, alterada para algum outro tipo dos três anteriores e seu status alterados para `active`, para contar nos cálculos dos relatórios.

Com isso, agora vamos fazer uma venda com recibo, com um produto, para um cliente e escolhendo a forma de pagamento em dinheiro:

Para fazer uma venda basta POST https://api.plug-and-play.pdvend.com.br/v1/companies/a0c42107-350b-4e85-949f-dcfe490bab7a/sales

body:

```
{
  "activated_at": "2018-10-16T20:54:15.358Z",
  "cart_items": [
    {
      "quantity": "1",
      "sellable": {
        "category_uuid": "",
        "code": "BRIG262",
        "company_uuid": "a0c42107-350b-4e85-949f-dcfe490bab7a",
        "cost_value": 1000,
        "featured_images": [],
        "stock_count": "20",
        "metadata": {},
        "name": "brigadeiro2",
        "optional_groups_uuids": [],
        "optional_groups": [],
        "products_uuids": {},
        "sell_value": 2000,
        "is_snapshot": true,
        "taxes": {},
        "type": "product",
        "unit_label": "UNID",
        "updated_at": "2018-10-16T20:08:11.076Z",
        "uuid": "f96b6305-2307-465d-a262-0d8f792aa3b1:c7f9d634-0fdf-4087-a58a-d3d5a083fc49",
        "variations": []
      }
    }
  ],
  "company_uuid": "a0c42107-350b-4e85-949f-dcfe490bab7a",
  "created_at": "2018-10-16T20:54:03.104Z",
  "device_uuid": "a46d40378ef6f2e0",
  "document": {
    "satXML": null,
    "access_key": null,
    "account_uuid": null,
    "cfe_number": null,
    "company_uuid": null,
    "is_contingency": false,
    "receival_timestamp": null,
    "digest_value": null,
    "legal_observations": null,
    "number": 1,
    "authorization_protocol": null,
    "qrcode_url": null,
    "qr_code_signature": null,
    "sat_number": 0,
    "sefaz_url": null,
    "serie": 1,
    "status": "issued",
    "environment_type": null,
    "type": "receipt",
    "uuid": "de35f48e-bff8-4ba9-af4a-40cc2b95cf38",
    "xml": null
  },
  "payments": [
    {
      "amount": 2000,
      "company_uuid": "a0c42107-350b-4e85-949f-dcfe490bab7a",
      "metadata": {
        "installments": "1"
      },
      "type": "money",
      "processed_at": "2018-10-16T20:54:15.282Z",
      "status": "done",
      "uuid": "38083400-4a97-457f-921c-0c40438ec059"
    }
  ],
  "pos_operator_uuid": "f16f1e96-732e-488c-86ef-d51f2cc17bb9",
  "salesman_uuid": "f16f1e96-732e-488c-86ef-d51f2cc17bb9",
  "status": "active",
  "updated_at": "2018-10-16T20:54:15.356Z",
  "uuid": "f96b6305-2307-465d-a262-0d8f792aa3b1"
}
```
