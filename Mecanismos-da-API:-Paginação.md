A paginação serve tanto como proteção para o servidor, evitando que um cliente estresse o servidor com requisições que retornariam muitos dados, quanto como flexibilidade para os clientes da API que precisam que menos dados sejam retornados, seja pela qualidade da conexão com a internet ou mesmo por descartar determinados registros.

Este mecanismo é utilizado através dos parâmetros `page` e `count`. O parâmetro `page` determina qual a página que será retornada dos dados, sendo que a primeira página é acessada através do valor `1` (e não `0`). Já o parâmetro `count` determina quantos registros deverão existir por página, também devendo ser um número inteiro. 

Há, de acordo com cada entidade, um valor máximo para o parâmetro `count`, para evitar que ocorram abusos. 

Quando não informados, considera-se `1` para o parâmetro `page` e o valor definido de acordo com a entidade para o parâmetro `count`.

Na resposta da API, os dados paginados retornam também dois headers HTTP, que são metadados acerca daquele conjunto de entidades. São eles: `Total`, que indica qual o número total de registros (independente de paginação) e `Per-Page`, que indica quantos registros existem por página.

##### Exemplos

Acessando a segunda página da lista de vendas (utilizando o número padrão de registros por página):

`/v1/sales.json?page=2`

Acessa a primeira página da lista de pagamentos, com 3 registros por página:

`/v1/sales.json?count=3`

Acessa a sétima página da lista de produtos, com 10 produtos por página:

`/v1/sellables.json?page=7&count=10`