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