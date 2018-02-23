### Biblioteca: [sys.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/sys.sh)
***
### Descrição:

Implementa funções para obter informações do sistema.

***
|Tipo|
|-|
|[utsname_t](https://github.com/shellscriptx/bashsrc/wiki/sys#struct-utsname_t)|
***
### <a name="utsname\_t">struct utsname_t</a> ###

|membro|Tipo|
|-|-|
|sysname|str|
|nodename|str|
|release|str|
|version|str|
|machine|str|
|domainname|str|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[sys.uname](https://github.com/shellscriptx/bashsrc/wiki/sys#sys.uname)|-|-|
|[sys.gethostname](https://github.com/shellscriptx/bashsrc/wiki/sys#sys.gethostname)|-|-|
|[sys.getdomainname](https://github.com/shellscriptx/bashsrc/wiki/sys#sys.getdomainname)|-|-|
***
### <a name="sys.uname">func sys.uname</a> ###
```
func sys.uname <[utsname_t]buf> => [bool]
```
Retorna as informações do sistema e salva na estrutura apontada por 'buf'.

Retorna 'true' para sucesso, caso contrário 'false'.

### <a name="sys.gethostname">func sys.gethostname</a> ###
```
func sys.gethostname => [str]
```

Retorna o nome da máquina.

### <a name="sys.getdomainname">func sys.getdomainname</a> ###
```
func sys.getdomainname => [str]
```

Retorna o domínio atual.