# O que são webhooks?
O **PDVend Plug and Play** oferece uma funcionalidade chamada Webhooks, que permite que sistemas externos sejam notificados dos eventos que ocorrem no sistema. Para tanto, utiliza-se a interface do sistema para cadastrá-las com as seguintes informações:

- *URL:* Endereço que será chamado quando os eventos ocorrerem
- *Ações:* Para quais eventos do sistema esta URL deve ser chamada

# Cadastrando uma Webhook
Para cadastrar uma Webhook, você deve ter uma empresa previamente cadastrada no sistema. Com o cadastro realizado, acesse a edição da empresa e na aba `Integrações` selecione a opção Webhooks. 

Crie uma nova webhook, preenchendo os dados necessários.

# Escutando as webhooks
Quando um evento ocorrer, o PDVend Plug and Play irá chamar as Webhooks utilizando uma requisição similar à abaixo:

``` 
POST https://api.parceiro.com.br/pnp/webhook
X-Signature: tCrwkFe6weLUFwjkipAuCbX/fxKrQopP6GZTxz3SSPuC+UilSfe3kaW0GRXuTR7Dk1NX5OIxclDQNyr6Lr7rOg==

{
  "action": "action_name",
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
- Gerar o HMAC do corpo da requisição, utilizando o algoritmo de digest SHA512 e a secret da conta como chave;
- Codificar o HMAC em Base64 estrito;
- Comparar a assinatura gerada com a assinatura enviada.

Além do header comentado acima, há também a presença do nome da ação `action` e do payload `data`. O formato do payload poderá variar conforme a ação, por isso não foi especificado no exemplo.

Utilizando esses dados, você poderá processar os eventos que ocorrem no **Plug and Play**.

# Leia mais sobre
- O payload das webhooks será um `WebhookEvent` (Veja a [Documentação da API](http://docs.plug-and-play.pdvend.com.br/))