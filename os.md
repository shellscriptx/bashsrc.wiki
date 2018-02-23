### Biblioteca: [os.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/os.sh)
***
### Descrição:

Implementa funções para operações no sistema operacional.

***
|Tipo|
|-|
|file_t|
***
|Variável|Valor|
|-|-|
|STDIN|/dev/stdin|
|STDOUT|/dev/stdout|
|STDERR|/dev/stderr|
|O_RDONLY|0|
|O_WRONLY|1|
|O_RDWR|2|
|SEEK_SET|0|
|SEEK_CUR|1|
|SEEK_END|2|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[os.chdir](https://github.com/shellscriptx/bashsrc/wiki/os#os.chdir)|-|-|
|[os.chmod](https://github.com/shellscriptx/bashsrc/wiki/os#os.chmod)|-|-|
|[os.stackdir](https://github.com/shellscriptx/bashsrc/wiki/os#os.stackdir)|-|-|
|[os.exists](https://github.com/shellscriptx/bashsrc/wiki/os#os.exists)|-|-|
|[os.environ](https://github.com/shellscriptx/bashsrc/wiki/os#os.environ)|-|-|
|[os.getenv](https://github.com/shellscriptx/bashsrc/wiki/os#os.getenv)|-|-|
|[os.setenv](https://github.com/shellscriptx/bashsrc/wiki/os#os.setenv)|-|-|
|[os.geteuid](https://github.com/shellscriptx/bashsrc/wiki/os#os.geteuid)|-|-|
|[os.argv](https://github.com/shellscriptx/bashsrc/wiki/os#os.argv)|-|-|
|[os.argc](https://github.com/shellscriptx/bashsrc/wiki/os#os.argc)|-|-|
|[os.getgid](https://github.com/shellscriptx/bashsrc/wiki/os#os.getgid)|-|-|
|[os.getgroups](https://github.com/shellscriptx/bashsrc/wiki/os#os.getgroups)|-|-|
|[os.getpid](https://github.com/shellscriptx/bashsrc/wiki/os#os.getpid)|-|-|
|[os.getppid](https://github.com/shellscriptx/bashsrc/wiki/os#os.getppid)|-|-|
|[os.getwd](https://github.com/shellscriptx/bashsrc/wiki/os#os.getwd)|-|-|
|[os.hostname](https://github.com/shellscriptx/bashsrc/wiki/os#os.hostname)|-|-|
|[os.chatime](https://github.com/shellscriptx/bashsrc/wiki/os#os.chatime)|-|-|
|[os.chmtime](https://github.com/shellscriptx/bashsrc/wiki/os#os.chmtime)|-|-|
|[os.chtime](https://github.com/shellscriptx/bashsrc/wiki/os#os.chtime)|-|-|
|[os.mkdir](https://github.com/shellscriptx/bashsrc/wiki/os#os.mkdir)|-|-|
|[os.remove](https://github.com/shellscriptx/bashsrc/wiki/os#os.remove)|-|-|
|[os.rename](https://github.com/shellscriptx/bashsrc/wiki/os#os.rename)|-|-|
|[os.tempfile](https://github.com/shellscriptx/bashsrc/wiki/os#os.tempfile)|-|-|
|[os.create](https://github.com/shellscriptx/bashsrc/wiki/os#os.create)|-|-|
|[os.stat](https://github.com/shellscriptx/bashsrc/wiki/os#os.stat)|-|-|
|[os.open](https://github.com/shellscriptx/bashsrc/wiki/os#os.open)|-|-|
|[os.file.isatty](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.isatty)|file_t|S.isatty|
|[os.file.writable](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.writable)|file_t|S.writable|
|[os.file.readable](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.readable)|file_t|S.readable|
|[os.file.size](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.size)|file_t|S.size|
|[os.file.name](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.name)|file_t|S.name|
|[os.file.mode](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.mode)|file_t|S.mode|
|[os.file.stat](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.stat)|file_t|S.stat|
|[os.file.fd](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.fd)|file_t|S.fd|
|[os.file.readlines](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.readlines)|file_t|S.readlines|
|[os.file.readline](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.readline)|file_t|S.readline|
|[os.file.read](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.read)|file_t|S.read|
|[os.file.writeline](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.writeline)|file_t|S.writeline|
|[os.file.write](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.write)|file_t|S.write|
|[os.file.close](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.close)|file_t|S.close|
|[os.file.tell](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.tell)|file_t|S.tell|
|[os.file.rewind](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.rewind)|file_t|S.rewind|
|[os.file.seek](https://github.com/shellscriptx/bashsrc/wiki/os#os.file.seek)|file_t|S.seek|
> 'S' é o identificador da variável implementada.
***
### <a name="os.chdir">func os.chdir</a> ###
```
func os.chdir <[str]dir> => [bool]
```

Altera o diretório atual para 'dir'. Retorna 'true' para sucesso, caso contrário 'false'.


### <a name="os.chmod">func os.chmod</a> ###
```
func os.chmod <[path]pathname> <[uint]mode> => [bool]
```

Define a permissão 'mode' para o arquivo ou diretório especificado em 'pathname'.


### <a name="os.stackdir">func os.stackdir</a> ###
```
func os.stackdir <[var]stack> <[str]dir>
```

Anexa em 'stack' o diretório especificado


### <a name="os.exists">func os.exists</a> ###
```
func os.exists <[str]filepath> => [bool]
```

Verifica se o arquivo ou diretório em 'filepath' existe. Retorna 'true' se existe, caso contrário 'false'


### <a name="os.environ">func os.environ</a> ###
```
func os.environ => [str]
```

Retorna uma lista iterável de variáveis de ambiente.


### <a name="os.getenv">func os.getenv</a> ###
```
func os.getenv <[var]varname> => [str]
```

Retorna uma string que representa o valor armazenado em 'varname'.


### <a name="os.setenv">func os.setenv</a> ###
```
func os.setenv <[var]varname> <[str]value>
```

Define o valor da variável de ambiente com 'varname' e 'value' especificado.

### <a name="os.geteuid">func os.geteuid</a> ###
```
func os.geteuid => [uint]
```

Retorna o id efetivo do usuário atual.

### <a name="os.argv">func os.argv</a> ###
```
func os.argv => [str]
```

Retorna os argumentos de linha de comando iniciando com o nome do programa principal.

### <a name="os.argc">func os.argc</a> ###
```
func os.argc => [uint]
```

Retorna o total de argumentos de linha de comando. O programa principal é considerado como um argumento.

### <a name="os.getgid">func os.getgid</a> ###
```
func os.getgid => [uint]
```

Retorna o id do grupo principal do usuário atual.

### <a name="os.getgroups">func os.getgroups</a> ###
```
func os.getgroups => [uint]
```

Retorna os ids dos grupos do usuário atual.


### <a name="os.getpid">func os.getpid</a> ###
```
func os.getpid => [uint]
```

Retorna o pid do processo principal.

### <a name="os.getppid">func os.getppid</a> ###
```
func os.getppid => [uint]
```

Retorna o pid do processo pai.


### <a name="os.getwd">func os.getwd</a> ###
```
func os.getwd => [str]
```

Retorna o nome do caminho que corresponde ao diretório atual.


### <a name="os.hostname">func os.hostname</a> ###
```
func os.hostname => [str]
```

Retorna o nome da máquina.

### <a name="os.chatime">func os.chatime</a> ###
```
func os.chatime <[time_t]struct> <[path]pathname> => [bool]
```

Altera o tempo de acesso do arquivo ou diretório especificado em 'pathname' pelo tempo na estrutura 'time'. Se o valor de um membro da estrutura for omitido, assume como padrão a data do sistema.

### <a name="os.chmtime">func os.chmtime</a> ###
```
func os.chmtime <[time_t]struct> <[path]pathname> => [bool]
```

Altera o tempo de modificação do arquivo ou diretório especificado em 'pathname' pelo tempo na estrutura 'time'. Se o valor de um membro da estrutura for omitido, assume como padrão a data do sistema.

### <a name="os.chtime">func os.chtime</a> ###
```
func os.chtime <[time_t]struct> <[path]pathname> => [bool]
```

Altera o tempo de modificação e acesso do arquivo ou diretório especificado em 'pathname' pelo tempo na estrutura 'time'. Se o valor de um membro da estrutura for omitido, assume como padrão a data do sistema.


### <a name="os.mkdir">func os.mkdir</a> ###
```
func os.mkdir <[str]dirname> <[uint]mode> => [bool]
```

Cria diretório 'dirname' com permissões especificadas em 'mode'. É possível criar subdiretórios não existes informando o caminho completo. 

Retorna 'true' em caso de sucesso, caso contrário 'false.'

### <a name="os.remove">func os.remove</a> ###
```
func os.remove <[path]pathname> => [bool]
```

Remove arquivo ou diretório especificado em 'pathname'.

Retorna 'true' para sucesso, caso contrário 'false'.


### <a name="os.rename">func os.rename</a> ###
```
func os.rename <[path]pathname> <[str]newname> => [bool]
```

Renomeia o arquivo ou diretório representado em 'pathname' por 'newname'.

Retorna 'true' para sucesso, caso contrário 'false'.

### <a name="os.tempfile">func os.tempfile</a> ###
```
func os.tempfile <[str]prefix> => [str]
```

Gera nomenclatura de um arquivo temporário contendo o prefixo especificado.


### <a name="os.create">func os.create</a> ###
```
func os.create <[str]filename> => [bool]
```

Cria arquivo 'filename' com permissão 0664. Sobrescreve arquivo caso ele já exista. 

Em caso de sucesso retorna 'true', caso contrário 'false'.


### <a name="os.stat">func os.stat</a> ###
```
func os.stat <[path]path> => [str]
```

Lê as informações de status do arquivo ou diretório.

As informações retornadas são separadas pelo delimitador '|' PIPE, respeitando a ordem estabelecida abaixo:

```
%A|%a|%G|%U|%g|%u|%s|%y|%Y|$?

%A - Permissões de acesso (leitura humana)
%a - Permissões de acesso em octal
%G - Nome do grupo dono
%U - Nome do usuário dono
%g - ID do grupo dono
%u - ID do usuário dono
%s - Tamanho total em bytes
%y - Data da última modificação (leitura humana)
%Y - Data da última modificação em segundos
$? - Se é um diretório. (0=Sim ou 1=Não)
```

### <a name="os.open">func os.open</a> ###
```
func os.open <[file_t]var> <[str]filename> <[uint]flag> => [bool]
```

Abre o arquivo especificado em 'filename' associando um descritor válido para modo de acesso determinado em 'flag'. Se o arquivo for aberto com sucesso retorna true e salva em 'fd' o descritor, caso contrário uma mensagem de erro é retornada. O descritor é utilizado em chamadas de leitura e escrita no fluxo. 

A chamada 'os.open' cria 'filename' caso ele não exista. Se a flag 'O_WRONLY' for utilizada, anexa os dados ao final do arquivo.

```
Flags:

O_RDONLY - 0 Somente leitura
O_WRONLY - 1 Somente gravação
O_RDWR   - 2 Leitura e gravação
```

**Exemplo:**
```
#!/bin/bash

source o.sh

var arq file_t

# Abrindo arquivo para leitura
os.open arq '/etc/group' $O_RDONLY

# Lendo uma única linha do arquivo.
arq.readline

# Fecha o arquivo
arq.close
```
**Saída:**
```
root:x:0:
```

### <a name="os.file.isatty">func os.file.isatty</a> ###
```
func os.file.isatty <[file_t]file> => [bool]
```

Retorna 'true' se há um arquivo aberto associado ao descritor 'file_t'. Caso contrário retorna 'false'.

### <a name="os.file.writable">func os.file.writable</a> ###
```
func os.file.writable <[file_t]file> => [bool]
```

Retorna 'true' se é um descritor de escrita. Caso contrário 'false'.

### <a name="os.file.readable">func os.file.readable</a> ###
```
func os.file.readable <[file_t]file> => [bool]
```

Retorna 'true' se é um descritor de leitura. Caso contrário 'false'.


### <a name="os.file.size">func os.file.size</a> ###
```
func os.file.size <[file_t]file> => [uint]
```

Retorna o comprimento em bytes do arquivo associado a 'file'.

### <a name="os.file.name">func os.file.name</a> ###
```
func os.file.name <[file_t]file> => [str]
```

Retorna o nome completo do arquivo associado a 'file'.


### <a name="os.file.mode">func os.file.mode</a> ###
```
func os.file.mode <[file_t]file> => [uint]
```

Retorna um inteiro positivo indicando o modo de acesso.
```
0 - somente leitura
1 - somente gravação
2 - gravação e leitura
```

### <a name="os.file.stat">func os.file.stat</a> ###
```
func os.file.stat <[file_t]file> => [str]
```

Lê as informações de status do arquivo ou diretório.

As informações retornadas são separadas pelo delimitador '|' PIPE, respeitando a ordem estabelecida abaixo:

```
%A|%a|%G|%U|%g|%u|%s|%y|%Y|$?

%A - Permissões de acesso (leitura humana)
%a - Permissões de acesso em octal
%G - Nome do grupo dono
%U - Nome do usuário dono
%g - ID do grupo dono
%u - ID do usuário dono
%s - Tamanho total em bytes
%y - Data da última modificação (leitura humana)
%Y - Data da última modificação em segundos
$? - Se é um diretório. (0=Sim ou 1=Não)
```

### <a name="os.file.fd">func os.file.fd</a> ###
```
func os.file.fd <[file_t]file> => [uint]
```

Retorna um inteiro sem sinal indicando o número do descritor associado.

### <a name="os.file.readlines">func os.file.readlines</a> ###
```
func os.file.readlines <[file_t]file> => [str]
```

Lê todas as linhas contidas no arquivo apontado por 'file'.


### <a name="os.file.readline">func os.file.readline</a> ###
```
func os.file.readline <[file_t]file> => [str]
```

Lê uma única linha do arquivo e seta o fluxo no inicio da próxima linha.

**Exemplo:**

```
#!/bin/bash

source o.sh

var arq file_t

os.open arq '/etc/group' $O_RDONLY

# Lendo uma linha por vez
arq.readline
arq.readline

# Fechando arquivo
arq.close
```
**Saída:**
```
root:x:0:
daemon:x:1:
```

### <a name="os.file.read">func os.file.read</a> ###
```
func os.file.read <[file_t]file> <[uint]bytes> => [str]
```

Lê N'bytes' a partir da posição atual do fluxo.

**Exemplo:**
```
#!/bin/bash

source o.sh

var arq file_t

os.open arq '/etc/group' $O_RDONLY

# Lendo os primeiros 4 bytes.
arq.read 4

# Fechando
arq.close
```
**Saída:**
```
root
```

### <a name="os.file.writeline">func os.file.writeline</a> ###
```
func os.file.writeline <[file_t]file> <[str]exp> => [bool]
```

Grava em 'fd' o conteúdo de 'exp'. Retorna 'true' se for gravado com sucesso, caso contrário uma mensagem de erro é retornada.

### <a name="os.file.write">func os.file.write</a> ###
```
func os.file.write <[file_t]file> <[str]exp> <[uint]bytes> => [bool]
```

Grava no arquivo os primeiros N'bytes' de 'exp'. Retorna 'true' para êxito, caso contrário uma mensagem de erro é retornada.

**Exemplo:**
```
#!/bin/bash

source os.sh
var arq file_t

# Abrindo arquivo para escrita.
os.open arq 'test.txt' $O_WRONLY

texto='Seja Livre !! Use Linux'

# Gravando os primeiros 13 bytes.
arq.write "$texto" 13
arq.close
```
**Saída:**
```
$ cat test.txt
Seja Livre !!
```

### <a name="os.file.close">func os.file.close</a> ###
```
func os.file.close <[file_t]file> => [bool]
```

Fecha a conexão com 'file'.

### <a name="os.file.tell">func os.file.tell</a> ###
```
func os.file.tell <[file_t]file> => [uint]
```

Retorna a posição atual do fluxo apontado por 'file'.

### <a name="os.file.rewind">func os.file.rewind</a> ###
```
func os.file.rewind <[file_t]file> => [bool]
```

Seta a posição do fluxo para o inicio do arquivo apontado por 'file'.
Retorna 'true' para sucesso, caso contrário 'false' e uma mensagem de erro é retornada.

### <a name="os.file.seek">func os.file.seek</a> ###
```
func os.file.seek <[file_t]file> <[uint]offset> <[uint]whence> => [bool]
```

Seta a posição do arquivo de fluxo apontado por 'file'. A nova posição medida em bytes é obitida pelo acréscimo de 'offset' bytes à posição especificada por 'whence'.

Retorna 'true' para sucesso, caso contrário uma mensagem de erro é retornada.


**whence:**
```
SEEK_SET - Inicio do arquivo
SEEK_CUR - Posição atual do fluxo
SEEK_END - Fim do arquivo
```

**Exemplo:**

Considere o arquivo abaixo com o seguinte conteúdo.

```
$ cat frase.txt
Existem duas maneiras de construir um projeto de software. Uma é fazê-lo tão simples que obviamente não há falhas. A outra é fazê-lo tão complicado que não existem falhas óbvias.
```
**Código:**
```
#!/bin/bash

source os.sh

var arq file_t

# Abrindo arquivo para leitura
os.open arq 'frase.txt' $O_RDONLY

# Definindo o fluxo na posição do byte '59' relativo ao inicio do arquivo.
arq.seek 59 $SEEK_SET

# Lendo todas as linhas a partir da posição atual do fluxo.
arq.readlines
arq.close
```
**Saída:**
```
Uma é fazê-lo tão simples que obviamente não há falhas. A outra é fazê-lo tão complicado que não existem falhas óbvias.
```