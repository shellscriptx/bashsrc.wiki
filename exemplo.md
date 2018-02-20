_Essa página tem como propósito divulgar exemplos de códigos e aplicações práticas no uso das funções disponíveis nas bibliotecas do **BASHSRC**._

#### Índice
* [has](https://github.com/shellscriptx/bashsrc/wiki/exemplo#has)
* [swap](https://github.com/shellscriptx/bashsrc/wiki/exemplo#swap)

## has 

**Código:**
```bash
#!/bin/bash

source builtin.sh

texto='Melhor ser livre como um pássaro do que ver um mundo por uma janela.'

# Verifica se 'texto' contém a expressão 'mundo'.
if has 'mundo' on "$texto"; then
    echo "Contém"
else
    echo "Não contém"
fi
```
**Saída:**
```
Contém
```

## swap

**Código:**
```bash
#!/bin/bash

source builtin.sh

so1=LINUX
so2=MAC

# Troca os valores
swap so1 so2

echo $so1
echo $so2
```
**Saída:**
```
MAC
LINUX
```