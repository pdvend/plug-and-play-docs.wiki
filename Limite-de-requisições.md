# Limite de requisições

O Plug And Play possui um mecanismo de proteção para bloquear solicitações abusivas, como mecanismo de segurança para evitar possíveis ataques ou uso abusivo dos nossos recursos de API.

## Rate Limit Exceeded (Too Many Requests)

Quando a API retorna o erro com o código `2001` e status http `429`, indica uso abusivo da API. Com isso, é necessário aguardar o tempo necessário para poder voltar a utilizar os recursos da API. Ao receber esse erro, é importante verificar os headers da resposta, são eles:

```
X-RateLimit-Limit: Indica o limite de requisições do recurso que foi bloqueado.
X-RateLimit-Remaining: Indica a quantidade restante de requisições para o recurso desejado.
X-RateLimit-Reset: O horário em que o limite será restabelecido.
```

Como por exemplo:

```
X-RateLimit-Limit: 2600000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 2017-06-02 12:53:20 UTC
```

Essas informações são importantes para o bom comportamento dos clientes que consomem a API, adequando-se assim, aos padrões de consumo de API definidos pelo Plug And Play.

## Limites atuais
Atualmente, os limites de requisições impostos são os explicitados abaixo. É importante notar que esses valores estão sujeitos a modificação a qualquer momento e sem aviso prévio:

- 60 Requisições por IP por segundo
- 1 requisição de login por IP por 3 segundos
- 2.6 milhões de requisições por application secret por dia