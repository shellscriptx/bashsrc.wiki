**Source:** [map.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/map.sh)
***
**Descrição:**

Implementa funções para manipulação de elementos em um array associativo.

***
|Tipo|
|-|
|map_t|

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[map.clear](https://github.com/shellscriptx/bashsrc/wiki/map#map.clear)|map_t|S.clear|
|[map.clone](https://github.com/shellscriptx/bashsrc/wiki/map#map.clone)|map_t|S.clone|
|[map.copy](https://github.com/shellscriptx/bashsrc/wiki/map#map.copy)|map_t|S.copy|
|[map.fromkeys](https://github.com/shellscriptx/bashsrc/wiki/map#map.fromkeys)|map_t|S.fromkeys|
|[map.get](https://github.com/shellscriptx/bashsrc/wiki/map#map.get)|map_t|S.get|
|[map.keys](https://github.com/shellscriptx/bashsrc/wiki/map#map.keys)|map_t|S.keys|
|[map.items](https://github.com/shellscriptx/bashsrc/wiki/map#map.items)|map_t|S.items|
|[map.list](https://github.com/shellscriptx/bashsrc/wiki/map#map.list)|map_t|S.list|
|[map.remove](https://github.com/shellscriptx/bashsrc/wiki/map#map.remove)|map_t|S.remove|
|[map.add](https://github.com/shellscriptx/bashsrc/wiki/map#map.add)|map_t|S.add|
|[map.contains](https://github.com/shellscriptx/bashsrc/wiki/map#map.contains)|map_t|S.contains|
|[map.pop](https://github.com/shellscriptx/bashsrc/wiki/map#map.pop)|map_t|S.pop|

### <a name="map.clear">func map.clear</a> ###
```
func map.clear <[map]name>
```

Limpa todos os elementos de 'name'.


### <a name="map.clone">func map.clone</a> ###
```
func map.clone <[map]src> <[map]dest>
```

Clona todos os elementos de 'src' para 'dest', sobrescrevendo todos
os dados em 'dest'.


### <a name="map.copy">func map.copy</a> ###
```
func map.copy <[map]src> <[map]dest>
```

Copia todos os elementos de 'src' para 'dest'. Sobrescreve
somente as chaves duplicadas.


### <a name="map.fromkeys">func map.fromkeys</a> ###
```
func map.fromkeys <[map]name> <[str]key> ...
```

Cria 'N' keys a partir da lista 'key ...'


### <a name="map.get">func map.get</a> ###
```
func map.get <[map]name> <[str]key> => [object]
```

Retorna o objeto armazenado em 'key'.


### <a name="map.keys">func map.keys</a> ###
```
func map.keys <[map]name> => [key]
```

Retorna uma lista iterável contendo as chaves de 'name'.


### <a name="map.items">func map.items</a> ###
```
func map.items <[map]name> => [object]
```

Retorna uma lista iterável contendo os objetos de 'name'.


### <a name="map.list">func map.list</a> ###
```
func map.list <[map]name> => [key|object]
```

Retorna uma lista iterável contendo os objetos em 'name' 
representados por chave e objeto.


### <a name="map.remove">func map.remove</a> ###
```
func map.remove <[map]name> <[str]key>
```

Remove o objeto armazenado em 'key'.


### <a name="map.add">func map.add</a> ###
```
func map.add <[map]name> <[str]key> <[str]object>
```

Adiciona 'object' em 'name' na chave 'key' especificada.
Sobreescreve o item se 'key' já existir.


### <a name="map.contains">func map.contains</a> ###
```
func map.contains <[map]name> <[str]key> => [bool]
```

Retorna 'true' se 'name' contém 'key'. Caso contrário 'false'.


### <a name="map.pop">func map.pop</a> ###
```
func map.pop <[map]name> => [key|object]
```

Retorna e remove o último elemento em 'name'.
O objeto retornado é representado por chave e valor.
