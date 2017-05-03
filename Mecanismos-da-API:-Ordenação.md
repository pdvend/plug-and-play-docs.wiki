O mecanismo de ordenação permite que o cliente da API decida em que ordem os dados serão retornados para si. Ele deve ser utilizado através do parâmetro `order`.

O valor do atributo deve ser por que atributos devem ser ordenados os resultados, separados por vírgula, dessa forma: `atributo1,atributo2,atributoN`. 

Por padrão os atributos são ordenados de forma ascendente. Caso seja necessário ordenar de forma descendente, é necessário colocar um menos (`-`) antes do nome do atributo, desta forma: `atributoAscendente,-atributoDescendente`.

##### Exemplos

Ordenando os vendas pelo valor crescente: 

`/v1/sales.json?order=total_value`

Ordenando os produtos pelo nome crescente e pelo valor decrescente:

`/v1/sellables.json?order=name,-sell_value`