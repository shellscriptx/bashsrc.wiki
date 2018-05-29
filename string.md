### Bibilioteca: [string.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/string.sh)

***
### Descrição:

Implementa funções para manipulação de cadeia de caracteres.
***
|Tipo|
|----|
|string_t|
***
|Variável|Valor|
|-|-|
|STR_LOWERCASE|abcdefghijklmnopqrstuvwxyz|
|STR_UPPERCASE|ABCDEFGHIJKLMNOPQRSTUVWXYZ|
|STR_LETTERS|${STR_LOWERCASE}${STR_UPPERCASE|
|STR_DIGITS|0123456789|
|STR_HEX_DIGITS|0123456789abcdefABCDEF|
|STR_OCT_DIGITS|01234567|
|STR_PUNCTUATION|!"#$%&()*+,-./:;<=>?@[\]^_`{\|}~'
|STR_WHITESPACE| \t\n\r\x0b\x0c|
|STR_PRINTABLE|${STR_DIGITS}${STR_LETTERS}${STR_PUNCTUATION}${STR_WHITESPACE}|
***
|Função|Tipo|Implementa 'S' com o método|
|--------|--|--|
|[string.len](https://github.com/shellscriptx/bashsrc/wiki/string#string.len)|string_t|S.len|
|[string.capitalize](https://github.com/shellscriptx/bashsrc/wiki/string#string.capitalize)|string_t|S.capitalize|
|[string.center](https://github.com/shellscriptx/bashsrc/wiki/string#string.center)|string_t|S.center|
|[string.count](https://github.com/shellscriptx/bashsrc/wiki/string#string.count)|string_t|S.count|
|[string.hassuffix](https://github.com/shellscriptx/bashsrc/wiki/string#string.hassuffix)|string_t|S.hassuffix|
|[string.hasprefix](https://github.com/shellscriptx/bashsrc/wiki/string#string.hasprefix)|string_t|S.hasprefix|
|[string.expandspace](https://github.com/shellscriptx/bashsrc/wiki/string#string.expandspace)|string_t|S.expandspace|
|[string.find](https://github.com/shellscriptx/bashsrc/wiki/string#string.find)|string_t|S.find|
|[string.rfind](https://github.com/shellscriptx/bashsrc/wiki/string#string.rfind)|string_t|S.rfind|
|[string.isalnum](https://github.com/shellscriptx/bashsrc/wiki/string#string.isalnum)|string_t|S.isalnum|
|[string.isalpha](https://github.com/shellscriptx/bashsrc/wiki/string#string.isalpha)|string_t|S.isalpha|
|[string.isdecimal](https://github.com/shellscriptx/bashsrc/wiki/string#string.isdecimal)|string_t|S.isdecimal|
|[string.isdigit](https://github.com/shellscriptx/bashsrc/wiki/string#string.isdigit)|string_t|S.isdigit|
|[string.isspace](https://github.com/shellscriptx/bashsrc/wiki/string#string.isspace)|string_t|S.isspace|
|[string.isprintable](https://github.com/shellscriptx/bashsrc/wiki/string#string.isprintable)|string_t|S.isprintable|
|[string.islower](https://github.com/shellscriptx/bashsrc/wiki/string#string.islower)|string_t|S.islower|
|[string.isupper](https://github.com/shellscriptx/bashsrc/wiki/string#string.isupper)|string_t|S.isupper|
|[string.istitle](https://github.com/shellscriptx/bashsrc/wiki/string#string.istitle)|string_t|S.istitle|
|[string.join](https://github.com/shellscriptx/bashsrc/wiki/string#string.join)|string_t|S.join|
|[string.ljust](https://github.com/shellscriptx/bashsrc/wiki/string#string.ljust)|string_t|S.ljust|
|[string.rjust](https://github.com/shellscriptx/bashsrc/wiki/string#string.rjust)|string_t|S.rjust|
|[string.tolower](https://github.com/shellscriptx/bashsrc/wiki/string#string.tolower)|string_t|S.tolower|
|[string.toupper](https://github.com/shellscriptx/bashsrc/wiki/string#string.toupper)|string_t|S.toupper|
|[string.trim](https://github.com/shellscriptx/bashsrc/wiki/string#string.trim)|string_t|S.trim|
|[string.ltrim](https://github.com/shellscriptx/bashsrc/wiki/string#string.ltrim)|string_t|S.ltrim|
|[string.rtrim](https://github.com/shellscriptx/bashsrc/wiki/string#string.rtrim)|string_t|S.rtrim|
|[string.remove](https://github.com/shellscriptx/bashsrc/wiki/string#string.remove)|string_t|S.remove|
|[string.rmprefix](https://github.com/shellscriptx/bashsrc/wiki/string#string.rmprefix)|string_t|S.rmprefix|
|[string.rmsuffix](https://github.com/shellscriptx/bashsrc/wiki/string#string.rmsuffix)|string_t|S.rmsuffix|
|[string.replace](https://github.com/shellscriptx/bashsrc/wiki/string#string.replace)|string_t|S.replace|
|[string.mreplace](https://github.com/shellscriptx/bashsrc/wiki/string#string.replace)|string_t|S.mreplace|
|[string.fnreplace](https://github.com/shellscriptx/bashsrc/wiki/string#string.fnreplace)|string_t|S.fnreplace|
|[string.nreplace](https://github.com/shellscriptx/bashsrc/wiki/string#string.nreplace)|string_t|S.nreplace|
|[string.fnnreplace](https://github.com/shellscriptx/bashsrc/wiki/string#string.fnnreplace)|string_t|S.fnnreplace|
|[string.split](https://github.com/shellscriptx/bashsrc/wiki/string#string.split)|string_t|S.split|
|[string.swapcase](https://github.com/shellscriptx/bashsrc/wiki/string#string.swapcase)|string_t|S.swapcase|
|[string.totitle](https://github.com/shellscriptx/bashsrc/wiki/string#string.totitle)|string_t|S.totitle|
|[string.reverse](https://github.com/shellscriptx/bashsrc/wiki/string#string.reverse)|string_t|S.reverse|
|[string.repeat](https://github.com/shellscriptx/bashsrc/wiki/string#string.repeat)|string_t|S.repeat|
|[string.zfill](https://github.com/shellscriptx/bashsrc/wiki/string#string.zfill)|string_t|S.zfill|
|[string.compare](https://github.com/shellscriptx/bashsrc/wiki/string#string.compare)|string_t|S.compare|
|[string.nocasecompare](https://github.com/shellscriptx/bashsrc/wiki/string#string.nocasecompare)|string_t|S.nocasecompare|
|[string.contains](https://github.com/shellscriptx/bashsrc/wiki/string#string.contains)|string_t|S.contains|
|[string.fnmap](https://github.com/shellscriptx/bashsrc/wiki/string#string.fnmap)|string_t|S.fnmap|
|[string.slice](https://github.com/shellscriptx/bashsrc/wiki/string#string.slice)|string_t|S.slice|
|[string.filter](https://github.com/shellscriptx/bashsrc/wiki/string#string.filter)|string_t|S.filter|
|[string.field](https://github.com/shellscriptx/bashsrc/wiki/string#string.field)|string_t|S.field|
|[string.trimspace](https://github.com/shellscriptx/bashsrc/wiki/string#string.trimspace)|string_t|S.trimspace|
> 'S' é o identificador da variável.

### Sinopse:

**string x lista iterável**

As funções da biblioteca **string** tratam a expressão como uma cadeia de caracteres, exceto se a mesma for especificada explicitamente como uma lista iterável.

O uso de uma lista altera o comportamento de uma função, a forma como os dados são avaliados e até mesmo no retorno da função. Se for especificada a função trata individualmente cada elemento contido na lista aplicando os critérios estabelecidos na chamada.

|Tipo|Descrição|
|----|---------|
|string|Expressão única contendo uma cadeia de caracteres.|
|lista iterável|Uma lista contendo uma sequência de elementos.|

**Exemplo:**

Utilizando a função `string.len` para obter o comprimento total de uma sequência de caracteres.

**Código:**

```bash
#!/bin/bash

source builtin.sh
source string.sh

texto="Debian e\nSlackware"

echo "Expressão única:"
string.len "$texto"

echo ---

echo "Lista iterável:"
string.len "$(echo -e "$texto")"
```
Saida:

```
Expressão única:
18
---
Lista iterável:
8
9

``` 
`string.len "$texto"` - Tratou o valor de `$texto` como uma expressão única, retornando a quantidade total de caracteres.


`string.len "$(echo -e "$texto")"` - Tratou o valor de `$texto` como uma lista iterável, pois ao utilizar o comando `echo -e` na passagem do valor foi ativado a interpretação do caractere `\n` fazendo com que a expressão 'Slackware' fosse anexada na próxima linha e assim gerando um lista iterável. 

Os valores retornados refere-se a quantidade total de cada elemento:

```
8 -> "Debian e"
9 -> "Slackware"
```

**Funções booleanas x lista iterável**

Uma função booleana verifica uma determina expressão retornando '0' caso a condição seja verdadeira ou '1' para falso.

No caso de uma lista a função só irá retornar '0' se todos os elementos satisfazerem a condição especificada, caso contrário será retornado '1'.

**Exemplo:**

Considere o conteúdo dos arquivos abaixo:

arq1.txt
```
vermelho
verde
azul
```

arq2.txt
```
vermelho verde azul
```

Utilizando a função `string.hasprefix` para verificar se o arquivo contém o prefixo `ver`.

**Código:**
```bash
#!/bin/bash

source builtin.sh
source string.sh

echo -n "arq1.txt: "
string.hasprefix "$(< arq1.txt)" 'ver' && echo true || echo false

echo -n "arq2.txt: "
string.hasprefix "$(< arq2.txt)" 'ver' && echo true || echo false

```

**Saída:**
```
arq1.txt: false
arq2.txt: true
```

Note que apesar do arquivo `arq1.txt` ter mais de uma expressão que contém o prefixo `ver`, o último elemento
`azul` não atende aos critérios condicionais, fazendo com que a mesma retorne `1' (false).

***
## <a name="string.len">func string.len</a> ##
```
func string.len <[str]exp> => [uint]
```

Retorna o comprimento de 'exp'.


## <a name="string.capitalize">func string.capitalize</a> ##
```
func string.capitalize <[str]exp> => [str]
```

Retorna uma cópia de 'exp' com o primeiro caractere maiúsculo.


## <a name="string.center">func string.center</a> ##
```
func string.center <[str]exp> <[char]fillchar> <[uint]width> => [str]
```

Retorna 'exp' centralizado em largura e comprimento. 
O preenchimento é feito usando o caractere 'fillchar'.


## <a name="string.count">func string.count</a> ##
```
func string.count <[str]exp> <[str]sub> => [uint]
```

Retorna 'N' ocorrências de 'sub' em 'exp'.


## <a name="string.hassuffix">func string.hassuffix</a> ##
```
func string.hassuffix <[str]exp> <[str]suffix> => [bool]
```

Retorna 'true' se 'exp' termina com o 'suffix' especificado,
caso contrário 'false'.


## <a name="string.hasprefix">func string.hasprefix</a> ##
```
func string.hasprefix <[str]exp> <[str]prefix> => [bool]
```

Retorna 'true' se 'exp' inicia com o 'prefix' especificado,
caso contrário 'false'.


## <a name="string.expandspace">func string.expandspace</a> ##
```
func string.expandspace <[str]exp> <[uint]size> => [str]
```

Retorna uma seqüência de caracteres em que os caracteres de espaço são expandidos
para o comprimento especificado em 'size'.


## <a name="string.find">func string.find</a> ##
```
func string.find <[str]exp> <[str]sub> => [int]
```

Retorna o índice mais baixo em 'exp' onde 'sub' é encontrado. Caso contrário
índice será igual a '-1'.


## <a name="string.rfind">func string.rfind</a> ##
```
func string.rfind <[str]exp> <[str]sub> => [int]
```

Retorna o índice mais alto em 'exp' onde 'sub' é encontrado. Caso contrário
índice será igual a '-1'.


## <a name="string.isalnum">func string.isalnum</a> ##
```
func string.isalnum <[str]exp> => [bool]
```

Retorna 'true' se todos os caracteres em 'exp' são alfanuméricos. 
Caso contrário 'false'.


## <a name="string.isalpha">func string.isalpha</a> ##
```
func string.isalpha <[str]exp> => [bool]
```

Retorna 'true' se todos os caracteres em 'exp' forem alfabéticos. 
Caso contrário 'false'.


## <a name="string.isdecimal">func string.isdecimal</a> ##
```
func string.isdecimal <[str]exp> => [bool]
```

Retorna 'true' se todos os caracteres em 'exp' forem dígitos. 
Caso contrário 'false'.


## <a name="string.isdigit">func string.isdigit</a> ##
```
func string.isdigit <[str]exp> => [bool]
```

O mesmo que 'string.decimal'


## <a name="string.isspace">func string.isspace</a> ##
```
func string.isspace <[str]exp> => [bool]
```

Retorna 'true' se todos os caracteres em 'exp' forem espaço. 
Caso contrário 'false'


## <a name="string.isprintable">func string.isprintable</a> ##
```
func string.isprintable <[str]exp> => [bool]
```

Retorna 'true' se todos os caracteres em 'exp' são imprimíveis.
Caso contrário 'false'


## <a name="string.islower">func string.islower</a> ##
```
func string.islower <[str]exp> => [bool]
```

Retorna 'true' se todos os caracteres em 'exp' forem minúsculos.
Caso contrário 'false'.


## <a name="string.isupper">func string.isupper</a> ##
```
func string.isupper <[str]exp> => [bool]
```

Retorna 'true' se todos os caracteres em 'exp' forem maiúsculos.
Caso contrário 'false'.


## <a name="string.istitle">func string.istitle</a> ##
```
func string.istitle <[str]exp> => [bool]
```

Retorna 'true' se o primeiro caractere de todas as palavras forem maiúsculos.
Caso contrário 'false'.


## <a name="string.join">func string.join</a> ##
```
func string.join <[str]iterable> <[str]elem> => [str]
```

Retorna uma string contendo a cópia dos elementos de 'iterable' 
que seja a concatenação de 'elem' entre elementos.


## <a name="string.ljust">func string.ljust</a> ##
```
func string.ljust <[str]exp> <[char]fillchar> <[uint]width> => [str]
```

Retorna 'exp' justificado à esquerda com 'width' de comprimento.
O preenchimento é feito usando o caractere 'fillchar' especificado 


## <a name="string.rjust">func string.rjust</a> ##
```
func string.rjust <[str]exp> <[uint]width> <[char]fillchar> => [str]
```

Retorna 'exp' justificado à direita com 'width' de comprimento.

O preenchimento é feito usando o caractere 'fillchar' especificado 
(o padrão é um espaço)


## <a name="string.tolower">func string.tolower</a> ##
```
func string.tolower <[str]exp> => [str]
```

Retorna uma cópia de 'exp' convertendo todos os caracteres para minúsculo.


## <a name="string.toupper">func string.toupper</a> ##
```
func string.toupper <[str]exp> => [str]
```

Retorna uma cópia de 'exp' convertendo todos os caracteres para maiúsculo.


## <a name="string.trim">func string.trim</a> ##
```
func string.trim <[str]exp> <[str]sub> => [str]
```

Retorna uma cópia de 'exp' removendo todas as ocorrências de 'sub'
à direita e esquerda.


## <a name="string.ltrim">func string.ltrim</a> ##
```
func string.ltrim <[str]exp> <[str]sub> => [str]
```

Retorna uma cópia de 'exp' removendo todas as ocorrências de 'sub' à esquerda.


## <a name="string.rtrim">func string.rtrim</a> ##
```
func string.rtrim <[str]exp> <[str]sub> => [str]
```

Retorna uma cópia de 'exp' removendo todas as ocorrências de 'sub' à direita.


## <a name="string.remove">func string.remove</a> ##
```
func string.remove <[str]exp> <[str]sub> => [str]
```

Retorna uma cópia de 'exp' removendo todas as ocorrências de 'sub'.


## <a name="string.rmprefix">func string.rmprefix</a> ##
```
func string.rmprefix <[str]exp> <[str]prefix> => [str]
```

Retorna uma cópia de 'exp' removendo o inicio da expressão
caso comece com 'prefix'.


## <a name="string.rmsuffix">func string.rmsuffix</a> ##
```
func string.rmsuffix <[str]exp> <[str]suffix> => [str]
```

Retorna uma cópia de 'exp' removendo o final da expressão
caso termine com 'suffix'.


## <a name="string.replace">func string.replace</a> ##
```
func string.replace <[str]exp> <[str]old> <[str]new> <[int]count> => [str]
```

Retorna uma cópia de 'exp' substituindo 'old' por 'new' em 'count' ocorrências.

Se 'count' for igual à '-1' realiza a substituição em todas as ocorrências.

## <a name="string.mreplace">func string.replace</a> ##
```
func string.mreplace <[str]exp> <[str]old> <[str]new> ... => [str]
```
Substitui todas as ocorrências de 'old' por 'new'.

Pode ser especificado mais de conjunto de substituição.

## <a name="string.fnreplace">func string.fnreplace</a> ##
```
func string.fnreplace <[str]exp> <[str]old> <[int]count> <[func]funcname> <[str]args> ... => [str]
```

Retorna uma cópia de 'exp' substituindo 'old' pelo retorno de 'funcname' em 'count' ocorrências.

A função é chamada e a expressão 'old' é passada como argumento posicional '$1' automaticamente

com N'args' (opcional). Se 'count' for igual '-1' chama a função em todas as ocorrências.

**Exemplo 1:**

```bash
#!/bin/bash

source builtin.sh
source string.sh

# Função que converte para maiúsculo.
upper()
{
    # retorno da função
    string.toupper "$1"
}

frase='Viva o linux, linux é vida, linux é o futuro !!!'

string.fnreplace "$frase" "linux" -1 upper
```
**Saída:**
```
Viva o LINUX, LINUX é vida, LINUX é o futuro !!!
```

**Exemplo 2:**

```bash
#!/bin/bash

source builtin.sh
source string.sh

texto='laranja, azul e vermelho'

# Passando argumento na função 'string.repeat' para triplicar todas
# as ocorrências de 'a' no texto.
string.fnreplace "$texto" 'a' -1 string.repeat 3
```
**Saída:**
```
laaaraaanjaaa, aaazul e vermelho
```

## <a name="string.nreplace">func string.nreplace</a> ##
```
func string.nreplace <[str]exp> <[str]old> <[str]new> <[int]match> => [str]
```

Retorna uma cópia de 'exp' substituindo uma única vez 'old' por 'new' em
'N match' da esquerda para direita.


## <a name="string.fnnreplace">func string.fnnreplace</a> ##
```
func string.fnnreplace <[str]exp> <[str]old> <[int]match> <[func]funcname> <[str]args> ...  => [str]
```

Retorna uma cópia de 'exp' substituindo uma única vez 'old' pelo retorno de 'funcname'.

A função é chamada em N'match' passando a ocorrência como argumento posicional '$1' com N'args' (opcional).

**Exemplo:**

Utilizando a função 'string.toupper' para converter para maiúsculo a primeira ocorrência de 'linux' encontrada.

```bash
#!/bin/bash

source builtin.sh
source string.sh

frase='Viva o linux, linux é vida !!!'
tr.fnnreplace "$frase" "linux" 1 string.toupper
```
**Saída:**
```
Viva o LINUX, linux é vida !!!
```

## <a name="string.split">func string.split</a> ##
```
func string.split <[str]exp> <[str]sep> => [str]
```

Retorna uma lista iterável de elementos em 'exp' utilizando 'sep'
como delimitador.


## <a name="string.swapcase">func string.swapcase</a> ##
```
func string.swapcase <[str]exp> => [str]
```

Retorna uma cópia de 'exp' convertendo os caracteres de minúsculo para maiúsculo e vice-versa.


## <a name="string.totitle">func string.totitle</a> ##
```
func string.totitle <[str]exp> = [str]
```

Retorna uma versão titulada de 'exp', ou seja, as palavras começam com
caractere título. Os caracteres restantes são convertidos para minúsculo.


## <a name="string.reverse">func string.reverse</a> ##
```
func string.reverse <[str]exp> => [str]
```

Retorna a string 'exp' revertendo a sequência dos caracteres.


## <a name="string.repeat">func string.repeat</a> ##
```
func string.repeat <[str]exp> <[uint]count> => [str]
```

Retorna 'count' copias de 'exp'.


for ((i=0; i < $2; i++)); do echo -n "$1"; done; echo
## <a name="string.zfill">func string.zfill</a> ##
```
func string.zfill <[uint]num> <[uint]width> => [uint]
```

Retorna um inteiro sem sinal com zeros à esquerda para preencher um campo com 'width' comprimento.


## <a name="string.compare">func string.compare</a> ##
```
func string.compare <[str]exp1> <[str]exp2> => [bool]
```

Retorna 'true' se 'exp1' for igual a 'exp2'. Caso contrário 'false'.


## <a name="string.nocasecompare">func string.nocasecompare</a> ##
```
func string.nocasecompare <[str]exp1> <[str]exp2> => [bool]
```

Retorna 'true' se 'exp1' for igual a 'exp2', ignorando a diferenciação de caracteres maiúsculos e minúsculos. Caso contrário 'false'.


## <a name="string.contains">func string.contains</a> ##
```
func string.contains <[str]exp> <[str]sub> => [bool]
```

Retorna 'true' se 'exp' contém 'sub'. Caso contrário 'false'.

## <a name="string.fnmap">func string.fnmap</a> ##
```
func string.fnmap <[str]exp> <[func]funcname> <[str]args> ... => [str]
```

Retorna uma cópia de 'exp' com todos os caracteres modificados de acordo com
a função de mapeamento.

'funcname' é chamada a cada caractere lido passando o mesmo como argumento posicional '$1' com N'args' (opcional).

**Exemplo 1:**

```bash
#!/bin/bash

source builtin.sh
source string.sh

# Duplicando todos os caractere. 
string.fnmap 'Linux' string.repeat 2
```
**Saída:**
```
LLiinnuuxx
```

**Exemplo 2:**

```bash
#!/bin/bash

source builtin.sh
source string.sh

# Adicionado um zero a cada digito.
$ string.fnmap '11111' string.zfill 2
```
**Saída:**
```
0101010101
```

## <a name="string.slice">func string.slice</a> ##
```
func string.slice <[str]exp> <[slice]slice> ... => [str]
```

Retorna uma substring de 'exp' a partir do intervalo '[ini:len]' especificado.

Onde 'ini' indica a posição inicial e 'len' o comprimento.

Se 'len' for omitido, lê o comprimento total de 'exp'.

Se 'ini' for omitido, lê a partir da posição '0'.

O slice é um argumento variável podendo conter um ou mais intervalos determinando o conjunto de captura do slice que o antecede.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source string.sh

texto='Programar em Shell Script é vida'

# Capturando a expressão 'Shell Script'
string.slice "$texto" [13:12]
```
**Saída:**
```
Shell Script
```

O mesmo efeito combinando dois slices.

```bash

source builtin.sh
source string.sh

string.slice "$texto" [13:][:-6]
```
**Sáida:**
```
Shell Script
```

Lendo os primeiros 25 caracteres

```bash
#!/bin/bash

source builtin.sh
source string.sh

string.slice "$texto" [:25]
```
**Saída:**
```
Programar em Shell Script
```

**Por implementação:**

#### Exemplo (string.slice):
```bash
#!/bin/bash

source builtin.sh
source string.sh

# Implementa 'texto'.
var texto string_t

# Texto
texto='Programar em Shell Script é vida'

# Lê o texto a partir da posição '19'.
echo -n '1: '
texto.slice [19:]

# Capturando a expressão 'script' aplicando remoção de caracteres
# através de notação negativa.
# Lê o texto a partir da posição '19' em diante com exceção dos últimos
# 7 caracteres.
echo -n '2: '
texto.slice [19:][:-7]
```
#### Saída:
```
1: Script é vida
2: Script
```

## <a name="string.filter">func string.filter</a> ##
```
func string.filter <[str]exp> <[flag]name> ... => [str]
```

Retorna uma cópia de 'exp' filtrando somente a sequência de caracteres
em 'name'.

'name' deve ser o nome da flag que especifica o tipo da cadeia a ser capturada. 

Mais de uma 'flag' pode ser informada.

|Flags|Descrição|
|------|----------|
|alnum|todas as letras e dígitos.|
|alpha|todas as letras.|
|cntrl|todos os caracteres de controle.|
|digit|todos os dígitos.|
|graph|todos os caracteres exibíveis, exceto espaços.|
|lower|todas as letras minúsculas.|
|print|todos os caracteres exibíveis, inclusive espaços.|
|punct|todos os caracteres de pontuação.|
|upper|todas as letras maiúsculas.|
|xdigit|todos os dígitos hexadecimais.|
|space|todos os espaços e tabulações.|

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source string.sh

texto='Linux nasceu em 1991 e o pai da criança é Linus Torvalds.'

# Somente os digitos e letras maiúsculas.
string.filter "$texto" digit upper
```
**Saída:**
```
L1991LT
```

## <a name="string.field">func string.field</a> ##
```
func string.field <[str]exp> <[char]sep> <[int]num> ... => [str]
```

Retorna 'N' campo(s) delimitado(s) por 'sep' em 'exp', onde campo inicia a partir da posição '1' podendo especificar um ou mais campos. 

Utilize notação negativa para leitura reversa, onde '-1' refere-se ao último campo, '-2' penúltimo e assim por diante.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source string.sh

texto='Debian,Slackware,CentOS,ArchLinux,Ubuntu,Fedora'

# Somente o primeiro campo
string.field "$texto" ',' 1

# Os três primeiros
$ string.field "$texto" ',' {1..3}

# Todos os campos exceto 'CentOS'
$ string.field "$texto" ',' {1..2} {4..6}
```
**Saída:**
```
Debian
Debian Slackware CentOS
Debian Slackware ArchLinux Ubuntu Fedora
```

## <a name="string.trimspace">func string.trimspace</a> ##
```
func string.trimspace <[str]exp> => [str]
```

Retorna uma cópia de 'exp' removendo os espaços excessivos.
