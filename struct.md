### Biblioteca: [struct.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/struct.sh)
***
### Descrição:

Implementa estrutura de dados.
***
### Funções/Tipos:

|Tipo|
|-|
|struct_t|

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[struct.\_\_add\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__add__)|struct\_t|S.\_\_add\_\_|
|[struct.\_\_members\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__members__)|struct\_t|S.\_\_members\_\_|
|[struct.\_\_len\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__len__)|struct\_t|S.\_\_len\_\_|
|[struct.\_\_type\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__type__)|struct\_t|S.\_\_type\_\_|
|[struct.\_\_items\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__items__)|struct\_t|S.\_\_items\_\_|

> 'S' é o identificador da variável implementada.
***

### Sinopse:

A implementação dos dados é feita de forma genérica por meio de métodos instanciados com nomenclaturas e tipos previamente definidos e referenciados em um `map` do objeto implementado para leitura e escrita.

**Protótipo:**
```
estrutura.__add__ membro1 tipo \
                  membro2 tipo \
                  membro3 tipo
```
ou
```
estrutura.__add__ membro1 tipo membro2 tipo membro3 tipo
```
> `tipo` pode ser uma `flag type` ou um `objeto_t` válido.

O objeto implementado por `struct_t` é **global**, ou seja, é visível em todo o código e pode ser acessado por seu identificador cuja nomenclatura de declaração requer o sufixo `_t` ou `_T`.

> Somente os objetos implementados por `struct_t` devem conter o sufixo `_t` ou `_T`.

**Exemplo:**

```
/* CORRETO */
var nome_t struct_t
var nome_T struct_t
var _nome_t struct_t
var __nome1_nome2_T struct_t

/* ERRO */
var nome struct_t
var nome_ struct_t

```
> Obs: É retornada uma mensagem de erro se o objeto implementado por `struct_t` for um tipo já existente.

Após a declaração ele se torna um **objeto_t** que deve ser implementado para atribuição do valor dos membros da estrutura.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source struct.sh

# Implementando o tipo 'struct_t'
var objeto_t struct_t

# adicionando os membros da estrutura.
objeto_t.__add__ membro1 uint \
                 membro2 uint \
                 membro3 uint

# Implementando 'st' com 'objeto_t'
var st objeto_t

# Atribuindo valores
st.membro1 = 1
st.membro2 = 2
st.membro3 = 3
```

**Leitura e gravação**

O acesso ao membro da estrutura deve ser feito por `referência` ou `atribuição`.

|Por|Descrição|
|-|-|
|Referência|Chamada direta ao membro da estrutura para leitura do dado armazenado.|
|Atribuição|Atribui o valor a um membro especifico da estrutura e que deve ser precedido pelo operador '='.|
> Obs: deve conter um espaço inicial e final entre o operador de atribuição '='.

**Protótipos:**
```
estrutura.membro               # Referência.
estrutura.membro = "valor"     # Atribuição.
```


**Composição**

A **composição de estruturas** é quando um membro é instanciado como um tipo `struct_t`, herdando os membros da estrutura especificada.

Para realizar uma **composição** é necessário especificar o nome da estrutura que irá compor na passagem do tipo.

**Protótipo:**
```
struct.__add__ estrutura1 \
               membro1 estrutura2\
               membro2 estrutura3
```
**Estrutura**
```
estrutura1.membro1.estrutura2_membro
estrutura1.membro2.estrutura3_membro
```

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source struct.sh

# Implementa as estruturas
var cliente_t local_t info_t struct_t

# info_t
info_t.__add__  sexo str \
                cor str \
                civil str

# local_t
local_t.__add__ endereco  str \
                cidade str \
                cep uint

# client_t
# Compõe as estruturas local_t e info_t.
cliente_t.__add__   nome str \
                    sobrenome str \
                    idade uint \
                    local local_t \
                    info info_t


# Implementa 'cliente' com o tipo 'client_t'
var cliente cliente_t

# Atribuindo valores
cliente.nome = 'Vanessa'
cliente.sobrenome = 'Oliveira'
cliente.idade = '42'

cliente.info.sexo = 'Feminino'
cliente.info.cor = 'Parda'
cliente.info.civil = 'Solteira'

cliente.local.endereco = 'Rua imaginária N 000 Apt -1'
cliente.local.cidade = 'Aiuruoca'
cliente.local.cep = '11111111'
***
```
### <a name="struct.\_\_add\_\_">func struct.\_\_add\_\_</a> ###
```
func struct.__add__ <[struct_t]name> <[str]member> ...
```

Adiciona 'N'membros a estrutura 'name'.

**Exemplo:**

Criando uma estrutura 'user' para armazenar as informações do usuário.

```bash
#!/bin/bash

source struct.sh

# Implementa 'user' com o tipo 'struct_t'.
var user_t struct_t

# Adicionando os membros da estrutura.
user_t.__add__ name str \
               username str \
               home str

# Implementa 'user' 
var user user_t

# Atribuindo os valores de cada membro.
user.name = 'Juliano'
user.username = 'shaman'
user.home = '/home/shaman'

# Exibir.
echo "usuário: $(user.name)"
echo "username: $(user.username)"
echo "home: $(user.home)"
```
**Saída:**
```
usuário: Juliano
username: shaman
home: /home/shaman
```

### <a name="struct.\_\_members\_\_">func struct.\_\_members\_\_</a> ###
```
func struct.__members__ <[struct_t]name> => [str]
```
Lista os membros da estrutura.

### <a name="struct.\_\_len\_\_">func struct.\_\_len\_\_</a> ###
```
func struct.__len__ <[struct_t]name> => [uint]
```
Retorna o total de membros contidos na estrutura 'name'.

### <a name="struct.\_\_type\_\_">func struct.\_\_type\_\_</a> ###
```
func struct.__type__ <[struct_t]name> => [str]
```

Retorna o tipo do objeto.

### <a name="struct.\_\_items\_\_">func struct.\_\_items\_\_</a> ###
```
func struct.__items__ <[struct_t]name> => [str|str]
```

Retorna o atributo dos membros da estrutura.

padrão: `membro|tipo`