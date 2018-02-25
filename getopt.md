### Biblioteca: [getopt.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/getopt.sh)
***
### Descrição:

Implementa funções para tratamento de argumentos na chamada de funções.
***
### Funções/Tipos:

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[getopt.parse](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.parse)|-|-|
|[getopt.nargs](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.nargs)|-|-|
|[getopt.args](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.args)|-|-|
|[getopt.values](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.values)|-|-|
|[getopt.value](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.value)|-|-|
|[getopt.type](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.type)|-|-|
|[getopt.flag](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.flag)|-|-|
|[getopt.params](https://github.com/shellscriptx/bashsrc/wiki/getopt#getopt.params)|-|-|
***
### <a name="getopt.parse">func getopt.parse</a> ###
```
func getopt.parse <[uint]nargs> <[str]name:type:flag:$N> ... ${@:nargs+1} -> [bool]
```

Trata a lista de parâmetros em 'name:type:flag:$N' verificando as configurações especificadas para cada argumento posicional e se possui 'N'args na chamada da função.

Retorna true se todos os argumentos satisfazem os critérios determinados, caso contrário retorna false e finaliza a função.

|Argumento|Descrição|
|-|-|
|nargs|O total de argumentos requeridos. Utilize -1 para funções variáticas.
|${@:N+1}|Array de argumentos posicionais a partir do índice 'N+1', onde 'N' é o número do último argumento posicional. (É recomendado especificá-lo para verificação da quantidade de argumentos recebidos para detecção de valores excedidos.|
|...|Argumentos variáticos, utilize somente quando 'nargs' for igual à -1.|

A configuração do argumento posicional é uma string contendo 4 parâmetros delimitados por ':' (dois-pontos), que especifica a forma como o argumento é tratado na chamada da função e que deve ser especificado no seguinte padrão: 

```name:type:flag:$N``` 

|Parâmetro|Descrição|
|-|-|
|name|Nomenclatura do argumento. Caracteres suportados. [a-zA-Z0-9_=+-]|
|type|O tipo de dado suportado pelo argumento. Pode ser uma `flag type` ou `objeto` de implementação válido.|
|flag|Atributo de prioridade que especifica se o argumento é obrigatório ou opcional ([-\|+]). Use '-' (hífen) para opcional ou '+' para obrigatório.|
|$N|Argumento posicional ($1, $2, $3 ...) cujo valor será verificado com base no tipo especificado.|

#### Flag type ####

O Flag type é um dado mapeado a partir de um expressão de comprimento variável cujo tipo é determinado pela aplicação de um padrão (regex).

A nomenclatura indica o tipo de dado suportado pelo argumento cujo valor precisa atender aos critérios de validação.

|Flag type|Critérios|
|-|-|
|uint|Inteiro sem sinal.|
|int|Inteiro com sinal.|
|zone|Fuso horário.|
|char|Caractere único.|
|str|Uma cadeia de caracteres.|
|bool|Booleano (true ou false).|
|var|Identificador de uma variável válida.|
|array|Array indexado.|
|map|Array associativo.|
|funcname|Nomenclatura de função válida.|
|func|Identificador de uma função válida.|
|bin|Número binário (base 2).|
|hex|Número hexadecimal (base 16).|
|oct|Número octal (base 8).|
|size|Unidade de armazenamento. (12KB, 1MB, 10G, 2TB ...)|
|12h|Hora no formato 12 horas. (HH:MM -> 1..12)|
|24h|Hora no formato 24 horas. (HH:MM -> 0..23)|
|date|Data no formato. (DD/MM/YYYY)|
|hour|Hora. (0..23)|
|min|Minutos. (0..59)|
|sec|Segundos. (0..59)|
|mday|Dia do mês. (1..31)|
|mon|Dia da semana. (1..12)|
|year|Ano. inteiro positivo com 4 ou mais dígitos.
|yday|Dias do ano. (1..366)|
|wday|Dias da semana. (1..7)|
|url|Endereço web. (http|https|ftp|smtp)://....|
|email|Endereço de email.|
|ipv4|protocolo ipv4 (32 bits)|
|ipv6|protocolo ipv6 (128 bits)|
|mac|Endereço MAC Address (xx:xx:xx:xx:xx:xx)|
|slice|Intervalo numérico. ([-]N:[-]N)|
|uslice|Intervalo numérico positivo (N:N)|
|keyword|Palavra chave que indica que 'type' tem que ser igual a 'name'.|
|dir|Diretório válido.|
|file|Arquivo padrão.|
|path|Caminho válido.|
|flag|Sequência de caracteres [a-zA-Z_].|

**Exemplo 1:**

Criando a função soma que recebe dois inteiros.

```bash
#!/bin/bash

source builtin.sh
source getopt.sh

soma()
{
    getopt.parse 2 "x:int:+:$1" "y:int:+:$2" "${@:3}"

    # Retorno da soma
    echo $(($1+$2))
}

# chama a função
soma 10 20
```
**Saída:**
```
30
```

**Exemplo 2:**

Criando uma função variática 'soma' que irá receber uma quantidade indeterminada de inteiros.

```bash
#!/bin/bash

source builtin.sh
source getopt.sh

soma(){
    getopt.parse -1 "num:int:+:$1" ... "${@:2}"

    for num in $@; do
        total=$((total+$num))
    done

    echo "$total"
}

# Chama a função
soma 10 20 30 40 50 60 70 80
```
**Saída:**
```
360
```
> O atributo do argumento posicional subsequente será igual ao atributo do último argumento especificado: "num:int:+:"

**Exemplo 3:**

Criando uma função que reverte a sequência de caracteres e que recebe como argumento um objeto implementado por 'string_t'.

```bash
#!/bin/bash

source builtin.sh
source getopt.sh
source string.sh

reverter(){
    getopt.parse 1 "meu_objeto:string_t:+:$1" "${@:2}"

    # Chama o método 'reverse' do objeto.
    $1.reverse
}

# Implementa 'texto' com o tipo 'string_t'
var texto string_t

texto='Seja Livre, use Linux !!'

# chama a função passando o objeto implementado.
reverter texto
```
**Saída:**
```
!! xuniL esu ,erviL ajeS
```

Se na chamada da função for especificado um objeto que não é implementado por 'string_t', será retornada uma mensagem de erro:

```
(Pilha de rastreamento)
Script: script.sh

Chamada interna: error.__trace
Função: getopt.parse

Pilha: [0:main] => [19:reverter]
Argumento: <meu_objeto>
Tipo: [string_t]
Valor: 'texto'
Erro: o argumento esperado é do tipo 'string_t'
------------------------

```
### <a name="getopt.nargs">func getopt.nargs</a> ###
```
func getopt.nargs => [uint]
```

Retorna o número de argumentos da função na chamada de 'getopt.parse'.

### <a name="getopt.args">func getopt.args</a> ###
```
func getopt.args => [str]
```
Retorna o nome dos argumentos.

### <a name="getopt.values">func getopt.values</a> ###
```
func getopt.values => [str]
```

Retorna os valores dos argumentos.

### <a name="getopt.value">func getopt.value</a> ###
```
func getopt.value <[str]argname> => [str]
```

Retorna o valor de 'argname'.

### <a name="getopt.type">func getopt.type</a> ###
```
func getopt.type <[str]argname> => [str]
```

Retorna o tipo suportado por 'argname'.

### <a name="getopt.flag">func getopt.flag</a> ###
```
func getopt.flag <[str]argname> => [str]
```

Retorna a flag de 'argname'.

### <a name="getopt.params">func getopt.params</a> ###
```
func getopt.params => [str]
```

Retorna os parâmetros da função em um formato utilizável.
