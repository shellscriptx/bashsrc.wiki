### Biblioteca: [grp.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/grp.sh)
***
### Descrição:

Implementa funções para obter informações de grupos do sistema.

***
|Tipo|
|-|
|[group_t](https://github.com/shellscriptx/bashsrc/wiki/cpu#struct-group_t)|
***
### <a name="group\_t">struct group_t</a> ###

|membro|Tipo|Descrição|
|-|-|-|
|gr_name|str|Nome do grupo.|
|gr_passwd|str|Flag de senha.|
|gr_gid|uint|Id do grupo.|
|gr_mem|str|Membros do grupo.|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[grp.getgrall](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrall)|-|-|
|[grp.getgrgid](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrgid)|-|-|
|[grp.getgrnam](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrnam)|-|-|
> 'S' é o identificador da variável implementada.
***
### <a name="grp.getgrall">func grp.getgrall</a> ###
```
func grp.getgrall => [str]
```

Retorna uma lista iterável de todos os grupos do sistema.


### <a name="grp.getgrgid">func grp.getgrgid</a> ###
```
func grp.getgrgid <[group_t]struct> <[uint]gid>
```

Salva em 'struct' as informações do 'gid' especificado.


### <a name="grp.getgrnam">func grp.getgrnam</a> ###
```
func grp.getgrnam <[group_t]struct> <[str]name>
```

Salva em 'struct' as informações do grupo 'name'.
