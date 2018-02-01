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

### <a name="getopt.parse">func getopt.parse</a> ###
```
func getopt.parse <[uint]nargs> <[str]name:type:flag:value> ... ${@:nargs+1} -> [bool]
```

Trata a lista de parâmetros em 'name:type:flag:value' verificando as configurações
especificadas para cada argumento posicional e se possui 'N'args na chamada da função.
Retorna true se todos os argumentos satisfazem os critérios determinados, caso contrário
retorna false e finaliza a função.

nargs - número máximo de argumentos. (Utilize '-1' para definir uma função variádica).

name - nomenclatura do parâmetro. Caracteres suportados. [a-zA-Z0-9_=-]

type - tipo de dado aceito pelo parâmetro.

flag - atributo que determina o comportamento do parâmetro. Utilize o 
caractere '-' (hifen) para especificar que o argumento é opcional
ou '+' para obrigatório.

value - valor a ser verificado pela função com base no tipo definido.

${@:total_args+1} - array de argumentos posicionais a partir do índice 'total_args + 1'.

types:

uint		- inteiro sem sinal.
int		- inteiro com sinal.
zone		- fuso horário.
char		- caractere único.
str		- uma cadeia de caracteres.
bool		- booleano (true ou false).
var		- identificador de uma variável válida.
array		- array indexado.
map		- array associativo.
### <a name="-">func -</a> ###
```
func - identificador de uma função válida.
```
funcname	- identificador válido suportado para referênciar uma função.
bin		- número binário (base 2).
hex		- número hexadecimal (base 16).
oct		- número octal (base 8).
size		- unidade de armazenamento. (12KB, 1MB, 10G, 2TB ...)
12h		- hora no formato 12 horas. (HH:MM -> 1..12)
24h		- hora no formato 24 horas. (HH:MM -> 0..23)
date		- data. (DD/MM/YYYY) 
hour		- hora. (0..23)
min		- minutos. (0..59)
sec		- segundos. (0..59)
mday		- dia do mês. (1..31)
mon		- dia da semana. (1..12)
year		- ano. inteiro positivo com 4 ou mais digitos.
yday		- dias do ano. (1..366)
wday		- dias da semana. (1..7)
url		- endereço web. (http|https|ftp|smtp)://....
email		- endereço de email.
ipv4		- protocolo ipv4 (32 bits)
ipv6		- protocolo ipv6 (128 bits)
mac		- endereço MAC Address (xx:xx:xx:xx:xx:xx)
slice		- intervalo númerico positivo. (x:x)
uslice    - intervalo número. (x:x)
keyword	- palavra chave.
dir		- diretório válido.
file		- arquivo padrão.
path		- caminho válido.
fd		- inteiro positivo que representa um descritor de arquivo.
type		- objeto de implementação válido.

Exemplo 1:

#!/bin/bash
# script: soma.sh

source getopt.sh

soma()
{
# verifica os valores passados na função
getopt.parse 2 "x:int:+:$1" "y:int:+:$2" ${@:3}

echo $(($1+$2))
}

soma 10 20
soma 10 af
# FIM

$ ./soma.sh
30
./teste.sh: erro: linha 14: soma: y: 'af' o argumento esperado é do tipo int


Exemplo 2:

# Protótipo da função variádica 'sum' que realiza a soma de todos os elementos e
# que recebe uma quantidade indeterminada de argumentos inteiros.

$ getopt.parse -1 "num:int:+:$1" ... "${@:2}"

# O nome, flag e tipo dos argumentos variádicos subsequentes serão iguais ao 
# argumento que precede as reticências '...'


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
