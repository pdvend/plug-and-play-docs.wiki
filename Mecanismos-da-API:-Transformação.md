É possível transformar um conjunto de dados utilizando uma operação. É útil, por exemplo, para calcular o somatório de  um atributo de uma lista de entidades sem que seja necessário transferir de fato toda a lista. 

A transformação dos dados é feita utilizando o parâmetro `transform`. Quando especificado, os parâmetros `page`, `count` e `order` serão ignorados. No entanto, o parâmetro `filter` continuará sendo considerado.

Para uma transformação, considera-se uma operação e um atributo da lista de entidades, que devem estar no seguinte padrão: `operação:atributo` para as operações que necessitam de um atributo, como `sum` ou `operação` para operações que não precisam de um atributo específico, como a `count` que irá retornar a contagem dos registros.

Abaixo a lista de operações válidas e seus resultados:

- `sum`: Soma os valores do atributo especificado
- `max`: Retorna o valor máximo do atributo na lista de resultados
- `min`: Retorna o valor mínimo do atributo na lista de resultados
- `avg`: Calcula o valor médio do atributo na lista de resultados
- `count`: Retorna a contagem dos registros encontrados na lista de resultados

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

Acessando a contagem das vendas:

`/v1/sales.json?transform=count`