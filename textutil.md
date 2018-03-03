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
|align|flag|Alinhamento do texto. (`left`, `center` ou `right`)|
|attr|uint|Atributo do texto. (constantes AT_*)|
|color|[color_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-color_t)|Paleta de cores.|
|pos|[pos_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-pos_t)|Coordenadas.|

### struct label_t

|Membro|Tipo|Descrição|
|-|-|-|
|text|str|texto.|
|font|flag|Nome da fonte. (`mini`, `banner`, `big`, `block`, `bubble`, `digital`, `lean`, `standard`, `smslant`, `smshadow`, `smscript`, `small`, `slant`, `shadow` e `script`)|
|mode|flag|Modo de exibição. (`iris` ou `normal`)|
|align|flag|Alinhamento do texto. (`left`, `center` ou `right`)|
|color|[color_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-color_t)|Paleta de cores.|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[textutil.text](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.text)|textutil_t|S.text|
|[textutil.index](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.index)|textutil_t|S.index|
|[textutil.label](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.label)|textutil_t|S.label|
|[textutil.align](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.align)|textutil_t|S.align|
|[textutil.ttext](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.ttext)|-|-|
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
|[textutil.tlabel](https://github.com/shellscriptx/bashsrc/wiki/textutil#textutil.tlabel)|-|-|
> 'S' é o identificador da variável implementada.