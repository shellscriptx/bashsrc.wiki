### Biblioteca: [sort.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/sort.sh)
***
### Descrição:

Implementa funções para ordenação numérica e lexical. 

***
### Funções/Tipos:

|tipo|
|-|
|sort_t|
|szsort_t|
|asort_t|

|Função|Tipo|Implementa 'S' com os métodos|
|-|-|-|
|[sort.array.int](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.array.int)|asort_t|S.int|
|[sort.array.str](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.array.str)|asort_t|S.str|
|[sort.array.intsorted](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.array.intsorted)|asort_t|S.intsorted|
|[sort.array.strsorted](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.array.strsorted)|asort_t|S.strsorted|
|[sort.array.intrev](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.array.intrev)|asort_t|S.intrev|
|[sort.array.strrev](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.array.strrev)|asort_t|S.strrev|
|[sort.size](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.size)|szsort_t|S.size|
|[sort.size.rev](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.size.rev)|szsort_t|S.rev|
|[sort.size.sorted](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.size.sorted)|szsort_t|S.sorted|
|[sort.str](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.str)|sort_t|S.str|
|[sort.strrev](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.strrev)|sort_t|S.strrev|
|[sort.int](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.int)|sort_t|S.int|
|[sort.intrev](https://github.com/shellscriptx/bashsrc/wiki/sort#sort.intrev)|sort_t|S.intrev|

### <a name="sort.array.int">func sort.array.int</a> ###
```
func sort.array.int <[array]name> => [int]
```

Retorna uma cópia dos elementos de 'name' em uma
lista iterável em ordem crescente.


### <a name="sort.array.str">func sort.array.str</a> ###
```
func sort.array.str <[array]name> => [str]
```

Retorna uma cópia dos elementos de 'name' em uma
lista iterável em ordem alfabética.


### <a name="sort.array.intsorted">func sort.array.intsorted</a> ###
```
func sort.array.intsorted <[array]name> => [bool]
```

Retorna 'true' se os elementos em 'name' estão em ordem crescente.
Caso contrário 'false'.


### <a name="sort.array.strsorted">func sort.array.strsorted</a> ###
```
func sort.array.strsorted <[array]name> => [bool]
```

Retorna 'true' se os elementos em 'name' estão em ordem alfabética.
Caso contrário 'false'.


### <a name="sort.array.intrev">func sort.array.intrev</a> ###
```
func sort.array.intrev <[array]name> => [int]
```

Retorna uma cópia dos elementos de 'name' em uma lista iterável em
ordem decrescente.


### <a name="sort.array.strrev">func sort.array.strrev</a> ###
```
func sort.array.strrev <[array]name> => [str]
```

Retorna uma cópia dos elementos de 'name' em uma lista iterável em
ordem alfabética inversa.


### <a name="sort.size">func sort.size</a> ###
```
func sort.size <[array]name> => [size]
```

Retorna uma cópia dos elementos de 'name' em uma lista iterável em
ordem computacional crescrente.

Exemplo: 10K, 1M, 5G, 2T ...


### <a name="sort.size.rev">func sort.size.rev</a> ###
```
func sort.size.rev <[array]name> => [size]
```

Retorna uma cópia dos elementos de 'name' em uma lista iterável em
ordem computacional decrescente.


### <a name="sort.size.sorted">func sort.size.sorted</a> ###
```
func sort.size.sorted <[array]name> => [bool]
```

Retorna 'true' se os elementos de 'name' estão em ordem
computacional crescente. Caso contrário 'false'.

Exemplo: 10K, 1M, 5G, 2T ...


### <a name="sort.str">func sort.str</a> ###
```
func sort.str <[str]exp> => [str]
```

Retorna uma cópia de 'exp' com a sequência em ordem alfabética.


### <a name="sort.strrev">func sort.strrev</a> ###
```
func sort.strrev <[str]exp> => [str]
```

Retorna uma cópia de 'exp' com a sequência em ordem alfabética inversa.


### <a name="sort.int">func sort.int</a> ###
```
func sort.int <[str]exp> => [str]
```

Retorna uma cópia de 'exp' com a sequência de números em ordem crescente.


### <a name="sort.intrev">func sort.intrev</a> ###
```
func sort.intrev <[str]exp> => [str]
```

Retorna uma cópia de 'exp' com a sequência de números em ordem decrescente.
