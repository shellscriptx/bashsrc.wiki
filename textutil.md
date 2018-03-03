### Biblioteca: [textutil.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/textutil.sh)
***
### Descrição:

Implementa funções para leitura de estatísticas de processos em execução no sistema.

***
|Tipo|
|-|
|textutil_t|
|[color_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-color_t)|
|[pos_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-pos_t)|
|[text_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-text_t)|
|[label_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-label_t)|
***
### struct color_t

|Membro|Tipo|Descrição|
|-|-|-|
|fg|uint|Cor do primeiro plano.|
|bg|uint|cor do segundo plano.|

### struct post_t

|Membro|Tipo|Descrição|
|-|-|-|
|x|uint|Coordenada horizontal.|
|y|uint|Coordenada vertical.|

### struct text_t

|Membro|Tipo|Descrição|
|-|-|-|
|text|str|Texto|
|align|flag|Alinhamento do texto. (left, center ou right)|
|attr|uint|Atributo do texto. (constantes AT_*)|
|color|[color_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-color_t)|Paleta de cores.|
|pos|[pos_t](https://github.com/shellscriptx/bashsrc/wiki/textutil#struct-pos_t)|Coordenadas.|
