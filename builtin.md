### Biblioteca: [builtin.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/builtin.sh)
***
### Descrição:

Biblioteca padrão para implementação e tratamento de "tipos", manipulação de listas, loops, conversão e etc.
***
|Tipo|
|--|
|var_t|
|ptr_t|
|obj_t|

_Todos os objetos são implementados por **obj_t**._

_A variável implementada por **ptr_t** é um ponteiro, ou seja, as alterações realizadas pelos métodos refletem diretamente no objeto._
***
|Variável|Valor|
|-|-|
|NULL|0|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[var](https://github.com/shellscriptx/bashsrc/wiki/builtin#var)|-|-|
|[input](https://github.com/shellscriptx/bashsrc/wiki/builtin#input)|-|-|
|[has](https://github.com/shellscriptx/bashsrc/wiki/builtin#has)|-|-|
|[swap](https://github.com/shellscriptx/bashsrc/wiki/builtin#swap)|-|-|
|[sum](https://github.com/shellscriptx/bashsrc/wiki/builtin#sum)|-|-|
|[fnmap](https://github.com/shellscriptx/bashsrc/wiki/builtin#fnmap)|-|-|
|[filter](https://github.com/shellscriptx/bashsrc/wiki/builtin#filter)|-|-|
|[chr](https://github.com/shellscriptx/bashsrc/wiki/builtin#chr)|-|-|
|[ord](https://github.com/shellscriptx/bashsrc/wiki/builtin#ord)|-|-|
|[hex](https://github.com/shellscriptx/bashsrc/wiki/builtin#hex)|-|-|
|[bin](https://github.com/shellscriptx/bashsrc/wiki/builtin#bin)|-|-|
|[oct](https://github.com/shellscriptx/bashsrc/wiki/builtin#oct)|-|-|
|[htoi](https://github.com/shellscriptx/bashsrc/wiki/builtin#htoi)|-|-|
|[btoi](https://github.com/shellscriptx/bashsrc/wiki/builtin#btoi)|-|-|
|[otoi](https://github.com/shellscriptx/bashsrc/wiki/builtin#otoi)|-|-|
|[len](https://github.com/shellscriptx/bashsrc/wiki/builtin#len)|-|-|
|[range](https://github.com/shellscriptx/bashsrc/wiki/builtin#range)|-|-|
|[fnrange](https://github.com/shellscriptx/bashsrc/wiki/builtin#fnrange)|-|-|
|[isobj](https://github.com/shellscriptx/bashsrc/wiki/builtin#isobj)|-|-|
|[sorted](https://github.com/shellscriptx/bashsrc/wiki/builtin#sorted)|-|-|
|[fndef](https://github.com/shellscriptx/bashsrc/wiki/builtin#fndef)|-|-|
|[enum](https://github.com/shellscriptx/bashsrc/wiki/builtin#enum)|-|-|
|[min](https://github.com/shellscriptx/bashsrc/wiki/builtin#min)|-|-|
|[max](https://github.com/shellscriptx/bashsrc/wiki/builtin#max)|-|-|
|[list](https://github.com/shellscriptx/bashsrc/wiki/builtin#list)|-|-|
|[unique](https://github.com/shellscriptx/bashsrc/wiki/builtin#unique)|-|-|
|[reversed](https://github.com/shellscriptx/bashsrc/wiki/builtin#reversed)|
|[iter](https://github.com/shellscriptx/bashsrc/wiki/builtin#iter)|-|-|
|[fniter](https://github.com/shellscriptx/bashsrc/wiki/builtin#fniter)|-|-|
|[niter](https://github.com/shellscriptx/bashsrc/wiki/builtin#niter)|-|-|
|[mod](https://github.com/shellscriptx/bashsrc/wiki/builtin#mod)|-|-|
|[count](https://github.com/shellscriptx/bashsrc/wiki/builtin#count)|
|[all](https://github.com/shellscriptx/bashsrc/wiki/builtin#all)|-|-|
|[any](https://github.com/shellscriptx/bashsrc/wiki/builtin#any)|-|-|
|[del](https://github.com/shellscriptx/bashsrc/wiki/builtin#del)|-|-|
|[\_\_type\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__type__)|var_t|S.\_\_type\_\_|
|[\_\_len\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__len__)|var_t|S.\_\_len\_\_|
|[\_\_quote\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__quote__)|var_t|S.\_\_quote\_\_|
|[\_\_typeval\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__typeval__)|var_t|S.\_\_typeval\_\_|
|[\_\_isval\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__isval__)|var_t|S.\_\_isval\_\_|
|[\_\_isnum\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__isnum__)|var_t|S.\_\_isnum\_\_|
|[\_\_isnull\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__isnull__)|var_t|S.\_\_isnull\_\_|
|[\_\_in\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__in__)|var_t|S.\_\_in\_\_|
|[\_\_dec\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__dec__)|var_t|S.\_\_dec\_\_|
|[\_\_eq\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__eq__)|var_t|S.\_\_eq\_\_|
|[\_\_ne\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__ne__)|var_t|S.\_\_ne\_\_|
|[\_\_gt\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__gt__)|var_t|S.\_\_gt\_\_|
|[\_\_ge\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__ge__)|var_t|S.\_\_ge\_\_|
|[\_\_lt\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__lt__)|var_t|S.\_\_lt\_\_|
|[\_\_le\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__le__)|var_t|S.\_\_le\_\_|
|[\_\_float\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__float__)|var_t, ptr_t|S.\_\_float\_\_|
|[\_\_upper\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__upper__)|var_t, ptr_t|S.\_\_upper\_\_|
|[\_\_lower\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__lower__)|var_t, ptr_t|S.\_\_lower\_\_|
|[\_\_swapcase\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__swapcase__)|var_t, ptr_t|S.\_\_swapcase\_\_|
|[\_\_rev\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__rev__)|var_t, ptr_t|S.\_\_rev\_\_|
|[\_\_repl\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__repl__)|var_t, ptr_t|S.\_\_repl\_\_|
|[\_\_rm\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__rm__)|var_t, ptr_t|S.\_\_rm\_\_|
|[\_\_ins\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__ins__)|var_t, ptr_t|S.\_\_insert\_\_|
|[\_\_app\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__app__)|var_t, ptr_t|S.\_\_append\_\_|
|[\_\_fnmap\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__fnmap__)|var_t, ptr_t|S.\_\_fnmap\_\_|
|[\_\_iter\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__iter__)|var_t|S.\_\_iter\_\_|
|[\_\_typeof\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__typeof__)|obj_t|S.\_\_typeof\_\_|
|[\_\_sizeof\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__sizeof__)|obj_t|S.\_\_sizeof\_\_|
|[\_\_imp\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__imp__)|obj_t|S.\_\_imp\_\_|
|[\_\_del\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__del__)|obj_t|S.\_\_del\_\_|
|[\_\_attr\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__attr__)|obj_t|S.\_\_attr\_\_|
|[\_\_repr\_\_](https://github.com/shellscriptx/bashsrc/wiki/builtin#func-__repr__)|obj_t|S.\_\_repr\_\_|
> 'S' é o identificador da variável.
***
## <a name="var">func var</a> ##
```
func var <[var]varname> ... <[type]object_t> => [bool]
```
Implementa 'varname' com 'object_t'

Pode ser especificada uma ou mais variáveis.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh

# Implementando múltiplas variáveis com o tipo 'var_t'.
var v1 v2 v3 var_t

# Valores
v1='linux'
v2='Windows'
v3='shell script'

# Executando os métodos do tipo implementado.
v1.__upper__
v2.__repl__ 'W' 'Ru'
v3.__rev__
```
**Saída:**
```
LINUX
Ruindows
tpircs llehs
```

## <a name="input">func input</a> ##
```
func input <[flag]type> <[str]prompt> <[var]varname> => [bool]
```
Exibe o 'prompt' de inserção e salva em 'varname' os dados da entrada padrão.

Retorna 'true' se o valor inserido for do tipo especificado em 'type', caso contrário retorna 'false' e o valor é definido como nulo.

Flag é o tipo do dado suportado. Veja: [Flag type](https://github.com/shellscriptx/bashsrc/wiki/Introdu%C3%A7%C3%A3o#flag-type)

**Exemplo 1:**
```bash
#!/bin/bash

source builtin.sh

# Entrada de dados
input str 'Nome1: ' nome1
input uint "Idade1: " idade1
input str 'Nome2: ' nome2
input uint "Idade2: " idade2

# Imprime os valores
echo -e '\n==== DADOS ===='
echo "nome1 -> $nome1"
echo "idade1 -> $idade1"
echo ---
echo "nome2 -> $nome2"
echo "idade2 -> $idade2"
```
**Entrada:**
```
Nome1: Aline
Idade1: 21
Nome2: Fernanda
Idade2: 32F        # /* IDADE INVÁLIDA  */
```
**Saída:**
```
==== DADOS ====
nome1 -> Aline
idade1 -> 21
---
nome2 -> Fernanda
idade2 ->           # /* NULO */
```

**Exemplo 2:**

Criando uma pilha de input's conectando o status de retorno com `&&` e `||` para validação dos campos em série.

```bash
source builtin.sh

# Entrada de dados
input str 'Nome: ' nome &&
input uint 'Idade: ' idade &&
input email 'E-mail: ' email &&
input date 'Data de nascimento: ' ndata &&
input url 'Homepage: ' site || {
    echo -e "** ERRO **\n"
    echo "O(s) campo(s) contém dados inválidos."
    # Finaliza o script
    exit 1
}

```
**Entrada:**
```
Nome: Maria
Idade: 37
E-mail: mariafnades_rj@gmail.com
Data de nascimento: 10/13/1984          # /* DATA INVÁLIDA */
** ERRO **

O(s) campo(s) contém dados inválidos.
```
> A mensagem de erro é exibida após a inserção do dado inválido e a execução do script é interrompida e o último input não é executado.

**Exemplo 3:**

Utilizando o operador `<<<` para redirecionar o valor armazenado na variável de volta para o input validar o tipo especificado e retornar a mensagem adequada.

```bash
#!/bin/bash

source builtin.sh

# IP's
ip1=192.168.1.10
ip2=192.168.260.300

# Validando
echo -n "$ip1 -> "
input ipv4 '' ip1 <<< $ip1 && echo OK || echo INVÁLIDO

echo -n "$ip2 -> "
input ipv4 '' ip2 <<< $ip2 && echo OK || echo INVÁLIDO
```
**Saída:**
```
192.168.1.10 -> OK
192.168.260.300 -> INVÁLIDO
```
## <a name="has">func has</a> ##
```
func has  <[str]exp1> on <[str]exp2> => [bool]
```
Retorna 'true' se 'exp2' contém 'exp1'. Caso contrário 'false'

## <a name="swap">func swap</a> ##
```
func swap  <[var]name1> <[var]name2>
```
Troca o valor de 'name1' pelo valor de 'name2'.

## <a name="sum">func sum</a> ##
```
func sum  <[int]num> ... => [int]
```

Retorna o resultado da soma de todos os elementos.

## <a name="fnmap">func fnmap</a> ##
```
func fnmap  <[var]name> <[func]funcname> <[str]args> ...
```

Chama 'funcname' a cada iteração de 'name' passando automaticamente o elemento

atual como argumento posicional '$1' seguido de 'N'args (opcional).

O objeto irá depender do tipo de dado em 'name', aplicando os seguintes critérios:

|Tipo|Iteração|
|----|---------|
|var|itera cada caractere da expressão.|
|array|itera o elemento.|
|map|itera a chave.|

## <a name="filter">func filter</a> ##
```
func filter  <[var]name> <[func]funcname> <[str]args> ... => [str]
```

Chama 'funcname' a cada iteração dos elementos contidos em 'name', passando

automaticamente o elemento atual como argumento posicional '$1' com 'N'args (opcional).

O elemento é retornado somente se o retorno de 'fucname' for igual à 0 (zero).

O comportamento da iteração irá depender do tipo de objeto passado em 'var'.

|Tipo|Descrição|
|----|------|
|var|Lê cada caractere da expressão.|
|map|Lê as chaves de map.|
|array|Lê os elementos contidos no array.|

## <a name="chr">func chr</a> ##
```
func chr  <[uint]code> => [char]
```

Retorna um caractere representado por 'code' na tabela ascii

## <a name="ord">func ord</a> ##
```
func ord  <[char]ch> => [uint]
```

Retorna um valor inteiro da representação ordinal de 'ch'.

## <a name="hex">func hex</a> ##
```
func hex  <[int]num> => [hex]
```

Converte 'num' para base hexadecimal.

## <a name="bin">func bin</a> ##
```
func bin  <[int]num> => [bin]
```

Converte 'num' para base binária.

## <a name="oct">func oct</a> ##
```
func oct  <[int]num> => [oct]
```

Converte 'num' para base octal.

## <a name="htoi">func htoi</a> ##
```
func htoi  <[hex]base> => [int]
```

Converte para inteiro a base hexadecimal em 'base'.

## <a name="btoi">func btoi</a> ##
```
func btoi  <[bin]base> => [int]
```

Converte para inteiro a base binária em 'base'.

## <a name="otoi">func otoi</a> ##
```
func otoi  <[oct]base> => [int]
```

Converte para inteiro a base octal em 'base'.

## <a name="len">func len</a> ##
```
func len  <[var]name> => [uint]
```

Retorna o comprimento de 'name'.

'name' pode ser do tipo var, array ou map.

|Tipo|Retorno|
|-|-|
|var|Retorna o total de caracteres.|
|array e map|Retorna o total de elementos.|

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh

distro=(Debian Slacware RedHat)
nome='Debian'

echo -n 'Array: '
len distro

echo -n 'Var: '
len nome
```

**Saída:**

```
Array: 3
Var: 6
```

## <a name="range">func range</a> ##
```
func range  <[int]min> <[int]max> <[int]step> => [int]
```

Retorna uma lista iterável contendo uma sequência de números inteiros

a partir de 'min' até 'max' com 'step' intervalos.

**Exemplo 1:**

Contagem regressiva de '2' até '-2'.

```bash
#!/bin/bash

source builtin.sh
range 2 -2 -1
```

**Saída:**
```
2
1
0
-1
-2
```

**Exemplo 2:**

Imprimindo somente os números pares de '1' à '10'.

```bash
#!/bin/bash

source builtin.sh
range 2 10 2
```

**Saída:**
```
2
4
6
8
10
```

## <a name="fnrange">func fnrange</a> ##
```
func fnrange  <[int]min> <[int]max> <[int]step> <[func]funcname> <[str]args> ...
```

Chama 'funcname' a cada iteração com 'step' intervalo, passando automaticamente o valor
atual do elemento como argumento posicional '$1' com 'N'args (opcional).


**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source array.sh

# Inicializa array
lista=()

# Elementos do array
array.append lista "item1"
array.append lista "item2"
array.append lista "item3"
array.append lista "item4"
array.append lista "item5"
array.append lista "item6"

# função 
del_intervalo()
{
    indice=$1
    elemento=$(array.item lista $indice)

    # Remove o elemento armazenado no índice recebido
    # no parâmetro posicional '$1' que é atualizado a
    # cada iteração do intervalo especificado no 'range'.
    echo "'$elemento' do índice '$indice'"
    array.remove lista "$elemento"
}

echo "Lista [antes]:"
array.list lista
echo

echo "Removendo..."
fnrange 1 6 2 del_intervalo

echo
echo "Lista [depois]:"
array.list lista
```
**Saída:**
```
Lista [antes]:
0|item1
1|item2
2|item3
3|item4
4|item5
5|item6

Removendo...
'item2' do índice '1'
'item4' do índice '3'
'item6' do índice '5'

Lista [depois]:
0|item1
2|item3
4|item5
```

## <a name="isobj">func isobj</a> ##
```
func isobj  <[var]name> => [bool]
```

Retorna 'true' se o objeto 'name' foi instanciado, caso contrário 'false'.

## <a name="sorted">func sorted</a> ##
```
func sorted  <[var]name> ... => [str]
```

Retorna uma lista iterável em ordem alfabética dos items em 'name'.
O objeto 'name' deve ser do tipo var, array ou map, podendo especificar mais de um objeto.

|Tipo|Descrição|
|-|-|
|var|As palavras contidas na expressão.|
|array|Os elementos.|
|map|As chaves.|

## <a name="fndef">func fndef</a> ##
```
func fndef  <[func]funcname> <[func]newname>
```

Cria uma nova referência 'newname' para a chamada de 'funcname'.
A nomenclatura original da função é mantida, podendo ser chamada diretamente.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source string.sh

texto='shell script é o poder. :D'

# Nova nomenclatura para 'string.toupper'.
fndef string.toupper up

# Chamando a nova função
up "$texto"
```
**Saída:**
```
SHELL SCRIPT É O PODER. :D
```

## <a name="enum">func enum</a> ##
```
func enum  <[str]iterable> => [str]
```

Retorna uma lista iterável enumerada.

## <a name="min">func min</a> ##
```
func min  <[var]name> ... => [object]
```

Retorna o número inteiro mínimo contido em 'name'.

Pode ser especificado uma ou mais variáveis do tipo var, array ou map.

## <a name="max">func max</a> ##
```
func max  <[var]name> ... => [object]
```

Retorna o número inteiro máximo contido em 'name'.

Pode ser especificado uma ou mais variáveis do tipo var, array ou map.

## <a name="list">func list</a> ##
```
func list <[var]list> <[var]source> ...
```

Cria uma lista indexada contendo os elementos de 'source'.

Pode ser especificado um ou mais objetos. 

Se o objeto for do tipo map, a chave é ignorada e somente o elemento é copiado.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source array.sh
source map.sh	

# map
declare -A so=()

map.add so unix "Linux"
map.add so nt "Windows"

# array
proc=()
array.append proc "Intel"
array.append proc "AMD"

# var
arch='i386/AMD64'

# Criando a lista com os elementos dos objetos
# declarados anteriormente.
list nova_lista so proc arch

# Listando…
array.items nova_lista
```
**Saída:**
```
Linux
Windows
Intel
AMD
i386/AMD64
```

## <a name="unique">func unique</a> ##
```
func unique  <[var]source> ... => [str]
```

Retorna uma lista iterável de elementos únicos contidos em 'source', emitindo apenas a primeira ocorrência de uma sequência repetida.

Pode ser especificado um ou mais objetos do tipo var, array ou map.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source array.sh

# var
distro='Debian Slackware CentOS RedHat'

# array
arr_dist=()
array.append arr_dist 'Ubuntu'
array.append arr_dist 'Debian'
array.append arr_dist 'Slackware'

# Listando..
unique distro arr_dist
```
**Saída:**
```
CentOS
Debian
RedHat
Slackware
Ubuntu
```

## <a name="reversed">func reversed</a> ##
```
func reversed  <[str]iterable> => [str]
```

Reverte os elementos contidos em 'iterable'.

## <a name="iter">func iter</a> ##
```
func iter  <[str]iterable> <[int]start> <[uint]count> => [str]
```

Retorna uma nova lista iterável contendo 'count' elementos de 'iterable' a partir da posição 'start'. 

Se 'count' for menor que '0' (zero), lê todos os elementos depois de 'start'. 

Obs: A lista inicia na posição '0' (zero).

**Exemplo:**

Considere o conteúdo do arquivo `cores.txt` a seguir:
```
1 - azul
2 - verde
3 - vermelho
4 - preto
5 - amarelo
6 - cinza
7 - branco
8 - laranja
```
**Código:**
```bash
#!/bin/bash

source builtin.sh

# Listando os três primeiros
iter "$(cat cores.txt)" 0 3
echo -------------

# Os três últimos.
iter "$(cat cores.txt)" -3 3
echo -------------

# Dois items apartir do anti penúltimo
iter "$(cat cores.txt)" -4 2
echo -------------

# O último
iter "$(cat cores.txt)" -1 1
```
**Saída:**
```
1 - azul
2 - verde
3 - vermelho
-------------
6 - cinza
7 - branco
8 - laranja
-------------
5 - amarelo
6 - cinza
-------------
8 - laranja
```
## <a name="fniter">func fniter</a> ##
```
func fniter  <[str]iterable> <[func]funcname> <[str]args> ... => [str]
```

Chama 'funcname' a cada iteração passando o elemento atual como argumento posicional '$1' seguido de N'args' (opcional).

## <a name="niter">func niter</a> ##
```
func niter  <[str]iterable> <[int]pos> => [str]
```
Retorna o item na posição 'pos' em 'iterable'. 

Utilize notação negativa para obter elementos na ordem reversa, considerando '-1' para o último

elemento, '-2' penúltimo, '-3' antipenúltimo e assim por diante.

## <a name="mod">func mod</a> ##
```
func mod  <[int]x> <[int]y> => [result|remainder]
```

Retorna o resultado e o resto da divisão de 'x' pelo divisor 'y'.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh

mod 10 3
```
**Saída:**
```
3|1
```
## <a name="count">func count</a> ##
```
func count  <[str]iterable> => [uint]
```
Retorna o total de elementos contidos em uma lista iterável.

## <a name="all">func all</a> ##
```
func all  <[str]iterable> <[str]condition> ... => [str]
```

Retorna os elementos de 'iterable' que satisfazem a todos os critérios condicionais estabelecidos em 'condition'. 

A cada iteração o elemento atual é validado por 'N' condition.

São suportados todos os operadores condicionais do comando 'if' 

**Exemplo 1:**

Listando somente os números maiores que '10' e menores que '20' em um determinado arquivo.

```bash
#!/bin/bash

source builtin.sh

all "$(< nums.txt)" '-gt 10' '-lt 20'
```
**Saida:**
```
11
12
13
14
15
16
17
18
19
```
**Exemplo 2:**

Lê uma lista de diretórios a partir do arquivo `dirs.txt` e verifica qual elemento é um path e arquivo válido e se possui permissão de escrita.

dirs.txt
```
/etc
/home
/etc/arquivo_invalido.txt
/home/usuario/.bashrc
```

```bash
#!/bin/bash

source builtin.sh

all "$(< dirs.txt)" '-e' '-f' '-w'
```
**Saída:**
```
/home/usuario/.bashrc
```

## <a name="any">func any</a> ##
```
func any  <[str]iterable> <[str]condition> ... => [str]
```

Retorna os elementos de 'iterable' que satisfazem a qualquer critério condicional estabelecido em 'condition'.

São suportados todos os operadores condicionais do comando 'if' 

## <a name="del">func del</a> ##
```
func del  <[var]varname> ...
```

Apaga da memória os objetos implementados.

## <a name="\_\_type\_\_">func \_\_type\_\_</a> ##
```
func __type__   <[var]name> => [str]
```

Retorna o tipo do objeto implementado.

## <a name="\_\_len\_\_">func \_\_len\_\_</a> ##
```
func __len__  <[var]name> => [str]|[uint]
```

Retorna o índice/chave e o comprimento do elemento armazenado.

## <a name="\_\_quote\_\_">func \_\_quote\_\_</a> ##
```
func __quote__  <[var]name> => [str]
```

Retorna o contéudo da variável escapando os caracteres especiais e não imprimíveis com '\'.

## <a name="\_\_typeval\_\_">func \_\_typeval\_\_</a> ##
```
func __typeval__  <[var]name> => [str]|[str]
```

Retorna o índice/chave e o tipo do dado armazenado na variável.

## <a name="\_\_isnum\_\_">func \_\_isnum\_\_</a> ##
```
func __isnum__  <[var]name> => [bool]
```

Retorna 'true' se o valor de 'name' é um número.

Se 'name' for um array, testa todos os elementos.

## <a name="\_\_isnull\_\_">func \_\_isnull\_\_</a> ##
```
func __isnull__  <[var]name> => [bool]
```

Retorna 'true' se 'name' for nula.

## <a name="\_\_in\_\_">func \_\_in\_\_</a> ##
```
func __in__  <[var]name>
```

Incrementa o valor de 'name'.

Se 'name' for um array incrementa todos os elementos.

## <a name="\_\_dec\_\_">func \_\_dec\_\_</a> ##
```
func __dec__  <[var]name>
```

Decrementa o valor de 'name'.

Se 'name' for um array decrementa todos os elementos.

## <a name="\_\_eq\_\_">func \_\_eq\_\_</a> ##
```
func __eq__  <[var]name> <[str]exp> => [bool]
```

Retorna 'true' se o valor de 'name' for igual a 'exp'. Caso contrário retorna 'false'.

Se 'name' for um array verifica todos os elementos.

## <a name="\_\_ne\_\_">func \_\_ne\_\_</a> ##
```
func __ne__  <[var]name> <[str]exp> => [bool]
```

Retorna 'true' se o valor de 'name' for diferente de 'exp'. Caso contrário retorna 'false'.

Se 'name' for um array verifica todos os elementos.

## <a name="\_\_gt\_\_">func \_\_gt\_\_</a> ##
```
func __gt__  <[var]name> <[str]exp> => [bool]
```

Retorna 'true' se o valor de 'name' for maior que 'exp'. Caso contrário retorna 'false'.

Se 'name' for um array verifica todos os elementos.

## <a name="\_\_ge\_\_">func \_\_ge\_\_</a> ##
```
func __ge__  <[var]name> <[str]exp> => [bool]
```

Retorna 'true' se o valor de 'name' for maior ou igual a 'exp'. Caso contrário retorna 'false'.

Se 'name' for um array verifica todos os elementos.

## <a name="\_\_lt\_\_">func \_\_lt\_\_</a> ##
```
func __lt__  <[var]name> <[str]exp> => [bool]
```

Retorna 'true' se o valor de 'name' for menor que 'exp'. Caso contrário retorna 'false'.

Se 'name' for um array verifica todos os elementos.

## <a name="\_\_le\_\_">func \_\_le\_\_</a> ##
```
func __le__  <[var]name> <[str]exp> => [bool]
```

Retorna 'true' se o valor de 'name' for menor ou igual a 'exp'. Caso contrário retorna 'false'.

Se 'name' for um array verifica todos os elementos.

## <a name="\_\_float\_\_">func \_\_float\_\_</a> ##
```
func __float__  <[var]name>
```

Converte o valor de 'name' para um inteiro de ponto flutuante (precisão).

Se 'name' for um array converte todos os elementos.

## <a name="\_\_upper\_\_">func \_\_upper\_\_</a> ##
```
func __upper__  <[var]name>
```

Converte a sequência de caracteres armazenados em 'name' para maiúsculo.

Se 'name' for um array converte todos os elementos.

## <a name="\_\_lower\_\_">func \_\_lower\_\_</a> ##
```
func __lower__  <[var]name>
```

Converte a sequência de caracteres armazenados em 'name' para minúsculo.

Se 'name' for um array converte todos os elementos.

## <a name="\_\_swapcase\_\_">func \_\_swapcase\_\_</a> ##
```
func __swapcase__  <[var]name>
```

Inverte a formatação dos caracteres armazenados em 'name' para  maiúsculo e vice-versa.

Se 'name' for um array inverte todos os elementos.

## <a name="\_\_rev\_\_">func \_\_rev\_\_</a> ##
```
func __rev__  <[var]name>
```

Inverte a ordem dos caracteres armazenados em 'name'.

Se 'name' for um array inverte todos os elementos.

## <a name="\_\_repl\_\_">func \_\_repl\_\_</a> ##
```
func __repl__  <[var]name> <[str]old> <[str]new>
```

Substitui todas as ocorrências de 'old' por 'new' em 'name'.

Se 'name' for um array substitui todos os elementos com a ocorrência.

## <a name="\_\_rm\_\_">func \_\_rm\_\_</a> ##
```
func __rm__  <[var]name> <[str]exp>
```

Remove todas as ocorrências de 'exp' em 'name'.

Se 'name' for um array remove a ocorrẽncia em todos os elementos.

## <a name="\_\_insert\_\_">func \_\_insert\_\_</a> ##
```
func __insert__  <[var]name> <[str]prefix>
```

Insere 'prefix' em 'name'.

Se 'name' for um array, insere em todos os elementos.

## <a name="\_\_append\_\_">func \_\_append\_\_</a> ##
```
func __append__  <[var]name> <[str]suffix>
```

Anexa 'suffix' em 'name'.

Se 'name' for um array, anexa em todos os elementos.

## <a name="\_\_fnmap\_\_">func \_\_fnmap\_\_</a> ##
```
func __fnmap__  <[var]name> <[func]funcname> <[str]args> ...
```

Chama 'funcname'a cada iteração de caracteres ou elementos armazenados em 'name', passando

automaticamente como parâmetro posicional '$1' o item atual com 'N'args (opcional) e salva

em 'name' o retorno de 'funcname'.


## <a name="\_\_iter\_\_">func \_\_iter\_\_</a> ##
```
func __iter__  <[var]name> => [str]
```

Retorna uma lista iterável contendo os elementos armazenados em 'name'. O retorno da função

depende do tipo da variável.

|Tipo|Retorno|
|-|-|
|var|Retorna um caractere por linha.|
|array e map|Retorna um elemento por linha.|

## <a name="\_\_typeof\_\_">func \_\_typeof\_\_</a> ##
```
func __typeof__  <[var]varname> => [str]
```
Retorna o tipo do objeto implementado.

## <a name="\_\_sizeof\_\_">func \_\_sizeof\_\_</a> ##
```
func __sizeof__  <[var]varname> => [str]
```
Retorna o tamanho do objeto implementado.

## <a name="\_\_imp\_\_">func \_\_imp\_\_</a> ##
```
func __imp__  <[var]varname> => [str]
```
Retorna os métodos de implementação do objeto.

## <a name="\_\_del\_\_">func \_\_del\_\_</a> ##
```
func __del__  <[var]varname> ... => [bool]
```
Apaga da memória os objetos implementados.

## <a name="\_\_attr\_\_">func \_\_attr\_\_</a> ##
```
func __attr__  <[var]varname> => [str]
```
Retorna o atributo do objeto implementado.

## func \_\_isval\_\_
```
func __isval__ <[var]varname> <[flag]type> => [bool]
```
Retorna 'true' se o valor de 'varname' atende aos critérios de 'type', caso contrário 'false'.

Se 'varname' for um array, retorna 'true' somente se todos os elementos satisfazem o tipo estabelecido.

Flags suportadas: `uint, int, float, char, str, bool, zone, bin, hex, oct, size, 12h, 24, date, url, email, ipv4, ipv6 e mac`

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh

# Implementa o tipo 'var_t'.
var data1 data2 var_t

data1='10/02/1982'
data2='40/13/1999'    # /* INCORRETA */

# Verificando as datas.
data1.__isval__ date && echo 'OK' || echo 'ERRO'
data2.__isval__ date && echo 'OK' || echo 'ERRO'
```
**Saída:**
```
Ok
ERRO
```
## func \_\_repr\_\_
```
func __repr__ <[var]varname> => [str]
```

Retorna a representação da variável ou objeto implementado.

```
Tipo                   Retorno

var                    nome|tipo|valor
array                  nome|tipo|indice|valor
map                    nome|tipo|chave|valor
struct                 nome|tipo|membro1:valor|membro2:valor ...
func                   nome|tipo|método1|método2 ...
```

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source filepath.sh

var st stat_t
var path path_t

# Inicializa  a estrutura 'st' com as informações do arquivo.
filepath.stat '/etc/group' st

# var
var1='shell script'

# array
declare -a elem=(item1 item2 item3)

# map
declare -A hash=([unix]='Linux' [win]='Ruindows')

# Representações
__repr__ var1
__repr__ elem
__repr__ hash
__repr__ st
__repr__ path
```
**Saída:**
```
var1|var|shell script
elem|array|0|item1
elem|array|1|item2
elem|array|2|item3
hash|map|win|Ruindows
hash|map|unix|Linux
st|stat_t|dev:2082|inode:3541662|mode:81a4|nlink:1|uid:0|gid:0|size:1035|blksize:4096|blkcnt:512|atime:1519838221|mtime:1516464229|ctime:1516464229
path|func|ext|basename|dirname|relpath|split|splitlist|slash|ismatch|match|exists|listdir|scandir|fnscandir|fnlistdir|copy|access|stat|__del__|__typeof__|__sizeof__|__imp__|__attr__|__repr__
```