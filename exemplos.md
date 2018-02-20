_Essa página tem como propósito divulgar exemplos de códigos e aplicações práticas no uso das funções disponíveis nas bibliotecas do **BASHSRC**._

#### Índice
* [Contando o total de caracteres contidos em um arquivo](https://github.com/shellscriptx/bashsrc/wiki/exemplos#contando-o-total-de-caracteres-contidos-em-um-arquivo)

#### Contando o total de caracteres contidos em um arquivo.

Considere o conteúdo do arquivo a seguir:

```text
SHELL SCRIPT
LINUX
```

```bash
#!/bin/bash

source builtin.sh
source string.sh

# A função 'sum' soma o comprimento de cada linha retornada pela função 'string.len'
# que a trata com uma lista iterável.
sum $(string.len "$(< arquivo)")
```
> Todos os caracteres '\n' (nova-linha) são ignorados.

ou

```bash
#!/bin/bash

source builtin.sh

texto=$(< arquivo)

len texto
```