### Biblioteca: [ps.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/ps.sh)
***
### Descrição:

Implementa funções para leitura de estatísticas de processos em execução no sistema.

***
|Tipo|
|-|
|[ps_t](https://github.com/shellscriptx/bashsrc/wiki/ps#struct-ps_t)|
|[psio_t](https://github.com/shellscriptx/bashsrc/wiki/ps#struct-psio_t)|
|[psstat_t](https://github.com/shellscriptx/bashsrc/wiki/ps#struct-psstat_t)|
|[pid_t](https://github.com/shellscriptx/bashsrc/wiki/ps#struct-pid_t)|
***
### <a name="ps\_t">struct ps_t</a> ###

|Membro|Tipo|Descrição|
|-|-|-|
|pid|uint|Identificação do processo.|
|comm|str|Nome do executável. (max. 15 caracteres).|
|name|str|Arquivo binário.|
|exe|str|Caminho completo do binário.|
|cwd|str|Diretório atual de trabalho do processo.|
|cmd|str|Contém a linha de comando completa para o processo, a menos que todo o processo tenha sido transferido para a área de troca (swap), ou seja um processo zumbi.|
***
### <a name="psio\_t">struct psio_t</a> ###

|Membro|Tipo|Descrição|
|-|-|-|
|rchar|uint|Número de bytes lidos.|
|wchar|uint|Número de bytes gravados.|
|syscr|uint|Número de tentativas de leitura do sistema.|
|syscw|uint|Número de tentativas de gravação do sistema.
|rbytes|uint|Número de bytes lidos a cada chamada do processo.|
|wbytes|uint|Número de bytes gravados a cada chamada do processo.|
|cwbytes|uint|Bytes truncados.|
***
### <a name="psstat\_t">struct psstat_t</a> ###

|Membro|Tipo|Descrição|
|-|-|-|
|pid|uint|Identificação do processo.|
|comm|str|Nome do executável.|
|state|char|Um caracter da cadeia "RSDZT" onde R é em execução, S é dormindo em uma espera por interrupção, D aguardando em uma espera que não pode ser interrompida ou em área de troca, Z é um zumbi e T significa paralisado (em um sinal) ou rastreado.
|ppid|int|O PID do processo pai.|
|pgrp|int|O ID do grupo do processo.|
|session|int|O ID da sessão do processo.|
|tty|int|O tty que o processo usa.|
|tpgid|int|A ID do grupo do processo que atualmente detém o tty no qual o processo está conectado.|
|flags|uint|Os indicadores do processo.|
|minflt|uint|O número de pequenos erros do processo, aqueles que não requerem a carga de páginas de memória a partir do disco.|
|cminflt|uint|O número de erros menores do processo e de seus processos filhos.|
|majflt|uint|O número de erros maiores do processo, aqueles que requerem a carga de páginas de memória a partir do disco.|
|cmajflt|uint|O número de erros maiores do processo e de seus processos filhos.|
|utime|int|O número de ciclos do processador que o processo tem previsto em modo usuário.|
|stime|int|O número de ciclos do processador que o processo tem previsto em modo kernel.|
|cutime|int|O número de ciclos do processador que o processo e seus filhos têm previstos em modo usuário.|
|cstime|int|O número de ciclos do processador que o processo e seus filhos têm previstos em modo kernel.|
|priority|int|O valor padrão acrescido de 15. O valor nunca é negativo no kernel.|
|nice|int|
|threads|uint|
|itrealvalue|uint|O tempo (em ciclos do processador) antes que o próximo SIGALRM seja enviado para o processo relativo a um intervalo de tempo.|
|starttime|uint|Tempo, em ciclos do processador, que o processo iniciou após o sistema ser iniciado.|
|vsize|uint|Tamanho da memória virtual.|
|rss|uint|Tamanho do conjunto residente: número de páginas que o processo tem na memória real, menos 3 para uso administrativo. Estas são as páginas que contêm texto, dados ou espaço da pilha, não incluindo páginas que foram carregadas de acordo com a demanda ou que foram para a área de troca.|
|rlim|uint|Limite em bytes do rss do processo.|
|startcode|uint|O endereço acima do qual o texto do  programa deve ser executado.|
|endcode|uint|O endereço abaixo do qual o texto do programa deve ser executado.|
|startstack|uint|O endereço de início da pilha.|
|kstkesp|uint|O valor atual de esp (ponteiro da pilha com 32 bits), conforme encontrado na pilha de páginas do kernel para o processo.|
|kstkeip|uint|EIP atual (ponteiro da instrução com 32 bits).|
|signal|int|O mapa de bits dos sinais pendentes (normalmente zero).|
|blocked|int|O mapa de bits dos sinais bloqueados (normalmente 0, 2 para ambientes de trabalho).
|sigignore|int|O mapa de bits dos sinais ignorados.|
|sigcatch|int|O mapa de bits de sinais recebidos.|
|wchan|uint|Este é o canal no qual o processo fica esperando. Este é o endereço da chamada ao sistema, e pode ser analisada em uma lista de nomes, caso se necessite de um nome textual.|
|nswap|uint|Número de páginas de troca.|
|cnswap|uint|Número de páginas de troca de processos filhos.|
|exit_signal|int|Sinal enviado ao processo pai antes de morrer.|
|processor|int|O número de CPU's executados anteriormente.|
|rt_priority|uint|Prioridade de programação em tempo real, um número no intervalo de 1 a 99 para processos agendados em uma política em tempo real, ou 0 para processos não em tempo real.|
|policy|uint|Política de agendamento.|
|delayacct_blkio_ticks|uint|Atraso de blocos de I/O a cada clock.|
|guest_time|uint|Tempo do convidado do processo.|
|cguest_time|int|Tempo de convidado do processo a cada clock.|
|start_data|uint|Endereço de inicialização do processo.|
|end_data|uint|Endereço de finalização do processo.|
|start_brk|uint|Endereço da pilha do programa que pode ser expandida com (brk).|
|arg_start|uint|Endereço inicial dos argumentos da linha de comando argv.|
|arg_end|uint|Endereço final dos argumentos da linha de comando argv.|
|env_start|uint|Endereço inicial do ambiente do programa.|
|env_end|uint|Endereço final do ambiente do programa.|
|exit_code|int|O status de saída do thread no formulário informado por wait-pid (2).|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[ps.getallpids](https://github.com/shellscriptx/bashsrc/wiki/ps#ps.getallpids)|-|-|
|[ps.pidof](https://github.com/shellscriptx/bashsrc/wiki/ps#ps.pidof)|-|-|
|[ps.proc](https://github.com/shellscriptx/bashsrc/wiki/ps#ps.proc)|pid_t|S.proc|
|[ps.io](https://github.com/shellscriptx/bashsrc/wiki/ps#ps.io)|pid_t|S.io|
|[ps.mmap](https://github.com/shellscriptx/bashsrc/wiki/ps#ps.mmap)|pid_t|S.mmap|
|[ps.stats](https://github.com/shellscriptx/bashsrc/wiki/ps#ps.stats)|pid_t|S.stats|
> 'S' é o identificador da variável implementada.
***
### <a name="ps.getallpids">func ps.getallpids</a> ###
```
func ps.getallpids => [uint]
```

Retorna uma lista iterável contendo o pid de todos os
processos em execução.


### <a name="ps.pidof">func ps.pidof</a> ###
```
func ps.pidof <[str]procname> => [uint]
```

Retorna o pid do processo apontado por 'procname'.


### <a name="ps.proc">func ps.proc</a> ###
```
func ps.proc <[uint]pid> <[ps_t]buf> => [bool]
```

Obtem os atributos do 'pid' e salva na estrutura apontada por 'buf'.

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source ps.sh

# Implementa.
var info ps_t

# Pega o pid do processo.
pid=$(ps.pidof gedit)

# Salva na estrutura as informações do 'pid'.
ps.proc $pid info

# Informações
echo 'pid:'  $(info.pid)
echo 'comm:' $(info.comm)
echo 'name:' $(info.name)
echo 'exe: ' $(info.exe)
echo 'cwd: ' $(info.cwd)
echo 'cmd: ' $(info.cmd)
```
**Saída:**
```
pid: 10648
comm: gedit
name: gedit
exe:  /usr/bin/gedit
cwd:  /home/shaman
cmd:  gedit
```
### <a name="ps.io">func ps.io</a> ###
```
func ps.io <[uint]pid> <[psio_t]buf> => [bool]
```

Salva as estatísticas de leitura e escrita do processo 
na estrutura apontada por 'buf'.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source ps.sh

# Implementa.
var tg psio_t

# Pega o pid do processo.
pid=$(ps.pidof Telegram)

# Lê o I/O do pid.
ps.io $pid tg

# Informação.
echo -e 'Processo: Telegram\n'
echo -e 'Bytes:\n'
echo 'Leitura: ' $(tg.rchar)
echo 'Gravação: ' $(tg.wchar)
```
**Saída:**
```
Processo: Telegram

Bytes:

Leitura:  5345507
Gravação:  58862699
```
### <a name="ps.mmap">func ps.mmap</a> ###
```
func ps.mmap <[uint]pid> <[array]buf> => [bool]
```

Mapeia os atributos de acesso do 'pid' na memória e salva no array apontado por 'buf'.

Os elementos são armazenados em um array indexado, sendo um endereçamento por vetor no seguinte formato:

`address|perms|offset|dev|inode|pathname`

**Exemplo:**
```bash
#!/bin/bash

source builtin.sh
source ps.sh

# Pega o pid do processo.
pid=$(ps.pidof Telegram)


# Inicializa o array
map=()

# Salva os mapeamentos da memória no array 'map'.
ps.mmap $pid map

# Listando os elementos salvos.
for mem in ${map[@]}; do
    echo "$mem"
done
```
**Saida:**
```
00400000-0549e000|r-xp|00000000|08:22|789364|/opt/Telegram/Telegram
0569e000-05782000|r--p|0509e000|08:22|789364|/opt/Telegram/Telegram
05782000-057b7000|rw-p|05182000|08:22|789364|/opt/Telegram/Telegram
...
```
### <a name="ps.stats">func ps.stats</a> ###
```
func ps.stats <[uint]pid> <[psstat_t]buf> => [bool]
```

Lê as estatíticas e propriedades do processo referênciado por 'pid' e salva na
estrutura apontada por 'buf'.
