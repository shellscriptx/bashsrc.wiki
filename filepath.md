### Biblioteca: [filepath.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/filepath.sh)
***
### Descrição:
Implementa rotinas para manipulação de diretórios e arquivos do sistema.
***
|Tipos|
|-|
|path_t|
|fileinfo_t|
|[stat_t](https://github.com/shellscriptx/bashsrc/wiki/filepath#struct-stat_t)|
***
|Variável|Valor|
|-|-|
|F_OK|0|
|X_OK|1|
|W_OK|2|
|R_OK|4|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[filepath.ext](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.ext)|path_t|S.ext|
|[filepath.basename](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.basename)|path_t|S.basename|
|[filepath.dirname](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.dirname)|path_t|S.dirname|
|[filepath.relpath](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.relpath)|path_t|S.relpath|
|[filepath.split](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.split)|path_t|S.split|
|[filepath.splitlist](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.splitlist)|path_t|S.splitlist|
|[filepath.slash](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.slash)|path_t|S.slash|
|[filepath.join](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.join)|path_t|S.join|
|[filepath.ismatch](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.ismatch)|path_t|S.ismatch|
|[filepath.match](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.match)|path_t|S.match|
|[filepath.exists](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.exists)|path_t|S.exists|
|[filepath.glob](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.glob)|path_t|S.glob|
|[filepath.fnglob](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fnglob)|path_t|S.fnglob|
|[filepath.listdir](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.listdir)|path_t|S.listdir|
|[filepath.scandir](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.scandir)|path_t|S.scandir|
|[filepath.fnscandir](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fnscandir)|path_t|S.fnscandir|
|[filepath.fnlistdir](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fnlistdir)|path_t|S.fnlistdir|
|[filepath.copy](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.copy)|path_t|S.copy|
|[filepath.diff](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.diff)|path_t|S.diff|
|[filepath.equal](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.equal)|path_t|S.equal|
|[filepath.stat](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.stat)|path_t|S.stat|
|[filepath.access](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.access)|path_t|S.access|
|[filepath.fileinfo.name](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.name)|fileinfo_t|S.name|
|[filepath.fileinfo.size](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.size)|fileinfo_t|S.size|
|[filepath.fileinfo.mode](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.mode)|fileinfo_t|S.mode|
|[filepath.fileinfo.modtime](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.modtime)|fileinfo_t|S.modtime|
|[filepath.fileinfo.modstime](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.modstime)|fileinfo_t|S.modstime|
|[filepath.fileinfo.isdir](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.isdir)|fileinfo_t|S.isdir|
|[filepath.fileinfo.perm](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.perm)|fileinfo_t|S.perm|
|[filepath.fileinfo.ext](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.ext)|fileinfo_t|S.ext|
|[filepath.fileinfo.type](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.type)|fileinfo_t|S.type|
|[filepath.fileinfo.inode](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.inode)|fileinfo_t|S.inode|
|[filepath.fileinfo.path](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.path)|fileinfo_t|S.path|
|[filepath.fileinfo.gid](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.gid)|fileinfo_t|S.gid|
|[filepath.fileinfo.group](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.group)|fileinfo_t|S.group|
|[filepath.fileinfo.uid](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.uid)|fileinfo_t|S.uid|
|[filepath.fileinfo.user](https://github.com/shellscriptx/bashsrc/wiki/filepath#filepath.fileinfo.user)|fileinfo_t|S.user|
***
### struct stat_t
|Membro|Tipo|
|-|-|
|dev|uint|
|inode|uint|
|mode|hex|
|nlink|uint|
|uid|uint|
|gid|uint|
|size|uint|
|blksize|uint|
|blkcnt|uint|
|atime|uint|
|mtime|uint|
|ctime|uint|
***
### <a name="filepath.ext">func filepath.ext</a> ###
```
func filepath.ext <[str]path> => [str]
```

Retorna a extensão do arquivo contido em 'path'.


### <a name="filepath.basename">func filepath.basename</a> ###
```
func filepath.basename <[str]path> => [str]
```

Retorna o nome do arquivo removendo os componentes de diretório.


### <a name="filepath.dirname">func filepath.dirname</a> ###
```
func filepath.dirname <[str]path> => [str]
```

Retorna o componente de diretório de um nome de caminho.


### <a name="filepath.relpath">func filepath.relpath</a> ###
```
func filepath.relpath <[str]path> => [str]
```

Retorna o caminho relativo de 'path'.


### <a name="filepath.split">func filepath.split</a> ###
```
func filepath.split <[str]path> => [str]
```

Divide os componentes do caminho em 'path' retornando uma string delimitada por '|' PIPE no formato: 

dirname|filename


### <a name="filepath.splitlist">func filepath.splitlist</a> ###
```
func filepath.splitlist <[str]path> => [str]
```

Retorna uma lista iterável contendo os componentes do caminho no formato:

dirname

filename


### <a name="filepath.slash">func filepath.slash</a> ###
```
func filepath.slash <[str]path> => [str]
```

Retorna uma lita iterável removendo o separador de diretório '/'.


### <a name="filepath.join">func filepath.join</a> ###
```
func filepath.join <[str]elem> ... => [str]
```

Junta N'elem' em um único caminho.


### <a name="filepath.ismatch">func filepath.ismatch</a> ###
```
func filepath.ismatch <[path]path> <[str]pattern> => [bool]
```

Retorna 'true' se o caminho corresponde com o padrão em 'pattern', caso contrário 'false'.

Pattern pode ser uma expressão regular.

**Exemplo:**
```bash
#!/bin/bash

source filepath.sh

# Declara e implementa 'file' com o tipo 'filepath'.
var file path_t

# Lendo os arquivos do diretório '/etc'.
while read file; do
# Exibindo somente os arquivos com a extensão '.conf'
    file.ismatch '.conf$' && file.basename
done < <(filepath.listdir '/etc')
```
**Saida:**
```
adduser.conf
apg.conf
appstream.conf
brltty.conf
ca-certificates.conf
dconf
debconf.conf
deluser.conf
fuse.conf
fwupd.conf
...
```

### <a name="filepath.match">func filepath.match</a> ###
```
func filepath.match <[path]path> <[str]pattern> => [str]
```

Retorna o padrão casado em 'path'. A sequência em 'pattern' pode ser uma expressão regular.


### <a name="filepath.exists">func filepath.exists</a> ###
```
func filepath.exists <[str]path> => [bool]
```

Retorna 'true' se o caminho em 'path' existe, caso contrário 'false'.

### <a name="filepath.fnglob">func filepath.fnglob</a>
```
func filepath.fnglob <[str]pattern> <[func]funcname> <[str]args> ...
```

Chama 'funcname' a cada iteração, passando o padrão casado como argumento posicional '$1'.

### <a name="filepath.glob">func filepath.glob</a> ###
```
func filepath.glob <[str]pattern> => [str]
```

Retorna uma lista iterável contendo os nomes de todos os arquivos casados com 'pattern'.

### <a name="filepath.listdir">func filepath.listdir</a> ###
```
func filepath.listdir <[dir]dir> => [str]
```

Retorna uma lista iterável com o caminho completo de todos os arquivos em 'path'.


### <a name="filepath.scandir">func filepath.scandir</a> ###
```
func filepath.scandir <[dir]dir> => [str]
```

Retorna uma lista iterável com o caminho completo de todos os arquivos em 'path' e sub-diretórios (recursivo).

### <a name="filepath.fnscandir">func filepath.fnscandir</a> ###
```
func filepath.fnscandir <[dir]dir> <[func]funcname> <[str]args> ...
```

Chama 'funcname' a cada iteração de arquivo em 'path' e sub-diretórios (recursivo), passando como argumento posicional '$1' o caminho completo do arquivo atual com N'args' (opcional).

**Exemplo:**

Usando a função 'filepath.match' para listar somente os arquivos 'mp4', 'mp3' e 'avi' contidos em um diretório (recursivo).

```bash
#!/bin/bash

source filepath.sh

filepath.fnscandir '/home/usuario/Downloads' filepath.match '^.*\.(mp4|avi|mp3)$'
```

### <a name="filepath.fnlistdir">func filepath.fnlistdir</a> ###
```
func filepath.fnlistdir <[dir]dir> <[func]funcname> <[str]args> ...
```

Chama 'funcname' a cada iteração em 'path' passando como argumento posicional '$1' o caminho absoluto do arquivo ou diretório com N'args' (opcional).

**Exemplo 1:**

Utilizando a função 'filepath.fileinfo.perm' na chamada para exibir a permissão de cada arquivo contido no diretório '/etc'.

```bash
#!/bin/bash

source filepath.sh

filepath.fnlistdir '/etc' filepath.fileinfo.perm
```

**Saida:**
```
drwxr-xr-x
-rw-r--r--
drwxr-xr-x
-rw-r--r--
drwxr-xr-x
-rw-r--r--
drwxr-xr-x
drwxr-xr-x
drwxr-xr-x
drwxr-xr-x
...
```

**Exemplo 2:**

Implementando uma função para exibir nome e tamanho do arquivo.

```bash
#!/bin/bash

source filepath.sh

# Define variável do tipo 'fileinfo'
var arq fileinfo_t

exibir_tamanho(){

    # Recebe o caminho do arquivo
    arq=$1

    echo "arquivo: $(arq.name)"
    echo "tamanho: $(arq.size) bytes"
    echo ---
}

filepath.fnlistdir '/etc' exibir_tamanho
```

**Saida:**

```
arquivo: usb_modeswitch.conf
tamanho: 1018 bytes
---
arquivo: usb_modeswitch.d
tamanho: 4096 bytes
---
arquivo: vdpau_wrapper.cfg
tamanho: 51 bytes
---
arquivo: vim
tamanho: 4096 bytes
---
arquivo: vtrgb
tamanho: 23 bytes
```

### <a name="filepath.copy">func filepath.copy</a> ###
```
func filepath.copy <[path]src> <[dir]dest> <[uint]override>
```

Copia 'src' para 'dest'. Se 'src' for um diretório realiza um cópia recursiva.

override:

0 - Não sobrepoẽ.

1 - Sobrepoẽ todos o(s) arquivo(s) ou diretório(s) já existentes em 'dest'.


### <a name="filepath.diff">func filepath.diff</a> ###
```
func filepath.diff <[file]file1> <[file]file2> => [str]
```

Compara 'file1' com 'file2' e retorna as linhas diferentes se houver. 

As linhas são retornas no seguinte formato:

num_linha|file1_linha|file2_linha


### <a name="filepath.equal">func filepath.equal</a> ###
```
func filepath.equal <[file]file1> <[file]file2> => [bool]
```

Retorna 'true' se 'file1' é igual a 'file2'. Caso contrário 'false'.

### <a name="filepath.stat">func filepath.stat</a>
```
func filepath.stat <[path]filename> <[stat_t]struct> => [bool]
```

Retorna as informações de 'filename' e salva em 'struct'.

### <a name="filepath.access">func filepath.access</a>
```
func filepath.access <[path]filepath> <[uint]mode> => [bool]
```
Verifica as permissões do usuário para o arquivo especificado em 'filepath'.

Retorna 'true' se o usuário possui as permissões em 'mode', caso contrário 'false'.

### <a name="filepath.fileinfo.name">func filepath.fileinfo.name</a> ###
```
func filepath.fileinfo.name <[path]path> => [str]
```

Retorna o nome do arquivo no componente 'path'.

### <a name="filepath.fileinfo.size">func filepath.fileinfo.size</a> ###
```
func filepath.fileinfo.size <[path]path> => [uint]
```

Retorna o tamanho em bytes de 'path'.


### <a name="filepath.fileinfo.mode">func filepath.fileinfo.mode</a> ###
```
func filepath.fileinfo.mode <[path]path> => [oct]
```

Retorna as permissões de 'path' em base octal. 

### <a name="filepath.fileinfo.modtime">func filepath.fileinfo.modtime</a> ###
```
func filepath.fileinfo.modtime <[path]>path> => [str]
```

Retorna a data da última modificação de 'path'.


### <a name="filepath.fileinfo.modstime">func filepath.fileinfo.modstime</a> ###
```
func filepath.fileinfo.modstime <[path]path> => [uint]
```

Retorna a data em segundos da última modificação de 'path'

### <a name="filepath.fileinfo.isdir">func filepath.fileinfo.isdir</a> ###
```
func filepath.fileinfo.isdir <[path]path> => [bool]
```

Retorna 'true' se 'path' é um diretório. Caso contrário 'false'.


### <a name="filepath.fileinfo.perm">func filepath.fileinfo.perm</a> ###
```
func filepath.fileinfo.perm <[path]path> => [bool]
```

Retorna as permissões de 'path' em leitura humana.

### <a name="filepath.fileinfo.ext">func filepath.fileinfo.ext</a> ###
```
func filepath.fileinfo.ext <[path]path> => [str]
```

Retorna a extensão do arquivo em 'path'.

### <a name="filepath.fileinfo.type">func filepath.fileinfo.type</a> ###
```
func filepath.fileinfo.type <[path]path> => [str]
```

Retorna o tipo do arquivo em 'path'.

### <a name="filepath.fileinfo.inode">func filepath.fileinfo.inode</a> ###
```
func filepath.fileinfo.inode <[path]path> => [str]
```

Retorna o identificador único de 'path'.


### <a name="filepath.fileinfo.path">func filepath.fileinfo.path</a> ###
```
func filepath.fileinfo.path <[path]path> => [str]
```

Retorna o diretório no componente 'path'.

### <a name="filepath.fileinfo.gid">func filepath.fileinfo.gid</a> ###
```
func filepath.fileinfo.gid <[path]path> => [uint]
```

Retorna o id do grupo dono de 'path'.


### <a name="filepath.fileinfo.group">func filepath.fileinfo.group</a> ###
```
func filepath.fileinfo.group <[path]path> => [str]
```
Retorna o nome do grupo dono de 'path'.

### <a name="filepath.fileinfo.uid">func filepath.fileinfo.uid</a> ###
```
func filepath.fileinfo.uid <[path]path> => [uint]
```

Retorna o id do usuário dono de 'path'.

### <a name="filepath.fileinfo.user">func filepath.fileinfo.user</a> ###
```
func filepath.fileinfo.user <[path]path> => [str]
```

Retorna o nome do usuário dono de 'path'.
