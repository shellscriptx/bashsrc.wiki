### Biblioteca: [time.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/time.sh)
***
### Descrição:

Implementa funções para chamada de data e hora do sistema.

***
### Funções/Tipos:

|Tipo|
|-|
|[time\_t](https://github.com/shellscriptx/bashsrc/wiki/time#struct-time\_t)|

|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[time.today](https://github.com/shellscriptx/bashsrc/wiki/time#time.today)|-|-|
|[time.gmtime](https://github.com/shellscriptx/bashsrc/wiki/time#time.gmtime)|-|-|
|[time.mtime](https://github.com/shellscriptx/bashsrc/wiki/time#time.mtime)|-|-|
|[time.localtime](https://github.com/shellscriptx/bashsrc/wiki/time#time.localtime)|-|-|
|[time.tznames](https://github.com/shellscriptx/bashsrc/wiki/time#time.tznames)|-|-|
|[time.tzinfo](https://github.com/shellscriptx/bashsrc/wiki/time#time.tzinfo)|-|-|
|[time.tzname](https://github.com/shellscriptx/bashsrc/wiki/time#time.tzname)|-|-|
|[time.tzgmtime](https://github.com/shellscriptx/bashsrc/wiki/time#time.tzgmtime)|-|-|
|[time.tztoday](https://github.com/shellscriptx/bashsrc/wiki/time#time.tztoday)|-|-|
|[time.now](https://github.com/shellscriptx/bashsrc/wiki/time#time.now)|-|-|
|[time.date](https://github.com/shellscriptx/bashsrc/wiki/time#time.date)|-|-|
|[time.hour](https://github.com/shellscriptx/bashsrc/wiki/time#time.hour)|-|-|
|[time.minute](https://github.com/shellscriptx/bashsrc/wiki/time#time.minute)|-|-|
|[time.second](https://github.com/shellscriptx/bashsrc/wiki/time#time.second)|-|-|
|[time.month](https://github.com/shellscriptx/bashsrc/wiki/time#time.month)|-|-|
|[time.month.str](https://github.com/shellscriptx/bashsrc/wiki/time#time.month.str)|-|-|
|[time.weekday](https://github.com/shellscriptx/bashsrc/wiki/time#time.weekday)|-|-|
|[time.weekday.str](https://github.com/shellscriptx/bashsrc/wiki/time#time.weekday.str)|-|-|
|[time.year](https://github.com/shellscriptx/bashsrc/wiki/time#time.year)|-|-|
|[time.yearday](https://github.com/shellscriptx/bashsrc/wiki/time#time.yearday)|-|-|
|[time.day](https://github.com/shellscriptx/bashsrc/wiki/time#time.day)|-|-|
|[time.time](https://github.com/shellscriptx/bashsrc/wiki/time#time.time)|-|-|
|[time.ctime](https://github.com/shellscriptx/bashsrc/wiki/time#time.ctime)|-|-|
|[time.tzset](https://github.com/shellscriptx/bashsrc/wiki/time#time.tzset)|-|-|
|[time.tzreset](https://github.com/shellscriptx/bashsrc/wiki/time#time.tzreset)|-|-|
|[time.asctime](https://github.com/shellscriptx/bashsrc/wiki/time#time.asctime)|-|-|
|[time.isvalid](https://github.com/shellscriptx/bashsrc/wiki/time#time.isvalid)|-|-|
|[time.strftime](https://github.com/shellscriptx/bashsrc/wiki/time#time.strftime)|-|-|
|[time.format](https://github.com/shellscriptx/bashsrc/wiki/time#time.format)|-|-|
> 'S' é o identificador da variável implementada.
***
### <a name="time\_t">struct time_t</a> ###

|membro|Tipo|Descrição|
|-|-|-|
|tm\_sec|uint|Segundos|
|tm\_min|uint|Minuto|
|tm\_hour|uint|Horas|
|tm\_mday|uint|Dia do mês|
|tm\_mon|uint|Mês|
|tm\_year|uint|Ano|
|tm\_wday|uint|Dia da semana|
|tm\_yday|uint|Dia do ano|
|tm\_isdst|zone|Fuso horário|

### <a name="time.today">func time.today</a> ###
```
func time.today => [str]
```

Retorna uma representação da data e hora atual.

### <a name="time.gmtime">func time.gmtime</a> ###
```
func time.gmtime <[time_t]struct> <[uint]seconds>
```

Salva em 'struct' a data e hora convertidos a partir do tempo em segundos especificado em 'seconds'.

**Exemplo:**

```
#!/bin/bash

source struct.sh
source time.sh

var hora struct_t

# Define o tipo 'time_t' para estrutura 'hora'.
hora.__typedef__ time_t

# Salva a hora atual.
time.gmtime hora $(time.time)

# Exibir
echo "Hora: $(hora.tm_hour)"
echo "Minuto: $(hora.tm_min)"
echo "Segundos: $(hora.tm_sec)"
```
**Saída:**
```
Hora: 11
Minuto: 51
Segundos: 12
```

### <a name="time.mtime">func time.mtime</a> ###
```
func time.mtime <[time_t]struct>
```

Converte a hora atual para 'struct'.

### <a name="time.localtime">func time.localtime</a> ###
```
func time.localtime <[time_t]struct> <[uint]seconds>
```

Converte o tempo em segundos para uma estrutura 'time_t'.

### <a name="time.tznames">func time.tznames</a> ###
```
func time.tznames => [timezones]
```

Retorna uma lista iterável contendo nomes de fuso horários
suportados pelo sistema.


### <a name="time.tzinfo">func time.tzinfo</a> ###
```
func time.tzinfo <[str]tzname> => [tzname|cc|coord|utc]
```

Retorna informações sobre 'tzname' no formato:
Nome do fuso horário, código do país, coordenadas e fuso horário.

**Exemplo:**
```
source time.sh
time.tzinfo 'Asia/Jerusalem'
```
**Saída:**
```
Asia/Jerusalem|IL|+314650+0351326|+02:00
```

### <a name="time.tzname">func time.tzname</a> ###
```
func time.tzname => [tzname]
```

Retorna o nome do fuso horário atual do sistema.

### <a name="time.tzgmtime">func time.tzgmtime</a> ###
```
func time.tzgmtime <[struct]name> <[str]tzname>
```

O mesmo que 'time.gmtime', porém salva a estrutura de hora e data
do fuso horário especificado em 'tzname'.


### <a name="time.tztoday">func time.tztoday</a> ###
```
func time.tztoday <[str]tzname> => [str]
```

Retorna a hora e data atual do fuso horário especificado.

### <a name="time.now">func time.now</a> ###
```
func time.now => [str]
```

Retorna a hora atual no formato HH:MM:SS


### <a name="time.date">func time.date</a> ###
```
func time.date => [str]
```

Retorna a data atual no formato dd/mm/yyyy


### <a name="time.hour">func time.hour</a> ###
```
func time.hour => [uint]
```

Retorna um inteiro positivo representando a hora.


### <a name="time.minute">func time.minute</a> ###
```
func time.minute => [uint]
```

Retorna um inteiro positivo representando os minutos.


### <a name="time.second">func time.second</a> ###
```
func time.second => [uint]
```

Retorna um inteiro positivo representando os segundos.


### <a name="time.month">func time.month</a> ###
```
func time.month => [uint]
```

Retorna um inteiro positivo que indica o mês atual,
representado pelo intervalo: janeiro=1 ... dezembro=12


### <a name="time.month.str">func time.month.str</a> ###
```
func time.month.str => [str]
```

Retorna a nomenclatura que representa o mês atual.


### <a name="time.weekday">func time.weekday</a> ###
```
func time.weekday => [uint]
```

Retorna um inteiro positivo que indica o dia da semana
atual, representado pelo intervalo domingo=0 ... sábado=6.


### <a name="time.weekday.str">func time.weekday.str</a> ###
```
func time.weekday.str => [str]
```

Retorna a nomenclatura que representa dia da semana atual.


### <a name="time.year">func time.year</a> ###
```
func time.year => [uint]
```

Retorna um inteiro positivo que indica o ano atual.


### <a name="time.yearday">func time.yearday</a> ###
```
func time.yearday => [uint]
```

Retorna um inteiro positivo que indica o dia do ano,
representado pelo intervalo 0..365


### <a name="time.day">func time.day</a> ###
```
func time.day => [uint]
```

Retorna um inteiro positivo que indica o dia do mês,
representado pelo intervalo 1..31


### <a name="time.time">func time.time</a> ###
```
func time.time => [uint]
```

Retorna um inteiro positivo representando os segundos desde:
00:00:00 de 1 de janeiro de 1970 (Hora Universal Sincronizada - UTC)


### <a name="time.ctime">func time.ctime</a> ###
```
func time.ctime <[uint]seconds> => [str]
```

Converte o tempo em segundos para uma string data e hora local.


### <a name="time.tzset">func time.tzset</a> ###
```
func time.tzset <[str]tzname>
```

Define o fuso horário especificado em 'tzname'.


### <a name="time.tzreset">func time.tzreset</a> ###
```
func time.tzreset
```

Restaura o fuso horário padrão do sistema.


### <a name="time.asctime">func time.asctime</a> ###
```
func time.asctime <[time_t]struct> => [str]
```

Converte a estrutura 'time_t' para string.


### <a name="time.isvalid">func time.isvalid</a> ###
```
func time.isvalid <[time_t]struct> => [bool]
```

Retorna 'true' se a data e hora contida na estrutura 'time_t' é valida, caso
contrário retorna 'false'.


### <a name="time.strftime">func time.strftime</a> ###
```
func time.strftime <[time_t]struct> <[str]format> => [str]
```

Converte a estrutura 'time_t' para o formato especificado em 'format'.

Códigos de formato:
```
%a - nome do dia da semana abreviado.
%A - nome do dia da semana completo.
%b - nome do mês abreviado.
%B - nome do mês completo.
%c - data e Hora local.
%d - dia do mês.
%m - mês.
%y - último dois digitos do ano.
%Y - ano.
%H - hora (00..23)
%I - hora (01..12)
%M - minuto (00..59)
%S - segundos (00..59)
%j - dia do ano (001...366)
%w - dia da semana (1..7)
%z - fuso horário.
```

**Exemplo:**
```
#!/bin/bash

source struct.sh
source time.sh

var hora struct_t

# Define o tipo 'time_t' para estrutura 'hora'.
hora.__typedef__ time_t

# Salva a hora atual.
time.gmtime hora $(time.time)

# Exibe o texto interpretando as flags de formatação data/hora.
time.strftime hora "São exatamente %H:%M:%S do dia %d de %B de %Y"
```

**Saída:**
```
São exatamente 12:03:37 do dia 03 de February de 2018
```

### <a name="time.format">func time.format</a> ###
```
func time.format <[str]format> <[uint]seconds> => [str]
```
Retorna uma string substituindo os códigos de formatação contidos em `format` pela data e hora convertidas de `seconds`.

```
Código de formato:

%a - nome do dia da semana abreviado.
%A - nome do dia da semana completo.
%b - nome do mês abreviado.
%B - nome do mês completo.
%c - data e Hora local.
%d - dia do mês.
%m - mês.
%y - último dois digitos do ano.
%Y - ano.
%H - hora (00..23)
%I - hora (01..12)
%M - minuto (00..59)
%S - segundos (00..59)
%j - dia do ano (001...366)
%w - dia da semana (1..7)
%z - fuso horário.
```

**Exemplo:**
```
#!/bin/bash

source time.sh

time.format "Hora atual: %H:%M:%S" $(time.time)
```
**Saída:**
```
Hora atual: 16:12:42
```