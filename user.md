**Source:** [user.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/user.sh)
***
**Descrição:**

Implementa funções para visualizar informações de usuários do sistema.

***
|Tipo|
|-|
|user_t|

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[user.pass](https://github.com/shellscriptx/bashsrc/wiki/user#user.pass)|user_t|S.pass|
|[user.uid](https://github.com/shellscriptx/bashsrc/wiki/user#user.uid)|user_t|S.uid|
|[user.gid](https://github.com/shellscriptx/bashsrc/wiki/user#user.gid)|user_t|S.gid|
|[user.gecos](https://github.com/shellscriptx/bashsrc/wiki/user#user.gecos)|user_t|S.gecos|
|[user.home](https://github.com/shellscriptx/bashsrc/wiki/user#user.home)|user_t|S.home|
|[user.shell](https://github.com/shellscriptx/bashsrc/wiki/user#user.shell)|user_t|S.shell|
|[user.getallusers](https://github.com/shellscriptx/bashsrc/wiki/user#user.getallusers)|user_t|S.getallusers|
|[user.getuser](https://github.com/shellscriptx/bashsrc/wiki/user#user.getuser)|user_t|S.getuser|
> 'S' é o identificador da variável implementada.

### <a name="user.pass">func user.pass</a> ###
```
func user.pass <[str]username> => [str]
```

Retorna a senha criptografada ou asteriscos de 'username'.


### <a name="user.uid">func user.uid</a> ###
```
func user.uid <[str]username> = [uint]
```

Retorna a identificação numérica de 'username'.


### <a name="user.gid">func user.gid</a> ###
```
func user.gid <[str]username> => [uint]
```

Retorna a identificação do grupo primário de 'username'.


### <a name="user.gecos">func user.gecos</a> ###
```
func user.gecos <[str]username> => [str]
```

Retorna as informações complementares de 'username'.


### <a name="user.home">func user.home</a> ###
```
func user.home <[str]username> => [str]
```

Retorna o diretório pessoal de 'username'. ($HOME)


### <a name="user.shell">func user.shell</a> ###
```
func user.shell <[str]username> => [str]
```

Retorna o interpretador de comando usado por 'username'.


### <a name="user.getallusers">func user.getallusers</a> ###
```
func user.getallusers => [str]
```

Retorna uma lista iterável com todos os usuários do sistema.


### <a name="user.getuser">func user.getuser</a> ###
```
func user.getuser <[uint]uid> => [str]
```

Retorna o usuário associado a identificação 'uid'.
