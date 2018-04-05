Todo o acesso à API do **PDVend Plug and Play** é realizado do ponto de vista de um usuário, sendo assim, as duas formas de autenticação disponíveis hoje fornecerão o mesmo tipo de acesso que teria o usuário teria caso realizasse o login com as credenciais respectivas.

Para o *clients* comuns, que realizam autenticação com usuário e senha, a autenticação é realizada enviando usuário e senha para o endpoint `/v1/login`. Nesse endpoint é retornado, dentre outras informações, um [token JWT](https://tools.ietf.org/html/rfc7519), que autentica as próximas requisições daquele *client* durante 15 minutos, sendo necessário gerar um novo antes de o período encerrar, para que o usuário não precise inserir novamente usuário e senha.

Já para as soluções que realizam integração com a API, elimina-se a necessidade de realizar autenticação antes de chamar os endpoints necessários. Esta é realizada simultaneamente, através do header http `Authorization`.

# Obtendo acesso
Para obter acesso à API, é necessário gerar um token de acesso. Para tanto, acesse o perfil do usuário com o qual o deseja-se realizar as requisições e selecione a opção `Gerar Token de acesso à API`. O token será exibido apenas no momento da criação e posteriormente será possível apenas deletá-lo para revogar o acesso da aplicação.

# Realizando Requisições
Para que uma solução que integre com a API do PDVend Plug and Play realize requisições, deverá incluir em todas as requisições o header http `Authorization`, em um dos formatos especificados abaixo:

*Aplicações internas:*
```
Authorization: Bearer <jwt token>
```

*Aplicações externas:*
``` 
Authorization: Token token=<api secret>
``` 

Substituindo as indicações o token gerado para realizar a autenticação com um usuário específico, seja através do endpoint de login ou da geração de um token para integração.