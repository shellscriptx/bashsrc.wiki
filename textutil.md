### Biblioteca: [textutil.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/textutil.sh)
***
### Descrição:

Implementa funções para formatação de texto.

***
|Tipo|
|-|
|textutil_t|
|[color_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-color_t)|
|[pos_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-pos_t)|
|[text_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-text_t)|
|[label_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-label_t)|
***
|Constante|Valor|
|-|-|
|AT_RESET|0|
|AT_BOLD|1|
|AT_DIM|2|
|AT_SMSO|3|
|AT_UNDER|4|
|AT_BLINK|5|
|AT_REVERSE|7|
|AT_HIDDEN|8|
|FG_BLACK|30|
|FG_RED|31|
|FG_GREEN|32|
|FG_YELLOW|33|
|FG_BLUE|34|
|FG_MAGENTA|35|
|FG_CYAN|36|
|FG_WHITE|37|
|BG_BLACK|40|
|BG_RED|41|
|BG_GREEN|42|
|BG_YELLOW|43|
|BG_BLUE|44|
|BG_MAGENTA|45|
|BG_CYAN|46|
|BG_WHITE|47|
***
### struct color_t

|Membro|Tipo|Descrição|
|-|-|-|
|fg|uint|Cor do primeiro plano. (constantes FG_*)|
|bg|uint|Cor do segundo plano. (contantes BG_*)|

### struct pos_t

|Membro|Tipo|Descrição|
|-|-|-|
|x|uint|Coordenada horizontal.|
|y|uint|Coordenada vertical.|

### struct text_t

