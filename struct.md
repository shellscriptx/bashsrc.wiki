**Source:** [struct.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/struct.sh)
***
**Descrição:**

Implementa estrutura de dados.

A implementação de dados do tipo `struct_t` ocorre de forma genérica por meio de métodos instanciados com nomenclaturas previamente definidas e que fazem referência a um map do objeto implementado, acessando o valor armazenado.

O acesso ao membro da estrutura pode ocorrer por `referência` ou `atribuição`.

|Por|Descrição|
|-|-|
|Referência|Chamada direta ao membro da estrutura para leitura do dado armazenado.|
|Atribuição|Atribui o valor a um membro especifico da estrutura e que deve ser precedido pelo operador '='.|

**Protótipos:**
```
estrutura.membro               # Referência.
estrutura.membro = "valor"     # Atribuição.
```
> Obs: deve conter um espaço inicial e final entre o operador de atribuição '='.

**Composição**

A **composição de estruturas** é quando um membro é instanciado como um tipo `struct_t`, herdando os membros da estrutura especificada.

Para realizar uma **composição** é necessário especificar o nome da estrutura precedida pelo caractere `*` (asterisco), passando o nome do membro que irá herdar os membros da estrutura.

**Protótipo:**
```
struct.__add__ estrutura1 \
               *estrutura2 membro1 \
               *estrutura3 membro2
```
**Estrutura**
```
estrutura1.membro1.estrutura2_membro
estrutura1.membro2.estrutura3_membro
```

**Exemplo:**
```
#!/bin/bash

source builtin.sh
source struct.sh

# Implementa as estruturas
var cliente_t local_t info_t struct_t

# info_t
info_t.__add__  sexo \
                cor \
                civil

# local_t
local_t.__add__ endereco \
                cidade \
                cep

# client_t
# Compõe as estruturas local_t e info_t.
cliente_t.__add__   nome \
                    sobrenome \
                    idade \
                    *local_t local \
                    *info_t info


# Implementa 'cliente' com o tipo 'client_t'
var cliente cliente_t

# Atribuindo valores
cliente.nome = 'Vanessa'
cliente.sobrenome = 'Oliveira'
cliente.idade = '42'

cliente.info.sexo = 'Solteira'
cliente.info.cor = 'Parda'
cliente.info.civil = 'Solteira'

cliente.local.endereco = 'Rua imaginária N 000 Apt -1'
cliente.local.cidade = 'Aiuruoca'
cliente.local.cep = '11111-111'
```
 
***
|Tipo|
|-|
|struct_t|

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[struct.\_\_typedef\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__typedef__)|struct\_t|S.\_\_typedef\_\_|
|[struct.\_\_readonly\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__readonly__)|struct\_t|S.\_\_readonly\_\_|
|[struct.\_\_add\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__add__)|struct\_t|S.\_\_add\_\_|
|[struct.\_\_members\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__members__)|struct\_t|S.\_\_members\_\_|
|[struct.\_\_copy\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__copy__)|struct\_t|S.\_\_copy\_\_|
|[struct.\_\_len\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__len__)|struct\_t|S.\_\_len\_\_|
|[struct.\_\_values\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__values__)|struct\_t|S.\_\_values\_\_|
|[struct.\_\_items\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__items__)|struct\_t|S.\_\_items\_\_|
|[struct.\_\_handle\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__handle__)|struct\_t|S.\_\_handle\_\_|
|[struct.\_\_type\_\_](https://github.com/shellscriptx/bashsrc/wiki/struct#func-struct__type__)|struct\_t|S.\_\_type\_\_|

> 'S' é o identificador da variável implementada.

### <a name="struct.\_\_typedef\_\_">func struct.\_\_typedef\_\_</a> ###
```
func struct.__typedef__ <[struct_t]name> <[struct_t]type>
```
Define 'name' com o tipo da estrutura 'type', herdando seus `membros` e `handle`.

Os membros herdados são inicializados com valor 'nulo'.

**Exemplo:**
```
#!/bin/bash

source time.sh
source struct.sh

# Implementa 'hora' com o tipo 'struct_t'
var hora struct_t

# Define a estrutura 'hora' como sendo do tipo 'st_time', herdando os membros do tipo.
hora.__typedef__ st_time

# Listando os membros da estrutura
echo -n 'Tipo: ' 
hora.__type__

echo -n 'Handle: '
hora.__handle__

echo -e 'Membros:\n'
hora.__members__
```
**Saída:**
```
Tipo: struct_t
Handle: st_time
Membros:

hora.tm_mon
hora.tm_mday
hora.tm_hour
hora.tm_min
hora.tm_sec
hora.tm_year
hora.tm_yday
hora.tm_wday
hora.tm_isdst
```


### <a name="struct.\_\_readonly\_\_">func struct.\_\_readonly\_\_</a> ###
```
func struct.__readonly__ <[struct_t]name>
```

Define como somente-leitura os membros da estrutura. 

### <a name="struct.\_\_add\_\_">func struct.\_\_add\_\_</a> ###
```
func struct.__add__ <[struct_t]name> <[str]member> ...
```

Adiciona 'N'membros a estrutura 'name'.

**Exemplo:**

Criando uma estrutura 'user' para armazenar as informações do usuário.

```
#!/bin/bash

source struct.sh

# Implementa 'user' com o tipo 'struct_t'.
var user_t struct_t

# Adicionando os membros da estrutura.
user_t.__add__ name username home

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

```
### <a name="struct.\_\_type\_\_">func struct.\_\_type\_\_</a> ###
```
func struct.__type__ <[struct_t]name> => [str]
```

Retorna o tipo do objeto.