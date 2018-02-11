### Biblioteca: [log.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/log.sh)
***
### Descrição:

Implementa funções para registro de log's.

***
### Tipos:

|Tipo|
|-|
|[log_t](https://github.com/shellscriptx/bashsrc/wiki/log#struct-log_t)|
|[logfile_t](https://github.com/shellscriptx/bashsrc/wiki/log#struct-logfile_t)|
***
### Constantes:

|Nome|Valor|Descrição|
|-|-|-|
|LOG_LDATE|1|Data e hora no formato longo.|
|LOG_SDATE|2|Data e hora no formato curto.|
|LOG_HOUR|3|Hora do formato '%H:%M:%S'.|
|LOG_DATE|4|Data no formato '%d/%m/%Y'.|
|LOG_LONG|5|Representação curta de data e hora no formato: 'ddmmYYhhmmss'.|
|LOG_SECS|6|Segundos decorridos desde '1970-01-01 00:00:00'.|
***
### Estruturas:

### <a name="log\_t">struct log_t</a> ###

|Membro|Tipo|Descrição|
|-|-|-|
|code|uint|Código do registro.|
|msg|str|Mensagem.|
|flag|uint|Constante 'LOG' para formatação de data e hora do registro.|

### <a name="logfile\_t">struct logfile_t</a> ###

|Membro|Tipo|Descrição|
|-|-|-|
|log|log_t|Estrutura log_t.|
|file|str|Arquivo de log. Caminho completo do arquivo onde será gravado os registros.|

***
### Funções:
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[log.format](https://github.com/shellscriptx/bashsrc/wiki/log#log.format)|-|-|
|[log.fatalf](https://github.com/shellscriptx/bashsrc/wiki/log#log.fatalf)|-|-|
|[log.fatal](https://github.com/shellscriptx/bashsrc/wiki/log#log.fatal)|-|-|
|[log.out](https://github.com/shellscriptx/bashsrc/wiki/log#log.out)|-|-|
|[log.outf](https://github.com/shellscriptx/bashsrc/wiki/log#log.outf)|-|-|
|[log.warn](https://github.com/shellscriptx/bashsrc/wiki/log#log.warn)|-|-|
|[log.warnf](https://github.com/shellscriptx/bashsrc/wiki/log#log.warnf)|-|-|
|[log.file](https://github.com/shellscriptx/bashsrc/wiki/log#log.file)|-|-|
|[log.filef](https://github.com/shellscriptx/bashsrc/wiki/log#log.filef)|-|-|
> 'S' é o identificador da variável implementada.
***
### <a name="log.format">func log.format</a> ###
```
func log.format <[flag]flag> <[str]msg> => [str]
```

Exibe 'fmt' na saída padrão precedida por 'flag'.

flag - Palavra chave personalizada que especifica a flag de log e que deve conter os seguintes caracteres: [a-zA-Z_].
Se 'flag' for igual 'warn' ou 'WARN', aplica a paleta de cor vermelha.

msg  - Mensagem a ser exibida. São suportados códigos de formato.

```
Código de formato:

%%   um % literal
%a   nome abreviado do dia de semana da localidade (por exemplo, Sáb)
%A   nome completo do dia de semana na localidade (por exemplo, Sábado)
%b   nome abreviado do mês na localidade (por exemplo, Jan)
%B   nome completo do mês na localidade (por exemplo, Janeiro)
%c   data e hora na localidade (por exemplo, Sáb 08 Mar 2008 18:34:17 BRT)
%C   século; como %Y, mas omite os dois últimos dígitos (por exemplo, 21)
%d   dia do mês (por exemplo, 01)
%D   data no formato estado-unidense; o mesmo que %d/%m/%y
%e   dia do mês, preenchido com espaço; o mesmo que %_d
%F   data completa; o mesmo que %Y-%m-%d
%g   os últimos dois dígitos do ano do número ISO da semana (veja %G)
%G   ano do número ISO da semana ISO (veja %V); normalmente útil só com %V
%h   o mesmo que %b
%H   hora (00..23)
%I   hora (01..12)
%j   dia do ano (001..366)
%k   hora, com preenchimento de espaço ( 0..23); o mesmo que %_H
%l   hora, com preenchimento de espaço ( 1..12); o mesmo que %_I
%m   mês (01..12)
%M   minuto (00..59)
%n   um caractere de nova-linha
%N   nanosegundos (000000000..999999999)
%p   o equivalente na localidade para AM ou PM; em branco se desconhecido
%P   como %p, mas em minúsculas
%r   a hora no relógio de 12 horas na localidade (por exemplo, 11:11:04 PM)
%R   hora e minuto no estilo 24 horas; o mesmo que %H:%M
%s   segundos desde 1970-01-01 00:00:00 UTC
%S   segundo (00..60)
%t   uma tabulação
%T   as horas; o mesmo que %H:%M:%S
%u   dia da semana (1..7); 1 é segunda-feira
%U   número da semana no ano, sendo domingo o início da semana (00..53)
%V   número ISO da semana, sendo segunda-feira o início da semana (01..53)
%w   dia da semana (0..6); 0 é domingo
%W   número da semana no ano, sendo segunda-feira o início da semana (00..53)
%x   representação da data na localidade (por exemplo, 31/12/99)
%X   representação da hora na localidade (por exemplo, 23:13:48)
%y   os últimos dois dígitos do ano (00..99)
%Y   ano
%z   fuso horário numérico +hhmm (por exemplo, -0400)
```

**Exemplo:**
```
#!/bin/bash

source log.sh

log.format registro_msg "mensagem registrada às %H:%M:%S"
```
**Saída:**
```
script.sh: registro_msg: mensagem registrada às 13:59:19
```

### <a name="log.fatalf">func log.fatalf</a> ###
```
func log.fatalf <[log_t]struct> <[str]exp> ... => [str]
```

Finaliza o script com 'code' status exibindo o log com os atributos
de 'log_t', substituindo os caracteres de formato por 'exp' (opcional).


### <a name="log.fatal">func log.fatal</a> ###
```
func log.fatal <[log_t]struct> => [str]
```

Finaliza o script com 'code' status exibindo o log com os atributos
da estrutura 'log_t'.


### <a name="log.out">func log.out</a> ###
```
func log.out <[log_t]struct> => [str]
```

Exibe o log com os atributos da estrutura 'log_t'.

**Exemplo:**
```
#!/bin/bash

source log.sh

# Implementa 'log_t'
var meu_log log_t

# Define os atributos.
meu_log.msg = 'registrando mensagem de log.'
meu_log.flag = $LOG_SDATE   # data e hora no formato curto.
meu_log.code = 1            # código do log.

# Exibe o log
log.out meu_log
```
**Saída:**
```
script.sh: LOG: 08/02/2018 18:49:46: 1: registrando mensagem de log.
```

### <a name="log.outf">func log.outf</a> ###
```
func log.outf <[log_t]struct> <[str]exp> => [str]
```

Exibe o log com os atributos da estrutura 'log_t', substituindo
os caracteres de formato por 'exp' (opcional).

**Exemplo:**
```
#!/bin/bash

source log.sh

# Implementa 'log_t'
var info log_t

# Define a mensagem do log, acrescentando os caracteres de formato '%s'.
info.msg = "usuário '%s' conectou-se ao host '%s' no dia %s."
info.code = 2
info.flag = $LOG_HOUR

# Exibe o log substituindo os caracteres de formato contidos
# na mensagem pelos argumentos passados.
log.outf info 'josé' 'estacao01' 17
``` 
**Saída:**
```
script: LOG: 23:37:45: 2: usuário 'josé' conectou-se ao host 'estacao01' no dia 17.
```

### <a name="log.warn">func log.warn</a> ###
```
func log.warn <[log_t]struct> => [str]
```

Exibe o log com os atributos da estrutura 'log_t', retornando 'code' status


### <a name="log.warnf">func log.warnf</a> ###
```
func log.warnf <[log_t]struct> <[str]exp> ... => [str]
```

Exibe o log com os atributos da estrutura 'log_t' substituindo os caracteres de formato por 'exp' (opcional), retornando 'code' status


### <a name="log.file">func log.file</a> ###
```
func log.file <[logfile_t]struct>
```

Grava a estrutura 'logfile_t' no arquivo especificado em 'file'.

**Exemplo:**
```
#!/bin/bash

source log.sh

# Implementa 'logfile_t'
var info logfile_t

# Define os atributos
info.log.msg = "gravando arquivo de log"
info.log.code = 2
info.log.flag = $LOG_HOUR

# Define o arquivo.
info.file = '/tmp/evento.log'

# Gravando log
log.file info
```
**Saida:**
```
$ cat /tmp/evento.log 
script.sh: LOG: 23:46:48: 2: gravando arquivo de log
```

### <a name="log.filef">func log.filef</a> ###
```
func log.filef <[logfile_t]struct> <[str]exp> ...
```

Grava a estrutura 'logfile_t' no arquivo especificado em 'file', substituindo os caracteres de formato por 'exp' (opcional).