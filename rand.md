### Biblioteca: [rand.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/rand.sh)
***
### Descrição:

Implementa funções para geração de números pseudo aleatórios.

***
### Funções/Tipos:

|Type|
|-|
|arand_t|
|mrand_t|
|srand_t|

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[rand.range](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.range)|-|-|
|[rand.nrange](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.nrange)|-|-|
|[rand.int](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.int)|-|-|
|[rand.long](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.long)|-|-|
|[rand.achoice](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.achoice)|arand_t|S.achoice|
|[rand.cchoice](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.cchoice)|srand_t|S.cchoice|
|[rand.wchoice](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.wchoice)|srand_t|S.wchoice|
|[rand.mchoice](https://github.com/shellscriptx/bashsrc/wiki/rand#rand.mchoice)|mrand_t|S.mchoice|
> 'S' é o identificador da variável implementada.

***
### <a name="rand.range">func rand.range</a> ###
```
func rand.range <[int]min> <[int]max> => [int]
```

Retorna um número inteiro pseudo-aleatório dentro do intervalo
'min' e 'max' especificado.


### <a name="rand.nrange">func rand.nrange</a> ###
```
func rand.nrange <[uint]count> => [uint]
```

Gera 'N' números pseudo-aleatórios.


### <a name="rand.int">func rand.int</a> ###
```
func rand.int => [int]
```

Retorna uma número inteiro positivo pseudo-aleatório entre 0 - 32767.


### <a name="rand.long">func rand.long</a> ###
```
func rand.long => [uint]
```

Retorna um número positivo longo pseudo-aleatório.


### <a name="rand.achoice">func rand.achoice</a> ###
```
func rand.achoice <[array]name> => [str]
```

Retorna aleatóriamente um elemento em 'name'.


### <a name="rand.cchoice">func rand.cchoice</a> ###
```
func rand.cchoice <[str]exp> => [str]
```

Retorna aleatóriamente um caractere da sequência contida em 'exp'.

Se 'exp' for uma lista iterável, retorna um caractere de cada elemento.


### <a name="rand.mchoice">func rand.mchoice</a> ###
```
func rand.mchoice <[map]name> => [str|str]
```

Retorna um item aleatório em 'map' represetado por 'chave' e 'objeto'.


### <a name="rand.wchoice">func rand.wchoice</a> ###
```
func rand.wchoice <[str]exp> => [str]
```

Retorna aleatóriamente uma palavra contida em 'exp'.