|Membro|Tipo|Descrição|
|-|-|-|
|text|str|Texto|
|align|[flag](https://github.com/shellscriptx/bashsrc/wiki/textutil#flags)|Alinhamento do texto.|
|attr|uint|Atributo do texto. (constantes AT_*)|
|color|[color_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-color_t)|Paleta de cores.|
|pos|[pos_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-pos_t)|Coordenadas.|

### struct label_t

|Membro|Tipo|Descrição|
|-|-|-|
|text|str|texto.|
|font|[flag](https://github.com/shellscriptx/bashsrc/wiki/textutil#flags)|Nome da fonte.|
|mode|[flag](https://github.com/shellscriptx/bashsrc/wiki/textutil#flags)|Modo de exibição.|
|align|[flag](https://github.com/shellscriptx/bashsrc/wiki/textutil#flags)|Alinhamento do texto.|
|color|[color_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-color_t)|Paleta de cores.|
***
### Flags

|Align|
|-|
|`left`, `center`, `right`|

|Mode|
|-|
|`iris`, `random`, `normal`|

|Font|
|-|
|`mini`, `banner`, `big`, `block`, `bubble`, `digital`, `lean`, `standard`, `smslant`, `smshadow`, `smscript`, `small`, `slant`, `shadow`, `script`|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[textutil.text](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.text)|textutil_t|S.text|
|[textutil.index](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.index)|textutil_t|S.index|
|[textutil.label](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.label)|textutil_t|S.label|
|[textutil.align](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.align)|textutil_t|S.align|
|[textutil.ttext](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.ttext)|-|-|
|[textutil.tlabel](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.tlabel)|-|-|
|[textutil.color](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.color)|-|-|
|[textutil.attr](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.attr)|-|-|
|[textutil.gotoxy](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.gotoxy)|-|-|
|[textutil.hcpos](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.hcpos)|-|-|
|[textutil.scpos](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.scpos)|-|-|
|[textutil.rcpos](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.rcpos)|-|-|
|[textutil.cursor](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.cursor)|-|-|
|[textutil.clrctoe](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.clrctoe)|-|-|
|[textutil.clrbtoc](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.clrbtoc)|-|-|
|[textutil.clrc](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.clrc)|-|-|
|[textutil.getpos](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.getpos)|-|-|
> 'S' é o identificador da variável implementada.
***
### <a name="textutil.text">func textutil.text</a> ###
```
func textutil.text <[str]text> <[flag]align> <[uint]foreground> <[uint]background> <[uint]attr> => [str]
```

Retorna 'text' aplicando os atributos especificados.


### <a name="textutil.align">func textutil.align</a> ###
```
func textutil.align <[str]text> <[flag]align> => [str]
```

Exibe 'text' aplicando o alinhamento especificado.

**Exemplo 1:**

Considere o conteúdo do arquivo `arq.txt` abaixo:

```
Seja Livre, use Linux !!
SHELL X SCRIPT
Não se limite vendo o mundo por uma Janela
```

Exibindo o conteúdo centralizado.

```bash
#!/bin/bash

source builtin.sh
source textutil.sh

textutil.align "$(< arq.txt)" center
```
**Saída:**
```                             
                                Seja Livre, use Linux !!
                                     SHELL X SCRIPT
                       Não se limite vendo o mundo por uma Janela
```
### <a name="textutil.label">func textutil.label</a> ###
```
func textutil.label <[str]text> <[flag]font> <[flag]mode> <[flag]align> <[uint]foreground> <[uint]background> = [str]
```
Converte o texto em um letreiro com os atributos especificados.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source textutil.sh

# Convertendo o texto em um label usando a fonte 'script' 
# na cor padrão e alinhado à esquerda.
textutil.label 'Shell X Script' script normal left 0 0
```
**Saída:**
```
      _          _   _     _                                       
  () | |        | | | |   (_\  /      ()            o              
  /\ | |     _  | | | |      \/       /\  __   ,_         _  _|_   
 /  \|/ \   |/  |/  |/       /\      /  \/    /  |  |   |/ \_ |    
/(__/|   |_/|__/|__/|__/   _/  \_/  /(__/\___/   |_/|_/ |__/  |_/  
                                                       /|          
                                                       \|          
```
Se 'mode' for igual à 'iris' a cor definida em 'foreground' é ignorada.

### <a name="textutil.tlabel">func textutil.tlabel</a> ###
```
func textutil.tlabel <[label_t]labelopt> => [str]
```

Converte a estrutura apontada por 'labelopt' em um label.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source textutil.sh

# Implementa 'letreiro'.
var letreiro label_t

# Define os atributos.
letreiro.text = 'SHAMAN'
letreiro.font = banner
letreiro.mode = normal
letreiro.align = center
letreiro.color.fg = 0
letreiro.color.bg = 0

# Exibindo
textutil.tlabel letreiro
```
**Saída:**
```
              #####  #     #    #    #     #    #    #     #    
             #     # #     #   # #   ##   ##   # #   ##    #    
             #       #     #  #   #  # # # #  #   #  # #   #    
              #####  ####### #     # #  #  # #     # #  #  #    
                   # #     # ####### #     # ####### #   # #    
             #     # #     # #     # #     # #     # #    ##    
              #####  #     # #     # #     # #     # #     #    
```
### <a name="textutil.ttext">func textutil.ttext</a> ###
```
func textutil.ttext <[text_t]textopt> => [str]
```

Retorna a estrutura apontada por 'textopt' aplicando os atributos definidos.


### <a name="textutil.index">func textutil.index</a> ###
```
func textutil.index <[str]list> <[uint]len> <[int]start> => [str]
```
Retorna uma lista iterável com os elementos de 'list' no formato de índice, iniciando a partir do índice 'start' com o comprimento do campo para 'len' dígitos.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source textutil.sh
source string.sh

# Implementa 'passwd'.
var passwd string_t

# Armazena o contéudo do arquivo.
passwd=$(< /etc/passwd)

# Aplica o índice somente no primeiro campo contendo o nome do usuário.
textutil.index "$(passwd.field ':' 1)" 2 1
```
**Saída:**
```
root .....................................................................  1
daemon ...................................................................  2
bin ......................................................................  3
sys ......................................................................  4
sync .....................................................................  5
games ....................................................................  6
man ......................................................................  7
lp .......................................................................  8
mail .....................................................................  9
news ..................................................................... 10
uucp ..................................................................... 11
proxy .................................................................... 12
www-data ................................................................. 13
backup ................................................................... 14
list ..................................................................... 15
```

### <a name="textutil.color">func textutil.color</a> ###
```
func textutil.color <[uint]foreground> <[uint]background>
```

Define a paleta de cores. (constantes FG_* e BG_*)


### <a name="textutil.attr">func textutil.attr</a> ###
```
func textutil.attr <[uint]attr>
```

Define os atributos do texto. (constantes 'AT_*')


### <a name="textutil.gotoxy">func textutil.gotoxy</a> ###
```
func textutil.gotoxy <[uint]x> <[uint]>y>
```

Posiciona o cursor nas coordenadas 'x' e 'y'.


### <a name="textutil.hcpos">func textutil.hcpos</a> ###
```
func textutil.hcpos
```

Posiciona o cursor na coordenada inicial '0 0'


### <a name="textutil.scpos">func textutil.scpos</a> ###
```
func textutil.scpos
```

Salva a posição do cursor.


### <a name="textutil.rcpos">func textutil.rcpos</a> ###
```
func textutil.rcpos
```

Restaura a posição do cursor.

### <a name="textutil.cursor">func textutil.cursor</a> ###
```
func textutil.cursor <[bool]enabled>
```
Habilita/desabilita a exibição do cursor.

### <a name="textutil.clrctoe">func textutil.clrctoe</a> ###
```
func textutil.clrctoe
```

Limpa a partir da posição atual do cursor até o final da linha.


### <a name="textutil.clrbtoc">func textutil.clrbtoc</a> ###
```
func textutil.clrbtoc
```

Limpa do inicio da linha até a posição atual do cursor.

### <a name="textutil.clrc">func textutil.clrc</a> ###
```
func textutil.clrc
```

Limpa a posição atual do cursor.

### <a name="textutil.getpos">func textutil.getpos</a> ###
```
func textutil.getpos <[pos_t]buf>
```

Salva na estrutura apontada por 'buf' as coordenadas do cursor.
