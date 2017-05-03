Nossa API tem alguns mecanismos para abrir mais possibilidades para os clientes desenvolverem aplicações fantásticas. A principal motivação do desenvolvimento de tais mecanismos é para evitar a repetição de código e favorecer a padronização. Abaixo serão descritos detalhes técnicos da utilização.

### Ordenação
O mecanismo de ordenação permite que o cliente da API decida em que ordem os dados serão retornados para si. Ele deve ser utilizado através do parâmetro `order`.

O valor do atributo deve ser por que atributos devem ser ordenados os resultados, separados por vírgula, dessa forma: `atributo1,atributo2,atributoN`. 

Por padrão os atributos são ordenados de forma ascendente. Caso seja necessário ordenar de forma descendente, é necessário colocar um menos (`-`) antes do nome do atributo, desta forma: `atributoAscendente,-atributoDescendente`.

##### Exemplos

Ordenando os vendas pelo valor crescente: 

`/v1/sales.json?order=total_value`

Ordenando os produtos pelo nome crescente e pelo valor decrescente:

`/v1/sellables.json?order=name,-sell_value`

### Paginação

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

### Transformação

É possível transformar um conjunto de dados utilizando uma operação. É útil, por exemplo, para calcular o somatório de  um atributo de uma lista de entidades sem que seja necessário transferir de fato toda a lista. 

A transformação dos dados é feita utilizando o parâmetro `transform`. Quando especificado, os parâmetros `page`, `count` e `order` serão ignorados. No entanto, o parâmetro `filter` continuará sendo considerado.

Para uma transformação, considera-se uma operação e um atributo da lista de entidades. Que devem estar no seguinte padrão: `operação:atributo`.

Abaixo a lista de operações válidas e seus resultados:

- `sum`: Soma os valores do atributo especificado
- `max`: Retorna o valor máximo do atributo na lista de resultados
- `min`: Retorna o valor mínimo do atributo na lista de resultados
- `avg`: Calcula o valor médio do atributo na lista de resultados

Os atributos possíveis variam de acordo com cada entidade. 

O retorno também varia quando o cliente da API requer uma transformação de dados. Passa a ser um `TransformResult`, que possui os seguintes atributos:

- `operation`: Indica qual a operação que foi realizada
- `field`: Indica qual o campo que passou pela operação
- `result`: Resultado da aplicação da operação

##### Exemplos

Acessando o valor máximo das vendas:

`/v1/sales.json?transform=max:total_value`

Acessando o valor mínimo de venda de um produto:

`/v1/sellables.json?transform=min:sell_value`

Acessando o valor médio dos produtos:

`/v1/sellables.json?transform=avg:sell_value`

Acessando o somatório do valor das vendas (faturamento):

`/v1/sales.json?transform=sum:total_value`

### Filtragem

O mecanismo de filtragem permite fazer um recorte dos dados para que só determinado conjunto seja retornado. 

Para utilizá-lo, é necessário informar o parâmetro `filter`. O valor desse parâmetro é composto por um ou mais *statements*, ou seja, expressões lógicas para filtrar a consulta. Cada *statement* é separado por vírgula, desta forma: `filter=statement1,statement2,statementN`.

Cada *statement* é composto por três ou quatro partes, separadas por dois pontos (`:`): 

- **Operador de conjunção (Opcional):** Indica com o statement se relaciona com o anterior, se deve ser conjuntivo ou disjuntivo. Os valores possíveis são `AND` e `OR`. Caso não informado, infere-se o operador `AND`.

- **Atributo (Obrigatório):** Indica qual o atributo que será utilizado no *statement*. Os valores possíveis são os atributos da entidade que está sendo consultada.

- **Operador lógico (Obrigatório):** Indica de que forma o atributo será comparado com o valor de comparação. Os operadores lógicos possíveis serão descritos na próxima seção.

- **Valor de comparação (Obrigatório):** É um valor determinado pelo cliente da API para comparação. Caso seja um valor que represente data/hora, este deve estar formatado no padrão ISO8601, utilizando timezone UTC, com 3 casas de precisão após os segundos.

##### Operadores lógicos

Os operadores lógicos possíveis e seus significados estão descritos abaixo:

- `eq`: Verifica se o atributo é exatamente igual ao valor de comparação.
- `lt`: Verifica se o atributo é menor que o valor de comparação.
- `gt`: Verifica se o atributo é maior que o valor de comparação.
- `lte`: Verifica se o atributo é menor ou igual ao valor de comparação.
- `gte`: Verifica se o atributo é maior ou igual ao valor de comparação.
- `not`: Verifica se o atributo é diferente do valor de comparação.
- `like`: Verifica se o atributo está no formato do valor de comparação. O caractere `%` funciona como wildcard, no entanto, deve ser escapado segundo [percent encoding](https://en.wikipedia.org/wiki/Percent-encoding).

##### Exemplos

Novas vendas desde 12:49:23 (GMT-3) do dia 17/01/2017:

`/v1/sales.json?filter=created_at:gte:2017-01-17T15:49:23.000Z`

Produtos modificados antes de 00:00:00 (GMT-3) do dia 18/01/2017 e com preço acima de 100 reais:

`/v1/sellables.json?filter=updated_at:lt:2017-01-18T00:00:00.000Z,sell_value:gt:100`

Clientes com CPF 000.000.000-00 ou nome terminando com `Silva`:

`/v1/customer.json?filter=cpf:eq:00000000000,or:name:like:%Silva`

Produtos que contenham `est` no início da descrição:

`/v1/sellables.json?filter=description:like:est%25`

Empresas com a inscrição estadual diferente de 903587989922:

`/v1/companies.json?filter=state_registration:not:903587989922`