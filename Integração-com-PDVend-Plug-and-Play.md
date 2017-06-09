O processo de integração com o **PDVend Plug and Play** consiste em 4 etapas, que serão descritas abaixo e apresentação referências no restante da documentação.

A figura abaixo exemplifica o fluxo de integração mostrando como o Ponto de Venda fará a interação com o parceiro e suas etapas. Assume-se que você já possui seu **Application Key** e **Application Secret**; caso não possua, entre em contato através [deste email](mailto:dev@pdvend.com.br).

![Integração](http://i.imgur.com/CwoLDnH.png)

# 1) Sincronizar Informações
O primeiro passo para realizar a integração é fazer as sincronização das informações que já se encontram na sua base de dados. Para isso, utilize os endpoints de criação de:
- Empresas
- Produtos
- Clientes
- Categorias
- Usuários (opcional)
[Veja a documentação](http://docs.plug-and-play.pdvend.com.br/)

# 2) Implemente um endpoint de login
O segundo passo para realizar a integração é a implementação de um endpoint de autenticação dos usuários. Para isso, você precisará que o seu endpoint (para fins de exemplo consideraremos `https://api.parceiro.com.br/pnp/login`) receba o seguinte payload:

```
POST https://api.parceiro.com.br/pnp/login
{ "username": "johndoe", "password": "foobar" }
```

Feito isso, o endpoint deverá retornar algo similar ao seguinte payload no caso de o usuário autenticar com sucesso:

```
{
  "uuid": "b901cacc-640e-4956-ab62-ab7de799f3ff",
  "company_uuid": "4581bdaa-4255-4a36-b90d-0ba8b8e0dd10",
  "name": "John Doe",
  "username": "johndoe",
  "permissions": [
    "manage_sellable",
    "manage_customer",
    "view_open_sales",
    "view_closed_sales",
    "manage_sales",
    "cancel_sales",
    "offline_login",
    "add_discount"
  ],
  "locale": "en"
}
```

Vale lembrar que, apesar de os UUIDs expostos nessa documentação seguirem o padrão UUID v4, eles devem ser únicos entre os identificadores no seu banco de dados, dessa forma, você pode utilizar o identificador que quiser.

Em caso de erro, o endpoint deverá retornar o seguinte:
```
{ "error": "Mensagem arbitrária que indica o motivo da falha de autenticação. Esta mensagem será exibida para o usuário" }
``` 

Ao final da implementação deste endpoint, entre em contato conosco para que possamos atualizar o seu cadastro com o endereço do endpoint.

# 3) Implemente a sincronização de mudanças
Para as entidades abaixo, é necessário que você notifique a API do **Plug and Play** que ocorreram mudanças:

- Empresas
- Produtos
- Clientes
- Categorias
- Usuários (O **Plug and Play** fará a atualização automática do usuário sempre que ocorrer um login com sucesso)
[Veja a documentação](http://docs.plug-and-play.pdvend.com.br/)

# 4) Escute as webhooks
Para finalizar a integração, você deve implementar um (ou mais) endpoint(s) para escutar as mudanças que ocorrem do lado do **Plug and Play**. Nele, você receberá um payload no seguinte formato:

``` 
POST `https://api.parceiro.com.br/pnp/webhook`
X-Signature: tCrwkFe6weLUFwjkipAuCbX/fxKrQopP6GZTxz3SSPuC+UilSfe3kaW0GRXuTR7Dk1NX5OIxclDQNyr6Lr7rOg==

{
  "action": "action-name",
  "data": {
    ...
  }
}
```

Note a presença do *Header HTTP* `X-Signature`; é através desse valor que você poderá verificar a autenticidade da mensagem. Ele é gerado utilizando o seguinte algoritmo:

``` 
DIGEST = HMAC_SHA512(HTTP_BODY, APPLICATION_SECRET)
SIGNATURE = STRICT_BASE64_ENCODE(DIGEST)
```

Dessa forma, para verificar se a mensagem é de fato válida, você precisa: 
- Gerar o HMAC do corpo da requisição, utilizando o algoritmo de digest SHA512 e a application secret como chave;
- Codificar o HMAC em Base64 estrito;
- Comparar a assinatura gerada com a assinatura enviada.

Além do header comentado acima, há também a presença do nome da ação `action` e do payload `data`. O formato do payload poderá variar conforme a ação, por isso não foi especificado no exemplo.

Utilizando esses dados, você poderá processar os eventos que ocorrerem no **Plug and Play**.

Para registrar webhooks, [veja a documentação correspondente](http://docs.plug-and-play.pdvend.com.br/).