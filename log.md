### Biblioteca: [log.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/log.sh)
***
### Descrição:

Implementa funções para registro de log's.

***
### Tipos:

|Tipo|
|-|
|[log_t](https://github.com/shellscriptx/bashsrc/wiki/error#struct-log_t)|
|[logfile_t](https://github.com/shellscriptx/bashsrc/wiki/error#struct-logfile_t)|

### Constantes:

|Nome|Valor|Descrição|
|-|-|-|
|LOG_LDATE|1|Data e hora no formato longo.|
|LOG_SDATE|2|Data e hora no formato curto.|
|LOG_HOUR|3|Hora do formato '%H:%M:%S'.|
|LOG_DATE|4|Data no formato '%d/%m/%Y'.|
|LOG_LONG|5|Representação curta de data e hora no formato: 'ddmmYYhhmmss'.|
|LOG_SECS|6|Segundos decorridos desde '1970-01-01 00:00:00'.|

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


 