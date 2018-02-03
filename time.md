**Source:** [time.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/time.sh)
***
**Descrição:**

Implementa funções para chamada de data e hora do sistema.

***
|Estrutura|
|-|
|[st\_time](https://github.com/shellscriptx/bashsrc/wiki/time#struct-st\_time)|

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
|[time.month.string](https://github.com/shellscriptx/bashsrc/wiki/time#time.month.string)|-|-|
|[time.weekday](https://github.com/shellscriptx/bashsrc/wiki/time#time.weekday)|-|-|
|[time.weekday.string](https://github.com/shellscriptx/bashsrc/wiki/time#time.weekday.string)|-|-|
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

### <a name="st\_time">struct st_time</a> ###

|membro|Descrição|
|-|-|
|tm\_sec|Segundos|
|tm\_min|Minuto|
|tm\_hour|Horas|
|tm\_mday|Dia do mês|
|tm\_mon|Mês|
|tm\_year|Ano|
|tm\_wday|Dia da semana|
|tm\_yday|Dia do ano|
|tm\_isdst|Fuso horário|

### <a name="time.today">func time.today</a> ###
```
func time.today => [str]
```

Retorna uma representação da data e hora atual.


### <a name="time.gmtime">func time.gmtime</a> ###
```
func time.gmtime <[st_time]struct> <[uint]seconds>
```

Salva em 'datetime' a estrutura data e hora convertidos
a partir do tempo em segundos especificado em 'seconds'.

Membros da estrutura:

tm_sec    - Segundos (0-60)
tm_min    - Minutos (0-59)
tm_hour   - Horas	(0-23)
tm_mday   - Dia do mês (1-31)
tm_mon    - Mês (1-12)
tm_year   - Ano (1900)
tm_wday   - Dia da semana (0-6, domingo = 0)
tm_yday   - Dia do ano (0-365)
tm_isdst  - Fuso horário

Exemplo:

#!/bin/bash
source time.sh

# Salva em 'dt' a hora atual.
time.gmtime dt

# Exibindo os campos da hora.
echo 'Horas:' ${dt[tm_hour]}
echo 'Minutos:' ${dt[tm_min]}
echo 'Segundos:' ${dt[tm_sec]}

# FIM

$ ./datetime.sh
Horas: 11
Minutos: 52
Segundos: 57


### <a name="time.mtime">func time.mtime</a> ###
```
func time.mtime <[st_time]struct>
```

Converte a hora atual para um estrutura 'st_time'.


### <a name="time.localtime">func time.localtime</a> ###
```
func time.localtime <[uint]seconds> => [map]
```

Converte o tempo em segundos para uma estrutura datetime.

Exemplo:

#!/bin/bash
# script: datetime.sh

source time.sh

# Convertendo os segundos para a estrutura [map]datetime.
seg=$(time.time)
echo 'Segundos:' $seg
time.localtime dt $seg

echo 'Listando estrutura:'
map.list dt

# FIM

$ ./datetime.sh
Segundos: 1511404409
Listando estrutura:

tm_wday|4
tm_mon|11
tm_sec|29
tm_hour|0
tm_isdst|-0200
tm_min|33
tm_mday|23
tm_yday|327
tm_year|2017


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

Exemplo:

$ source time.sh
$ time.tzinfo 'Asia/Jerusalem'
Asia/Jerusalem|IL|+314650+0351326|+02:00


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


### <a name="time.month.string">func time.month.string</a> ###
```
func time.month.string => [str]
```

Retorna a nomenclatura que representa o mês atual.


### <a name="time.weekday">func time.weekday</a> ###
```
func time.weekday => [uint]
```

Retorna um inteiro positivo que indica o dia da semana
atual, representado pelo intervalo domingo=0 ... sábado=6.


### <a name="time.weekday.string">func time.weekday.string</a> ###
```
func time.weekday.string => [str]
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
qua dez 31 21:00:00 1969.


### <a name="time.ctime">func time.ctime</a> ###
```
func time.ctime => [str]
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
func time.asctime <[st_time]struct> => [str]
```

Converte a estrutura 'st_time' para string.


### <a name="time.isvalid">func time.isvalid</a> ###
```
func time.isvalid <[st_time]struct> => [bool]
```

Retorna 'true' se a data e hora contida na estrutura 'st_time' é valida, caso
contrário retorna 'false'.


### <a name="time.strftime">func time.strftime</a> ###
```
func time.strftime <[st_time]struct> <[str]format> => [str]
```

Converte a estrutura 'st_time' para o formato especificado em 'format'.

Códigos de formato:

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
