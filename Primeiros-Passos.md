## Primeiros Passos

Para começar a integração com a API da PDVend, listaremos alguns pequenos passos para iniciar uma operação básica de venda via API. Para isso, precisaremos de alguns items:

1. Criar uma conta (nesse passo, também será criado a empresa e um usuário dessa empresa)
2. Gerar um Token para acesso a API
3. Criar uma categoria
4. Criar um Produto
5. Criar um Cliente
6. Fazer uma venda

Para facilitar, todos esses passos estão salvos no postman na seguinte collection: COLLECTIONAQUI.

Nesses exemplos foi utilizado o ambiente de homologação:

- url da API: https://pdvend-pnp-dev.herokuapp.com/v1/login
- url da retaguarda web: http://app.dev.plug-and-play.pdvend.com.br/

### 1. Criar uma conta

Para criar uma conta (Account) deve-se realizar uma requisição POST para o seguinte:

https://pdvend-pnp-dev.herokuapp.com/v1/accounts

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

Com isso, será criada a empresa (Company) e um usuário (User), para testar basta ir na retarguarda e fazer login:

http://app.dev.plug-and-play.pdvend.com.br/


### 2. Gerar um Token para acesso a API

É possível gerar um token para acesso a API através da retaguarda: https://github.com/pdvend/plug-and-play-docs/wiki/Autenticando-requisi%C3%A7%C3%B5es-via-API

Com o token adquirido, agora basta adicionar no header `Authorization: token=seutoken`, nesse caso, seutoken = 2cf123e9116d5325d4ea645b53036fc5

Ficando então `Authorization: token=2cf123e9116d5325d4ea645b53036fc5`

### 3. Criar uma categoria



### 4. Criar um Produto

### 5. Criar um Cliente

### 6. Fazer uma venda
