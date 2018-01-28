Source: [grp.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/grp.sh)

Biblioteca para consulta de base dados de grupos do sistema.

|Funções|
|--------|
|[grp.getgrgid](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrgid)|
|[grp.getgrusers](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrusers)|
|[grp.getgrpass](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrpass)|
[grp.getgrpnam](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrpnam)|
[grp.getgrall](https://github.com/shellscriptx/bashsrc/wiki/grp#grp.getgrall)|

|Tipo|Implementa 'S" com os métodos|
|--------|---------|
|group_t|S.getgrgid, S.getgrusers e S.getgrpass|
> 'S' é o identificador de uma variável válida.

## <a name="grp.getgrgid">func grp.getgrgid</a> ##
```
func grp.getgrgid <[str]grpname> => [uint]
```
Retorna o id associado a 'grpname'.


## <a name="grp.getgrusers">func grp.getgrusers</a> ##
```
func grp.getgrusers <[str]grpname> => [str]
```
Retorna uma lista iterável com os usuário membros de 'grpname'.

## <a name="grp.getgrpass">func grp.getgrpass</a> ##
```
func grp.getgrpass <[str]grpname> => [str]
```
Retorna a flag de sinalização de senha.

## <a name="grp.getgrpnam">func grp.getgrpnam</a> ##
```
func grp.getgrpnam <[uint]gid> => [str]
```
Retorna o nome do grupo associado ao 'gid'.

## <a name="grp.getgrall">func grp.getgrall</a> ##
```
func grp.getgrall => [str]
```
Retorna uma lista iterável com todos os grupos do sistema.