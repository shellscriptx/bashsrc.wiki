_Essa página tem como propósito divulgar exemplos de códigos e aplicações práticas no uso das funções disponíveis nas bibliotecas do **BASHSRC**._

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