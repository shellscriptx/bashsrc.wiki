_Essa página tem como propósito divulgar exemplos de códigos e aplicações práticas no uso das funções disponíveis nas bibliotecas do **BASHSRC**._

#### Índice
* [Contando o total de caracteres contidos em um arquivo](https://github.com/shellscriptx/bashsrc/wiki/exemplos#contando-o-total-de-caracteres-contidos-em-um-arquivo)

#### Contando o total de caracteres contidos em um arquivo.
```bash
#!/bin/bash

source builtin.sh
source string.sh

sum $(string.len "$(< arquivo)")
```

ou

```bash
#!/bin/bash

source builtin.sh

texto=$(< arquivo)

len texto
```