**Source:** [struct.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/struct.sh)
***
**Descrição:**

Implementa estrutura de dados.

***
|Tipo|
|-|
|struct_t|

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[struct.\_\_typedef\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.Implementa funções para manipulação de elementos em um array indexado.\_\_typedef\_\_)|struct\_t|S.\_\_typedef\_\_|
|[struct.\_\_readonly\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_readonly\_\_)|struct\_t|S.\_\_readonly\_\_|
|[struct.\_\_add\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_add\_\_)|struct\_t|S.\_\_add\_\_|
|[struct.\_\_members\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_members\_\_)|struct\_t|S.\_\_members\_\_|
|[struct.\_\_copy\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_copy\_\_)|struct\_t|S.\_\_copy\_\_|
|[struct.\_\_len\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_len\_\_)|struct\_t|S.\_\_len\_\_|
|[struct.\_\_values\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_values\_\_)|struct\_t|S.\_\_values\_\_|
|[struct.\_\_items\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_items\_\_)|struct\_t|S.\_\_items\_\_|
|[struct.\_\_handle\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_handle\_\_)|struct\_t|S.\_\_handle\_\_|
|[struct.\_\_type\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#struct.\_\_type\_\_)|struct\_t|S.\_\_type\_\_|

> 'S' é o identificador da variável implementada.

### <a name="struct.\_\_typedef\_\_">func struct.\_\_typedef\_\_</a> ###
```
func struct.__typedef__ <[struct_t]name> <[struct_t]type>
```

Inicializa 'name' com o tipo da estrutura especificada em 'type'.


### <a name="struct.\_\_readonly\_\_">func struct.\_\_readonly\_\_</a> ###
```
func struct.__readonly__ <[struct_t]name>
```

Define somente-leitura os membros da estrutura.


### <a name="struct.\_\_add\_\_">func struct.\_\_add\_\_</a> ###
```
func struct.__add__ <[struct_t]name> <[str]member> ...
```

Adiciona 'N'membros a estrutura 'name'.


### <a name="struct.\_\_members\_\_">func struct.\_\_members\_\_</a> ###
```
func struct.__members__ <[struct_t]name> => [str]
```

Lista os membros da estrutura.


### <a name="struct.\_\_copy\_\_">func struct.\_\_copy\_\_</a> ###
```
func struct.__copy__ <[struct_t]src> <[struct_t]dest>
```

Cria uma cópia de 'src' com a nomenclatura especificada em 'dest'.


### <a name="struct.\_\_len\_\_">func struct.\_\_len\_\_</a> ###
```
func struct.__len__ <[struct_t]name> => [uint]
```

Retorna o total de elementos contidos na estrutura.


### <a name="struct.\_\_values\_\_">func struct.\_\_values\_\_</a> ###
```
func struct.__values__ <[struct_t]name> => [str]
```

Retorna uma lista iterável contendo os valores de cada elemento da estrutura.


### <a name="struct.\_\_items\_\_">func struct.\_\_items\_\_</a> ###
```
func struct.__items__ <[struct_t]name> => [uint|str|str]
```

Retorna uma lista iterável com o tamanho, nome e valor de cada membro
da estrutura.


### <a name="struct.\_\_handle\_\_">func struct.\_\_handle\_\_</a> ###
```
func struct.__handle__ <[struct_t]name> => [str]
```

Retorna a flag de identificação da estrutura.

### <a name="struct.\_\_type\_\_">func struct.\_\_type\_\_</a> ###
```
func struct.__type__ <[struct_t]name> => [str]
```

Retorna o tipo da estrutura.