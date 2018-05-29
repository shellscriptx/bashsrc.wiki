### Biblioteca: [array.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/array.sh)
***
### Descrição:

Implementa funções para manipulação de elementos em um array indexado.

***
|Tipo|
|-|
|array_t|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[array.append](https://github.com/shellscriptx/bashsrc/wiki/array#array.append)|array_t|S.append|
|[array.clear](https://github.com/shellscriptx/bashsrc/wiki/array#array.clear)|array_t|S.clear|
|[array.clone](https://github.com/shellscriptx/bashsrc/wiki/array#array.clone)|array_t|S.clone|
|[array.copy](https://github.com/shellscriptx/bashsrc/wiki/array#array.copy)|array_t|S.copy|
|[array.count](https://github.com/shellscriptx/bashsrc/wiki/array#array.count)|array_t|S.count|
|[array.items](https://github.com/shellscriptx/bashsrc/wiki/array#array.items)|array_t|S.items|
|[array.index](https://github.com/shellscriptx/bashsrc/wiki/array#array.index)|array_t|S.index|
|[array.insert](https://github.com/shellscriptx/bashsrc/wiki/array#array.insert)|array_t|S.insert|
|[array.pop](https://github.com/shellscriptx/bashsrc/wiki/array#array.pop)|array_t|S.pop|
|[array.remove](https://github.com/shellscriptx/bashsrc/wiki/array#array.remove)|array_t|S.remove|
|[array.removeall](https://github.com/shellscriptx/bashsrc/wiki/array#array.removeall)|array_t|S.removeall|
|[array.reverse](https://github.com/shellscriptx/bashsrc/wiki/array#array.reverse)|array_t|S.reverse|
|[array.len](https://github.com/shellscriptx/bashsrc/wiki/array#array.len)|array_t|S.len|
|[array.sort](https://github.com/shellscriptx/bashsrc/wiki/array#array.sort)|array_t|S.sort|
|[array.join](https://github.com/shellscriptx/bashsrc/wiki/array#array.join)|array_t|S.join|
|[array.item](https://github.com/shellscriptx/bashsrc/wiki/array#array.item)|array_t|S.item|
|[array.contains](https://github.com/shellscriptx/bashsrc/wiki/array#array.contains)|array_t|S.contains|
|[array.reindex](https://github.com/shellscriptx/bashsrc/wiki/array#array.reindex)|array_t|S.reindex|
|[array.slice](https://github.com/shellscriptx/bashsrc/wiki/array#array.slice)|array_t|S.slice|
|[array.listindex](https://github.com/shellscriptx/bashsrc/wiki/array#array.listindex)|array_t|S.listindex|
|[array.list](https://github.com/shellscriptx/bashsrc/wiki/array#array.list)|array_t|S.list|
### <a name="array.append">func array.append</a> ###
> 'S' é o identificador da variável.
***
```
func array.append <[array]name> <[str]object>
```

Anexa 'object' no final de 'name'.


### <a name="array.clear">func array.clear</a> ###
```
func array.clear <[array]name>
```

Limpa todos os elementos de 'name'


### <a name="array.clone">func array.clone</a> ###
```
func array.clone <[array]src> <[array]dest>
```

Clona todos os elementos de 'src' para 'dest', sobrescrevendo os elementos
de 'dest' caso já exista.


### <a name="array.copy">func array.copy</a> ###
```
func array.copy <[array]src> <[array]dest>
```

Copia os elementos de 'src' para 'dest' anexando ao final do array. Os elementos
de 'dest' são mantidos.


### <a name="array.count">func array.count</a> ###
```
func array.count <[array]name> <[str]object> => [uint]
```

Retorna 'N' ocorrências de 'object' em 'name'.


### <a name="array.items">func array.items</a> ###
```
func array.items <[array]name> => [str]
```

Retorna uma lista iterável dos elementos de 'name'.


### <a name="array.index">func array.index</a> ###
```
func array.index <[array]name> <[str]object> => [int]
```

Retorna o índice da primeira ocorrência de 'object' em 'name'.
Se 'object' não for encontrado, retorna '-1'.


### <a name="array.insert">func array.insert</a> ###
```
func array.insert <[array]name> <[uint]index> <[str]object>
```

Insere 'object' na posição 'index' de 'name'.
A cada inserção o índice dos elementos é reindexado para uma
ordem sequêncial crescente a partir do 'index' inserido.

### <a name="array.pop">func array.pop</a> ###
```
func array.pop <[array]name> <[int]index> => [object]
```

Remove e retorna o item armazenado em 'index'. Se 'index' for igual a '-1'
será retornado o último elemento.


### <a name="array.remove">func array.remove</a> ###
```
func array.remove <[array]name> <[str]object>
```

Remove a primeira ocorrência de 'object' em 'name'.


### <a name="array.removeall">func array.removeall</a> ###
```
func array.removeall <[array]name> <[str]object>
```

Remove todas as ocorrências de 'object' em 'name'.


### <a name="array.reverse">func array.reverse</a> ###
```
func array.reverse <[array]name>
```

Inverte a ordem dos elementos em 'name'.


### <a name="array.len">func array.len</a> ###
```
func array.len <[array]name> => [uint]
```

Retorna o total de elementos em 'name'.


### <a name="array.sort">func array.sort</a> ###
```
func array.sort <[array]name>
```

Organiza os elementos de 'name' em ordem alfabética.


### <a name="array.join">func array.join</a> ###
```
func array.join <[array]name> <[str]exp> => [str]
```

Retorna uma string contendo uma cópia de 'name' inserindo 'exp'
entre os elementos.


### <a name="array.item">func array.item</a> ###
```
func array.item <[array]name> <[int]index> => [object]
```

Retorna 'object' armazenado em 'index'. Se 'index' for igual a '-1'
será retornado o último objeto.


### <a name="array.contains">func array.contains</a> ###
```
func array.contains <[array]name> <[str]object> => [bool]
```

Retorna 'true' se 'name' contém 'object'. Caso contrário 'false'.


### <a name="array.reindex">func array.reindex</a> ###
```
func array.reindex <[array]name>
```

Realiza a reindexação dos elementos contidos em 'name', iniciando
a partir da posição '0'.

### <a name="array.slice">func array.slice</a> ###
```
func array.slice <[array]name> <[slice]slice> ... => [object]
```

Retorna um subconjunto de objetos em 'name' a partir do slice '[ini:len]'; Onde o primeiro slice refere-se a posição e o total de objetos a serem lidos, enquanto os slices subsequentes indicam o intervalo de caracteres a serem capturados.

Se 'len' for omitido, lê o comprimento total de 'exp'.

Se 'ini' for omitido, lê a partir da posição '0'.

O slice é um argumento variável podendo conter um ou mais intervalos determinando o conjunto de captura do slice que o antecede.

**Exemplo:**
```bash
#!/bin/bash
source array.sh

# Adicionado objetos ao array 'sys'.
array.append sys "Mac"
array.append sys "Linux"
array.append sys "Windows"

# Capturando os dois primeiros caracteres do objeto na posição 1.
array.slice sys 1 :2
```
**Saída:**
```
Li
```
**Por implementação**

#### Exemplo: (array.slice)
```bash
#!/bin/bash

source builtin.sh
source array.sh

# Implementa 'lista'
var lista array_t

# Inicializa o array.
lista=()

# Adicionando.
lista.append 'Debian 9 (stretch)'
lista.append 'Ubuntu 18.04 (Bionic Beaver)'
lista.append 'Fedora 28'
lista.append 'Slackware 14.2'

# Lê o 2º elemento
echo -n 'elemento: '
lista.slice [1]

# Lê o 2º elemento a partir da posição '13'.
echo -n 'substring: '
lista.slice [1][13:]

# Lê o último caractere do 2º elemento.
echo -n 'caractere: '
lista.slice [1][-1]
```
### Saída:
```
elemento: Ubuntu 18.04 (Bionic Beaver)
substring: (Bionic Beaver)
caractere: )
```
### <a name="array.listindex">func array.listindex</a> ###
```
func array.listindex <[array]name> => [uint]
```

Retorna os índices dos objetos em 'name'.


### <a name="array.list">func array.list</a> ###
```
func array.list <[array]name> => [uint|object]
```

Retorna uma lista iterável de todos os objetos de 'name' precedidos por seus respectivos índices.
