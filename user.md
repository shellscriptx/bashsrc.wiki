### Biblioteca: [user.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/user.sh)
***
### Descrição:

Implementa funções para consulta de usuários do sistema.

***
|Tipo|
|-|
|[user\_t](https://github.com/shellscriptx/bashsrc/wiki/time#struct-user\_t)|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[user.getuid](https://github.com/shellscriptx/bashsrc/wiki/user#user.getuid)|-|-|
|[user.geteuid](https://github.com/shellscriptx/bashsrc/wiki/user#user.geteuid)|-|-|
|[user.getgid](https://github.com/shellscriptx/bashsrc/wiki/user#user.getgid)|-|-|
|[user.getgids](https://github.com/shellscriptx/bashsrc/wiki/user#user.getgids)|-|-|
|[user.getlogin](https://github.com/shellscriptx/bashsrc/wiki/user#user.getlogin)|-|-|
|[user.getuser](https://github.com/shellscriptx/bashsrc/wiki/user#user.getuser)|-|-|
> 'S' é o identificador da variável implementada.
***
### <a name="user\_t">struct user_t</a> ###

|membro|Tipo|Descrição|
|-|-|-|
|username|str|Login do usuário.|
|uid|uint|Id do usuário.|
|gid|uint|Id do grupo principal.|
|home|str|Pasta pessoal.|
|shell|str|Interpretador de comandos.|
|gecos|str|Informações adicionais.|
|pass|str|Flag de sinalização de senha.|
***
### <a name="user.getuid">func user.getuid</a> ###
```
func user.getuid => [uint]
```

Retorna o id do usuário atual.


### <a name="user.geteuid">func user.geteuid</a> ###
```
func user.geteuid => [uint]
```

Retorna o id efetivo do usuário atual.


### <a name="user.getgid">func user.getgid</a> ###
```
func user.getgid => [uint]
```

Retorna o id do grupo do usuário atual.


### <a name="user.getgids">func user.getgids</a> ###
```
func user.getgids => [uint]
```

Retorna o id dos grupos do usuário atual.


### <a name="user.getlogin">func user.getlogin</a> ###
```
func user.getlogin <[user_t]struct> <[str]username> => [bool]
```

Salva em 'struct' as informações do usuário especificado.

Retorna 'true' para sucesso, caso contrário 'false'.


### <a name="user.getuser">func user.getuser</a> ###
```
func user.getuser <[user_t]struct>
```

Salva em 'struct' as informações do usuário atual.
