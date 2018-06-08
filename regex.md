### Biblioteca: [regex.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/regex.sh)
***
### Descrição:

Funções para implementação de expressões regulares estendidas (ERE).

***
|Tipo|
|-|
|regex_t|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[regex.findall](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.findall)|regex_t|S.findall|
|[regex.fullmatch](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.fullmatch)|regex_t|S.fullmatch|
|[regex.match](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.match)|regex_t|S.match|
|[regex.search](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.search)|regex_t|S.search|
|[regex.split](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.split)|regex_t|S.split|
|[regex.ismatch](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.ismatch)|regex_t|S.ismatch|
|[regex.groups](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.groups)|regex_t|S.groups|
|[regex.fngroups](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.fngroups)|regex_t|S.fngroups|
|[regex.fnngroups](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.fnngroups)|regex_t|S.fnngroups|
|[regex.savegroups](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.savegroups)|regex_t|S.savegroups|
|[regex.replace](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.replace)|regex_t|S.replace|
|[regex.nreplace](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.nreplace)|regex_t|S.nreplace|
|[regex.fnreplace](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.fnreplace)|regex_t|S.fnreplace|
|[regex.fnnreplace](https://github.com/shellscriptx/bashsrc/wiki/regex#regex.fnnreplace)|regex_t|S.fnnreplace|
> 'S' é o identificador da variável.
***
### <a name="regex.findall">func regex.findall</a> ###
```
func regex.findall <[str]pattern> <[str]exp> <[bool]case> => [str]|[str]|[str]
```

Retorna uma lista de todas as correspondências não sobrepostas na cadeia.

Se um ou mais grupos de captura estiverem presentes no padrão, é retornado uma lista de grupos no seguinte padrão: `fullmatch|group1|group2|...`

#### Exemplo: (regex.findall)
```bash
#!/bin/bash

source builtin.sh
source string.sh
source regex.sh

texto='Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993'

# Expressão regular com 2 grupos de captura.
retorno=$(regex.findall '^\w+.*\s(\w+),.*\s([0-9]+) de' "$texto" true)  # salvando.

# Imprimindo
echo "Retorno:" $retorno
echo "Ocorrência completa:" $(string.field "$retorno" '|' 1)
echo "Grupo 1:" $(string.field "$retorno" '|' 2)
echo "Grupo 2:" $(string.field "$retorno" '|' 3)
```
**Saída:**
```
Retorno: Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de|Linux|16
Ocorrência completa: Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de
Grupo 1: Linux
Grupo 2: 16
```
### <a name="regex.fullmatch">func regex.fullmatch</a> ###
```
func regex.fullmatch <[str]pattern> <[str]exp> <[bool]case> => [uint]|[uint]|[str]
```

Força 'pattern' a coincidir com toda sequência em 'exp', retornado o intervalo e a string da ocorrência. 

#### Exemplo: (regex.fullmatch)
```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto='Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993'

# Qualquer coisa do inicio ao fim.
regex.fullmatch '^.*$' "$texto" true
```
**Saída:**
```
0|84|Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993
```
### <a name="regex.match">func regex.match</a> ###
```
func regex.match <[str]pattern> <[str]exp> <[bool]case> => [int]|[int]|[str]
```

Aplica o padrão no inicio da string retornando a expressão se coincidir ou nulo se não for encontrado.

#### Exemplo: (regex.match)
```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto='Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993'

# Primeira palavra.
regex.match '\w+' "$texto" true
```
**Saida:**
```
0|9|Slackware
```
### <a name="regex.search">func regex.search</a> ###
```
func regex.search <[str]pattern> <[str]exp> <[bool]case> => [uint]|[uint]|[str]
```

Busca uma correspondência do padrão 'pattern' em 'exp', retornando o índice de intervalo do objeto da correspondência ou nulo se não houver.

A correspondência é retornada no seguinte padrão: `start|end|match`

#### Exemplo: (regex.search)
```bash
source builtin.sh
source regex.sh

texto='Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993'

# Procurando por uma palavra que inicie com 'L'.
regex.search '\bL\w+' "$texto" true
```
**Saída:**
```
47|52|Linux
```
### <a name="regex.split">func regex.split</a> ###
```
func regex.split <[str]pattern> <[str]exp> <[bool]case> => [str]
```

Divide a string 'exp' pela ocorrências do padrão, retornando uma lista contendo as substrings resultantes, no seguinte padrão: `substring1|substring2|substring3|...`

#### Exemplo: (regex.split)
```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto='Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993'

# Divide a expressão sempre que encontrar a palavra 'de' ou 'da'.
regex.split '\bd[ea]\b' "$texto" true
```
**Saída:**
```
Slackware é o nome 
 mais antiga distribuição Linux, lançada em 16 
 julho 
 1993
```
### <a name="regex.ismatch">func regex.ismatch</a> ###
```
func regex.ismatch <[str]pattern> <[str]exp> <[bool]case> => [bool]
```

Retorna 'true' se o padrão coincidir em 'exp', caso contrário retorna 'false'.

#### Exemplo: (regex.ismatch)
```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto='Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993'

# Verificando se ambas palavras estão presentes na expressão.
regex.ismatch 'Slackware.*Linux' "$texto" true && echo "LINUX" || echo "OUTROS"     # true
regex.ismatch 'Slackware.*Ruindows' "$texto" true && echo "LINUX" || echo "OUTROS"  # false
```
**Saída:**
```
LINUX
OUTROS
```
### <a name="regex.groups">func regex.groups</a> ###
```
func regex.groups <[str]pattern> <[str]exp> <[bool]case> => [str]
```

Retorna uma lista de grupos de captura se presentes no padrão.

#### Exemplo: (regex.groupos)
```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto='Slackware é o nome da mais antiga distribuição Linux, lançada em 16 de julho de 1993'

# Capturando somente os números.
regex.groups '([0-9]+)' "$texto" true
```
**Saída:**
```
16
1993
```
### <a name="regex.fngroups">func regex.fngroups</a> ###
```
func regex.fngroups <[str]pattern> <[str]exp> <[str]new> <[int]count> <[bool]case> <[func]funcname> <[str]args> ... => [str] 
```

Substitui os retrovisores dos grupos de captura em 'new' pelo retorno de 'funcname' em 'count' ocorrências. 
Se 'count' for igual a '-1' realiza a substituição em todas as ocorrências.

Chama 'funcname' passando como argumento posicional '$1' o grupo de captura se presente com 'N'args (opcional) a cada ocorrência de 'pattern' em 'exp', substituindo os retrovisores  \1, \2, \3 ... pelo retorno da função.

Toda a ocorrência incluindo os grupos de captura são representados pelo caractere '&' e que também é passado como argumento.

A função é chamada somente se o grupo de captura estiver presente ou '&' for especificado.

#### Exemplo: (regex.fngroups)

Dobrando o valor do último número contido na expressão.

```bash
#!/bin/bash

source builtin.sh
source regex.sh

nums='num: 4, num: 10, num: 50'

dobrar(){
    arg=$1

    # Efetua a operação se 'arg' for um número, caso contrário retorna o padrão.
    __isnum__ arg && echo $(($1 * 2)) || echo $1
}

echo -n "Antes: "
echo $nums

echo -n "Depois: "
regex.fngroups "^.*\s([0-9]+)$" "$nums" "& -> \1" 1 true dobrar
```

**Saida:**
```
Antes: num: 4, num: 10, num: 50
Depois: num: 4, num: 10, num: 50 -> 100
```

### <a name="regex.fnngroups">func regex.fnngroups</a> ###
```
func regex.fnngroups <[str]pattern> <[str]exp> <[str]new> <[uint]match> <[bool]case> <[func]funcname> <[str]args> ... => [str] 
```

Substitui os retrovisores dos grupos de captura em 'new' pelo retorno de 'funcname' em 'match' ocorrência.

Chama 'funcname' passando como argumento posicional '$1' o grupo de captura se presente com 'N'args (opcional).

Toda a ocorrência incluindo os grupos de captura são representados pelo caractere '&' e que também é passado como argumento.

A função é chamada somente se o grupo de captura estiver presente ou '&' for especificado.

### <a name="regex.savegroups">func regex.savegroups</a> ###
```
func regex.savegroups <[str]pattern> <[str]exp> <[bool]case> <[array]name>
```

#### Exemplo: (regex.savegroups)

Salva os grupos de captura ou ocorrências casadas em array 'name'.

```bash
#!/bin/bash
# script: regroup.sh

source builtin.sh
source regex.sh
source array.sh

var grupo array_t

# Inicializando array.
grupo=()

# Compila o padrão e inicia a variável 're' do tipo 'regex'.
padrao='(<[^>]+>)'

texto="Seja livre use <Linux>. Escolha sua distro <Debian>, <Slackware>, <Redhat> e desfrute da liberdade."

# Aplica a regex em 'texto' e salva as expressões casadas em 'grupo'.
regex.savegroups "$padrao" "$texto" true grupo

# Lista os elementos de 'grupo'.
for grp in "${grupo[@]}"
do
echo "grupo $((i++)): $grp"
done

# Exibe parte da expressão casada.
echo -e "\nExpressão: ${grupo[@]}"

# FIM
```

**Saída:**
```
grupo 0: <Linux>
grupo 1: <Debian>
grupo 2: <Slackware>
grupo 3: <Redhat>

Expressão: Seja livre use <Linux> <Debian> <Slackware> <Redhat>
```

### <a name="regex.replace">func regex.replace</a> ###
```
func regex.replace <[str]pattern> <[str]exp> <[str]new> <[int]count> <[bool]case> => [str]
```

Substitui 'count' vezes o padrão em 'pattern' por 'new'. Se 'count' for igual à '-1', aplica a substituição em todas as ocorrências. 

A expressão em 'pattern' pode ser uma ERE (expressão regular estendida), podendo utilizar retrovisores '&, \1, \2, \3 ...' em 'new' se grupos de captura estiverem presentes entre parênteses '(...)'.

#### Exemplo: (regex.replace)

```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto='O Linux tem 26 anos de idade, criado em 1991 por Linus Torvalds.'

echo -e "$texto\n"

# Removendo tudo antes de 'Linux Torvalds'.
echo -n '1 - '
regex.replace "^.*por " "$texto" '' 1 true

# Retirando somente os números.
echo -n '2 - '
regex.replace "[0-9]+" "$texto" '' -1 true

# Colocando os números entre '[...]' utilizando grupo/retrovisor.
# '\1' represeta o padrão casado no primeiro grupo entre (...).
echo -n '3 - '
regex.replace "([0-9]+)" "$texto" '[\1]' -1 true
```
**Saída:**
```
O Linux tem 26 anos de idade, criado em 1991 por Linus Torvalds.

1 - Linus Torvalds.
2 - O Linux tem  anos de idade, criado em  por Linus Torvalds.
3 - O Linux tem [26] anos de idade, criado em [1991] por Linus Torvalds.
```

### <a name="regex.nreplace">func regex.nreplace</a> ###
```
func regex.nreplace <[str]pattern> <[str]exp> <[str]new> <[uint]match> <[bool]case> => [str]
```

Substitui 'pattern' por 'new' em 'match' ocorrência. A expressão em 'pattern' pode ser uma ERE (expressão regular estendida), podendo utilizar retrovisores '\\1, \\2, \\3 ...' em 'new' se grupos de captura estiverem presentes entre parenteses '(...)'.

#### Exemplo: (regex.nreplace)

```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto='A Informática é uma ciência esotérica'

echo -e "$texto\n"

# Apagando a quinta palavra.
echo -n '1 - '
regex.nreplace '\s\w+' "$texto" '' 5 true

# Colocando entre parênteses a terceira palavra com mais de 3 letras.
echo -n '2 - '
regex.nreplace '\s(\w{3,})' "$texto" ' (\1)' 3 true

# Criando dois grupos de captura e invertendo a ordem dos retrovisores
# '\1' e '\2' para geração de uma nova frase.
echo -n '3 - '
regex.nreplace "(\w{3,}).*\s(\w{3,})$" "$texto" '\2 \1' 1 true
```
**Saída:**
```
A Informática é uma ciência esotérica

1 - A Informática é uma ciência
2 - A Informática é uma (ciência) esotérica
3 - A esotérica Informática
```

### <a name="regex.fnreplace">func regex.fnreplace</a> ###
```
func regex.fnreplace <[str]pattern> <[str]exp> <[int]count> <[bool]case> <[func]funcname> <[str]args> ... => [str]
```

Substitui 'count' vezes o padrão em 'pattern' pelo retorno de 'funcname', cujo identificador é uma função válida que é chamada e recebe automaticamente como argumento posicional '$1' o padrão casado e com N'args' (opcional). 

Se 'count' for igual à '-1' aplica em todas as ocorrências. 

A expressão em 'pattern' pode ser uma ERE (expressão regular estendida).

#### Exemplo: (regex.fnreplace)

```bash
#!/bin/bash

source builtin.sh
source regex.sh

texto="Contagem regressiva: 5, 4, 3, 2, 1"

echo -e "$texto\n"

# Rotular números pares e ímpares.
rotular(){
[[ $(($1%2)) -eq 0 ]] && res="par=($1)" || res="impar=($1)"
echo "$res"
}

# Incrementando '10' ao valor atual.
somando(){
echo "$(($1+10))"
}

# Somente os números ímpares.
impar(){
[[ $(($1%2)) -eq 0 ]] || echo "$1" 
}

# Adicionando uma casa decimal.
decimal(){
echo "$1.0" 
}

echo -n '1 - '
regex.fnreplace "[0-9]+" "$texto" -1 true rotular

echo -n '2 - '
regex.fnreplace "[0-9]+" "$texto" -1 true somando

echo -n '3 - '
regex.fnreplace "[0-9]+" "$texto" -1 true impar

echo -n '4 - '
regex.fnreplace "[0-9]+" "$texto" 2 true decimal
```
**Saída:**
```
Contagem regressiva: 5, 4, 3, 2, 1

1 - Contagem regressiva: impar=(5), par=(4), impar=(3), par=(2), impar=(1)
2 - Contagem regressiva: 15, 14, 13, 12, 11
3 - Contagem regressiva: 5, , 3, , 1
4 - Contagem regressiva: 5.0, 4.0, 3, 2, 1
```

### <a name="regex.fnnreplace">func regex.fnnreplace</a> ###
```
func regex.fnnreplace <[str]pattern> <[str]exp> <[uint]match> <[bool]case> <[func]funcname> <[str]args> ... => [str]
```

Substitui o padrão em 'pattern' pelo retorno de 'funcname' em 'match' ocorrência. 'funcname' é o identificador de uma função válida que é chamada e recebe automaticamente como argumento posicional '$1' o padrão casado e com N'args' (opcional).

A expressão em 'pattern' pode ser uma ERE (expressão regular estendida).

#### Exemplo: (regex.fnnreplace)

```bash
#!/bin/bash

source builtin.sh
source regex.sh
source string.sh

texto='Slackware é uma distro Linux lançada em 16/7/1993'

mes_nome(){
# Verifica o número do mês e atribui o nome.
    case ${1////} in
        1) mes='janeiro';;
        2) mes='fevereiro';;
        3) mes='março';;
        4) mes='abril';;
        5) mes='maio';;
        6) mes='junho';;
        7) mes='julho';;
        8) mes='agosto';;
        9) mes='setembro';;
       10) mes='outubro';;
       11) mes='novembro';;
       12) mes='dezembro';;
    esac

    # Retorna a expressão com o nome.
    echo " $mes de "
}

maiusculo(){
string.toupper "$1"
}

mascara(){
echo "[#]"
}

echo -e "$texto\n"

# Atribui nome ao número do mês.
echo -n '1 - '
regex.fnnreplace '/([1-9]|1[0-2])/' "$texto" 1 true mes_nome

# Converte para maiúsculo a primeira palavra que começa com 'L'.
echo -n '2 - '
regex.fnnreplace 'L\w+' "$texto" 1 true maiusculo

# Mascara o vigésimo quarto caractere.
echo -n '3 - '
regex.fnnreplace '.' "$texto" 24 true mascara

# Invertendo a ordem dos caracteres da primeira palavra com chamada
# direta a função 'string.reverse'.
echo -n '4 - '
regex.fnnreplace '^\w+' "$texto" 1 true string.reverse

echo -n '5 - '
# Triplicando a quarta palavra com chamada direta a função 'string.repeat'
regex.fnnreplace '\s\w+' "$texto" 4 true string.repeat 3
```
**Saída:**
```
Slackware é uma distro Linux lançada em 16/7/1993

1 - Slackware é uma distro Linux lançada em 16 julho de 1993
2 - Slackware é uma distro LINUX lançada em 16/7/1993
3 - Slackware é uma distro [#]inux lançada em 16/7/1993
4 - erawkcalS é uma distro Linux lançada em 16/7/1993
5 - Slackware é uma distro Linux Linux Linux lançada em 16/7/1993
```