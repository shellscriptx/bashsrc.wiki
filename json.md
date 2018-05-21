### Biblioteca: [ps.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/json.sh)
***
### Descrição:

Implementa funções para manipulação de estruturas de dados JSON (JavaScript Object Notation)

***

|Dependência|Descrição|
|-|-|
|jq (1.5 ou superior)|Processador JSON de linha de comando|

***
|Tipo|
|-|
|json_t|

***
|Função|Tipo|Implementa 'S' com o método|
|--------|--|--|
|[json.values](https://github.com/shellscriptx/bashsrc/wiki/json#func-jsonvalues)|json_t|S.values|
|[json.keys](https://github.com/shellscriptx/bashsrc/wiki/json#func-jsonkeys)|json_t|S.keys|
|[json.value](https://github.com/shellscriptx/bashsrc/wiki/json#func-jsonvalue)|json_t|S.value|
|[json.filter](https://github.com/shellscriptx/bashsrc/wiki/json#func-jsonfilter)|json_t|S.filter|
|[json.parse](https://github.com/shellscriptx/bashsrc/wiki/json#func-jsonparse)|json_t|S.parse|
|[json.type](https://github.com/shellscriptx/bashsrc/wiki/json#func-jsontype)|json_t|S.type|
***

_Nota: Os exemplos a seguir utilizam o arquivo modelo `arq.json` cujo conteúdo é uma estrutura de dados json válida que será manipulada durante a aplicação das funções._

**arq.json**

```json
{
   "name": "JP",
   "object": {
      "fruit": "Orange",
      "point": [
         10,
         20
      ],
      "number": 17
   },
   "sunday": false
}
```
## func json.values
```
func json.values <[str]json> => [str]
```
Retorna uma lista iterável contendo o valor de todas as chaves contidas em 'json'.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source json.sh

# Obtendo valores
json.values "$(< arq.json)"
```
Ou por implementação
```bash
#!/bin/bash

source builtin.sh
source json.sh

# Implementa o tipo 'json_t'.
var json_file json_t

# Armazena em 'json_file' o conteúdo do arquivo.
json_file=$(< arq.json)

# Obtendo valores
json_file.values
```

**Saída:**
```
JP
Orange
10
20
17
false
```
## func json.keys
```
func json.keys <[str]json> => [str]
```
Retorna uma lista iterável contendo todas as chaves em 'json'.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source json.sh

# Obtendo chaves
json.keys "$(< arq.json)"
```
**Saída:**
```
name
object
object.fruit
object.point
object.point[0]
object.point[1]
object.number
sunday
```
## func json.value
```
func json.value <[str]json> <[str]key> ... => [str]
```
Extrai o valor de 'key'.

Obs: pode ser especificado uma ou mais chaves.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source json.sh

# Imprimindo o valor das chaves 'object.fruit' e 'object.point[0]'.
json.value "$(< arq.json)" object.fruit object.point[0]
```
**Saída:**
```
Orange
10
```
## func json.filter
```
func json.filter <[str]json> <[flag]type> ... => [str]
```
Retorna uma lista iterável com os valores das chaves do(s) tipo(s) especificado(s).

Obs: pode ser especificado um ou mais tipos.

|Type|
|-|
|array|
|object|
|string|
|number|
|boolean|

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source json.sh

# Somente números e booleanos
json.filter "$(< arq.json)" number boolean
```
**Saída:**
```
10
20
17
false
```
## func json.parse
```
func json.parse <[str]json> <[str]commands> => [str]
```
Executa os comandos JavaScript Object Notation no objeto 'json'.

## func json.type
```
func json.type <[str]json> <[str]key> => [str]
```
Retorna o tipo da chave especificada contida em 'json'.