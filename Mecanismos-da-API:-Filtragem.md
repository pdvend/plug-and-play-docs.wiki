O mecanismo de filtragem permite fazer um recorte dos dados para que só determinado conjunto seja retornado. 

Para utilizá-lo, é necessário informar o parâmetro `filter`. O valor desse parâmetro é composto por um ou mais *statements*, ou seja, expressões lógicas para filtrar a consulta. Cada *statement* é separado por vírgula, desta forma: `filter=statement1,statement2,statementN`.

Cada *statement* é composto por três ou quatro partes, separadas por dois pontos (`:`): 

- **Operador de conjunção (Opcional):** Indica como o statement se relaciona com o anterior, se deve ser conjuntivo ou disjuntivo. Os valores possíveis são `AND` e `OR`. Caso não informado, infere-se o operador `AND`.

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
- `in`: Busca os itens que contém o atributo a partir de uma lista passada por parâmetro 
- `nin`: Busca os itens que não contém o atributo a partir de uma lista passada por parâmetro
- `arr_eq`: Faz a mesma coisa que o `eq`, só que nesse caso, é possível passar um array.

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

Produtos que tenham o nome maça e laranja utilizando operador in, a lista deve ser passada na seguinte forma: `in:campo1|campo2|campo3|...|campoN`:

`/v1/sellables.json?filter=name:in:leite|manteiga|pao`

O operador nin funcionda da mesma forma, exemplo de todos os produtos menos o que tem nome pao:

`/v1/sellables.json?filter=name:in:pao`