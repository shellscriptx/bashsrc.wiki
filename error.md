### Biblioteca: [error.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/error.sh)
***
### Descrição:

Implementa funções para manipulação de ocorrências de erro.

***
### Funções/Tipos:

|Tipo|
|-|
|[error_t](https://github.com/shellscriptx/bashsrc/wiki/error/_edit#struct-error_t)|

|Função|Tipo|Implementa 'S' com os métodos|
|-|-|-|
|[error.resume](https://github.com/shellscriptx/bashsrc/wiki/error#error.resume)|-|-|
|[error.strerror](https://github.com/shellscriptx/bashsrc/wiki/error#error.strerror)|-|-|
|[error.warn](https://github.com/shellscriptx/bashsrc/wiki/error#error.warn)|-|-|
|[error.format](https://github.com/shellscriptx/bashsrc/wiki/error#error.format)|-|-|
|[error.errort](https://github.com/shellscriptx/bashsrc/wiki/error#error.errort)|-|-|
|[error.errortf](https://github.com/shellscriptx/bashsrc/wiki/error#error.errortf)|-|-|
|[error.trace](https://github.com/shellscriptx/bashsrc/wiki/error#error.trace)|-|-|
|[error.code](https://github.com/shellscriptx/bashsrc/wiki/error#error.code)|-|-|
|[error.stack](https://github.com/shellscriptx/bashsrc/wiki/error#error.stack)|-|-|
|[error.arg](https://github.com/shellscriptx/bashsrc/wiki/error#error.arg)|-|-|
|[error.type](https://github.com/shellscriptx/bashsrc/wiki/error#error.type)|-|-|
|[error.value](https://github.com/shellscriptx/bashsrc/wiki/error#error.value)|-|-|
|[error.msg](https://github.com/shellscriptx/bashsrc/wiki/error#error.msg)|-|-|
|[error.func](https://github.com/shellscriptx/bashsrc/wiki/error#error.func)|-|-|
|[error.line](https://github.com/shellscriptx/bashsrc/wiki/error#error.line)|-|-|
|[error.args](https://github.com/shellscriptx/bashsrc/wiki/error#error.args)|-|-|
> 'S' é o identificador da variável implementada.
***
### <a name="error\_t">struct error_t</a> ###

|Membro|Tipo|Descrição|
|-|-|-|
|code|uint|Código do erro.|
|line|uint|Número da linha.|
|func|str|Nome da função que disparou o erro.|
|error|str|Mensagem de erro.|

### <a name="error.resume">func error.resume</a> ###
```
func error.resume <[bool]option>
```

Habilita/Desabilita a rotina para tratamento de erro em tempo de execução.

|Option|Descrição|
|-|-|
|false|Se ocorrer um erro, uma mensagem é exibida contendo as informações da pilha de rastreamento e a execução do script é interrompida (padrão).|
|true|Nâo interrompe a execução em caso de erro.|

**Exemplo:**
``` 
#!/bin/bash

source os.sh

var arq file_t

# Desabilitando o tratamento de erro
error.resume true

# Tentando ler um arquivo que não existe.
os.open arq '/home/usuario/arquivo_nao_existe.txt' $O_RDONLY

# Testa o status do erro 
if [ $(error.code) -ne 0 ]]; then
echo 'Ops !! Aconteceu algo !!'
echo "Encontrei o erro -> $(error.msg)"
echo "Aconteceu aqui -> $(error.func)"
fi

Restaurando o tratamento de erro
error.resume false
```

**Saida:**
```
Ops !! Aconteceu algo !!
Encontrei o erro -> erro ao criar o descritor '3'
Aconteceu aqui -> os.open
``` 

### <a name="error.strerror">func error.strerror</a> ###
```
func error.strerror <[uint]code> <[str]error> => [str]
```

Exibe a mensagem de erro em um formato de string curta
com 'code' status.


### <a name="error.warn">func error.warn</a> ###
```
func error.warn <[uint]code> [str]error> => [str]
```

Exibe a mensagem de erro no formato de string curta
com 'code' status, aplicando a paleta de cor vermelha.


### <a name="error.format">func error.format</a> ###
```
func error.format <[uint]code> <[str]error> <[str]exp> ... => [str]
```

Retorna uma mensagem de erro com 'code' status, substituindo os códigos
de formato por 'exp' (se presente).


### <a name="error.errort">func error.errort</a> ###
```
func error.errort <[error_t]struct> => [str]
```

Retorna a mensagem de erro definida em 'struct'.

### <a name="error.errortf">func error.errortf</a> ###
```
func error.errortf <[error_t]struct> <[str]exp> ... => [str]
```

Retorna a mensagem de erro definida em 'struct', substituindo
os códigos de formato por 'exp' (se presente).


### <a name="error.trace">func error.trace</a> ###
```
func error.trace <[flag]format> <[str]argname> <[str]argtype> <[str]value> <[str]error> <[str]args> ... => [str]
```

Imprime uma mensagem de erro detalhada no padrão 'format' com os argumentos especificados e a pilha de rastreamento da ocorrência.

|Flag|Descrição|
|-|-|
|def|Formato padrão|
|st|Estrutura|
|imp|Implementação de tipos|
|src|Sources|
|exa|Excesso de argumentos|
|deps|Dependências|

### <a name="error.code">func error.code</a> ###
```
func error.code => [uint]
```

Retorna o código do erro.

### <a name="error.stack">func error.stack</a> ###
```
func error.stack => [str]
```

Retorna a pilha de rastreamento.

### <a name="error.arg">func error.arg</a> ###
```
func error.arg => [str]
```

Retorna o argumento.

### <a name="error.type">func error.type</a> ###
```
func error.type => [str]
```

Retorna o tipo do argumento.

### <a name="error.value">func error.value</a> ###
```
func error.value => [str]
```

Retorna o valor do argumento.

### <a name="error.msg">func error.msg</a> ###
```
func error.msg => [str]
```

Retorna a mensagem de erro.

### <a name="error.func">func error.func</a> ###
```
func error.func => [str]
```

Retorna a função que disparou o erro.

### <a name="error.line">func error.line</a> ###
```
func error.line => [uint]
```

Retorna o número da linha.

### <a name="error.args">func error.args</a> ###
```
func error.args => [str]
```

Retorna a lista de argumentos.
