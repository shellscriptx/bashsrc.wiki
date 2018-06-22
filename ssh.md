### Biblioteca: [ssh.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/ssh.sh)

***
### Descrição:

Implementa funções para copiar, enviar comandos e executar scripts em hosts remotos via ssh.

***

|Tipo|
|-|
|[ssh_config_t](https://github.com/shellscriptx/bashsrc/wiki/ssh#struct-ssh_config_t)|
|ssh_t|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[ssh.connect](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect)|ssh_t|S.connect|
|[ssh.connect_ex](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect_ex)|ssh_t|S.connect_ex|
|[ssh.shell](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshshell)|ssh_t|S.shell|
|[ssh.exec](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshexec)|ssh_t|S.exec|
|[ssh.upload](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshupload)|ssh_t|S.upload|
|[ssh.download](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshdownload)|ssh_t|S.download|
|[ssh.close](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshclose)|ssh_t|S.close|
> 'S' é o identificador da variável.
***
### struct ssh_config_t

Estrutura de configurações avançadas para conexão ssh.

Para informações detalhadas de opções e valores possíveis consulte a documentação: `ssh_config(5)`.

|Membro|Tipo|Descrição|
|-|-|-|
|user|str|-|
|pass|str|-|
|host|str|-|
|port|uint|-|
|forward_auth|bool|-|
|bind_address|str|-|
|log_file|str|-|
|config_file|str|-|
|add_keys_to_agent|flag|-|
|address_family|flag|-|
|batch_mode|flag|-|
|canonical_domains|str|-|
|canonicalize_fallback_local|flag|-|
|canonicalize_hostname|flag|-|
|canonicalize_max_dots|uint|-|
|canonicalize_permitted_cnames|str|-|
|cetificate_file|file|-|
|challenge_response_authentication|flag|-|
|check_host_ip|flag|-|
|ciphers|str|-|
|clear_all_forwardings|flag|-|
|escape_char|str|-|
|compression|flag|-|
|compression_level|uint|-|
|connection_attempts|uint|-|
|connect_timeout|uint|-|
|control_master|flag|-|
|control_path|path|-|
|control_persist|flag|-|
|dynamic_forward|str|-|
|enable_ssh_keysing|flag|-|
|exit_on_forward_failure|flag|-|
|finger_print_hash|flag|-|
|forward_agent|flag|-|
|forward_x11|flag|-|
|forward_x11_timeout|uint|-|
|forward_x11_trusted|flag|-|
|gateway_ports|flag|-|
|global_known_hosts_file|str|-|
|gssapi_authentication|flag|-|
|gssapi_key_exchange|flag|-|
|gssapi_client_identity|str|-|
|gssapi_server_identity|str|-|
|gssapi_delegate_credentials|flag|-|
|gssapi_renewal_forces_rekey|flag|-|
|gssapi_trust_dns|flag|-|
|hash_known_hosts|flag|-|
|host_based_authentication|flag|-|
|host_based_key_types|str|-|
|host_key_algorithms|str|-|
|host_key_alias|str|-|
|hostname|str|-|
|identities_only|flag|-|
|identity_agent|str|-|
|identity_file|file|-|
|ignore_unknown|str|-|
|include|str|-|
|ip_qos|flag|-|
|kbd_interactive_authentication|flag|-|
|kbd_interactive_devices|flag|-|
|kex_algorithms|str|-|
|local_command|str|-|
|local_forward|str|-|
|log_level|flag|-|
|macs|str|-|
|no_host_authentication_for_local_host|flag|-|
|number_of_password_prompts|uint|-|
|password_authentication|flag|-|
|permit_local_command|flag|-|
|pkcs11_provider|str|-|
|preferred_authentications|str|-|
|proxy_command|str|-|
|proxy_jump|str|-|
|proxy_use_fdpass|flag|-|
|pubkey_accepted_key_types|str|-|
|pubkey_authentication|flag|-|
|rekey_limit|str|-|
|remote_forward|str|-|
|remote_command|str|-|
|request_tty|flag|-|
|revoked_host_keys|str|-|
|send_env|str|-|
|server_alive_count_max|uint|-|
|server_alive_interval|uint|-|
|stream_local_bind_mask|oct|-|
|stream_local_bind_unlink|str|-|
|strict_host_key_checking|flag|-|
|tcp_keep_alive|flag|-|
|tunnel|flag|-|
|tunnel_device|str|-|
|update_host_keys|flag|-|
|use_privileged_port|flag|-|
|user_known_hosts_file|str|-|
|verify_host_key_dns|flag|-|
|visual_host_key|flag|-|
|xauth_location|file|-|
***
## func ssh.connect_ex

Inicializa uma sessão ssh com configurações personalizadas.

```
func ssh.connect_ex <[ssh_t]session> <[ssh_config_t]config> => [bool]
```

|Parâmetro|Tipo|Descrição|
|-|-|-|
|<_session_>|ssh_t|Variável implementada.|
|<_config_>|[ssh_config_t](https://github.com/shellscriptx/bashsrc/wiki/ssh#struct-ssh_config_t)|Estrutura contendo as opções avançadas.|

#### Exemplo: (ssh.connect_ex)
```bash
#!/bin/bash

source builtin.sh
source ssh.sh

# Implementa
var cliente ssh_t
var config ssh_config_t

# Configurações da conexão.
config.host = '192.168.10.45'   # Host
config.port = 2222              # Porta de conexão
config.user = 'usuario'         # Usuário
config.pass = 'minha_senha'     # Senha
config.connect_timeout = 10     # Tempo limite
config.connection_attempts = 2  # Número de tentativas

# Inicializa a sessão com as configurações especificadas em 'config'
cliente.connect_ex config

# Executando os comandos na sessão.
cliente.shell 'echo "Host:" $(hostname); who'

# Fecha a sessão
cliente.close
```
**Saída:**
```
Host: debiansrv
shaman     tty7         2018-06-21 12:38 (:0)
usuario    pts/1        2018-06-21 14:52 (192.168.10.45)
```
## func ssh.connect

Inicializa uma sessão ssh.

```
func ssh.connect <[ssh_t]session> <[str]host> <[str]user> <[str]password> => [bool]
```

|Parâmetro|Tipo|Descrição|
|-|-|-|
|<_session_>|ssh_t|Variável implementada.|
|<_host_>|str|Nome ou endereço do host de destino.|
|<_user_>|str|Nome do usuário remoto.|
|<_password_>|str|Senha.|

#### Exemplo: (ssh.connect)
```bash
#!/bin/bash

source builtin.sh
source ssh.sh

# Implementa
var cliente ssh_t

# Inicializa a sessão
cliente.connect '192.168.10.45' 'usuario' 'minha_senha'

# Executando multiplos comandos.
# Cria o arquivo 'info.txt' no 'home' do usuário do host
# remoto, anexando as informações geradas.
cliente.shell 'date > info.txt'
cliente.shell 'echo $HOSTNAME >> info.txt'
cliente.shell 'id >> info.txt'

# Exibindo o contéudo.
cliente.shell 'cat info.txt'

# Fecha sessão
cliente.close
```
**Saída:**
```
Thu Jun 21 15:11:23 UTC 2018
debiansrv
uid=1000(usuario) gid=1000(usuario) groups=1000(usuario)
```
## func ssh.shell

Inicia um shell não interativo executando a lista de comandos no host remoto.

```
func ssh.shell <[ssh_t]session> <[str]commands> => [bool]
```

|Parâmetro|Tipo|Descrição|
|-|-|-|
|<_session_>|ssh_t|Sessão ssh ativa. (veja: [ssh.connect](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect) ou [ssh.connect_ex](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect_ex))|
|<_commands_>|str|Lista de comandos válidos a serem executados.|

## func ssh.exec

Executa o script local no host remoto.

```
func ssh.exec <[ssh_t]session> <[file]script> => [bool]
```

|Parâmetro|Tipo|Descrição|
|-|-|-|
|<_session_>|ssh_t|Sessão ssh ativa. (veja: [ssh.connect](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect) ou [ssh.connect_ex](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect_ex))|
|<_script_>|file|Script local a ser executado.|

#### Exemplo: (ssh.exec)

O script abaixo cria um pasta no home do usuário chamada 'docs' e gera 3 arquivos contendo a data, nome da máquina e o tempo de execução do sistema que posteriormente é exibido na tela o conteúdo de cada um.

script: `criar_arquivos.sh`

```bash
#!/bin/bash

# Criando diretório.
mkdir -p ~/docs

# Acessa o diretório criado.
cd ~/docs

# Criando arquivos.
date > arq1.txt
hostname > arq2.txt
uptime  > arq3.txt

# Listando os arquivos do diretório.
ls -l .

# Exibindo o contéudo.
echo -e '\nConteúdo:\n'
echo 'arq1.txt ->' $(< arq1.txt)
echo 'arq2.txt ->' $(< arq2.txt)
echo 'arq3.txt ->' $(< arq3.txt)
```

**Código:**

```bash
#!/bin/bash

source builtin.sh
source ssh.sh

# Implementa
var cliente ssh_t

# Inicializa a sessão
cliente.connect '192.168.10.45' 'usuario' 'minha_senha'

# Executa o script no host remoto.
cliente.exec '/home/shaman/criar_arquivos.sh'

# Fecha a sessão
cliente.close
```

**Saída:**
```
total 3
-rw-rw-r-- 1 usuario usuario 29 Jun 22 14:41 arq1.txt
-rw-rw-r-- 1 usuario usuario  8 Jun 22 14:41 arq2.txt
-rw-rw-r-- 1 usuario usuario 69 Jun 22 14:41 arq3.txt

Conteúdo:

arq1.txt -> Fri Jun 22 14:41:16 UTC 2018
arq2.txt -> debiansrv
arq3.txt -> 14:41:16 up 1 day, 2:04, 2 users, load average: 0.00, 0.01, 0.00
```

## func ssh.upload

Envia um diretório/arquivo local para o diretório do host remoto.

```
func ssh.upload <[ssh_t]session> <[path]source> <[str]destination> <[bool]recursive> => [bool]
```

|Parâmetro|Tipo|Descrição|
|-|-|-|
|<_session_>|ssh_t|Sessão ssh ativa. (veja: [ssh.connect](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect) ou [ssh.connect_ex](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect_ex))|
|<_source_>|path|Diretório/arquivo local a ser enviado.|
|<_destination_>|str|Diretório remoto.|
|<_recursive_>|bool|Habilita cópia recursiva para diretórios.|

#### Exemplo: (ssh.upload)

```bash
#!/bin/bash

source builtin.sh
source ssh.sh

# Implementa
var cliente ssh_t

# Inicializa a sessão
cliente.connect '192.168.10.45' 'usuario' 'minha_senha'

# Envia o script 'shradio.sh' contido na pasta local 'shell'
# para o home do usuário '~'.
cliente.upload '/home/shaman/scripts/shell/shradio.sh' '~' false

# Enviando a pasta completa.
cliente.upload '/home/shaman/scripts/shell' '~' true # modo recursivo.

# Verificando.
cliente.shell 'ls -l ~/shradio.sh'
cliente.shell 'ls -l ~/shell'

# Fecha a sessão
cliente.close
```

**Saída:**

```
-rwxrwxr-x 1 usuario usuario 8332 Jun 22 15:00 /home/usuario/shradio.sh
total 12
drwxrwxr-x 3 usuario usuario   120 Jun 22 15:00 Arvore-de-Natal
-rwxrwxr-x 1 usuario usuario  2904 Jun 22 15:00 askwiki.sh
-rwxrwxr-x 1 usuario usuario  2211 Jun 22 15:00 count_file.sh
-rwxrwxr-x 1 usuario usuario  3723 Jun 22 15:00 dnd-infofile.sh
-rwxrwxr-x 1 usuario usuario  4658 Jun 22 15:00 downtube.sh
-rwxrwxr-x 1 usuario usuario 11982 Jun 22 15:00 ecron.sh
-rwxrwxr-x 1 usuario usuario  1682 Jun 22 15:00 feliznatal.sh
-rwxrwxr-x 1 usuario usuario  7365 Jun 22 15:00 netfile.sh
-rwxrwxr-x 1 usuario usuario  4092 Jun 22 15:00 orgfile.sh
-rwxrwxr-x 1 usuario usuario  8244 Jun 22 15:00 scanport.sh
-rwxrwxr-x 1 usuario usuario 38974 Jun 22 15:00 shexec.sh
-rwxrwxr-x 1 usuario usuario  8332 Jun 22 15:00 shradio.sh
```
## func ssh.download

Baixa o diretório/arquivo remoto para o caminho especificado.

```
func ssh.download <[ssh_t]session> <[str]source> <[path]destination> <[bool]recursive> => [bool]
```

|Parâmetro|Tipo|Descrição|
|-|-|-|
|<_session_>|ssh_t|Sessão ssh ativa. (veja: [ssh.connect](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect) ou [ssh.connect_ex](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect_ex))|
|<_source_>|str|Diretório remoto a ser baixado.|
|<_destination_>|path|Diretório local onde o diretório/arquivo será salvo.|
|<_recursive_>|bool|Habilita cópia recursiva para diretórios.|

## func ssh.close

Fecha a sessão ssh.

```
func ssh.close <[ssh_t]session> => [bool]
```

|Parâmetro|Tipo|Descrição|
|-|-|-|
|<_session_>|ssh_t|Sessão ssh ativa. (veja: [ssh.connect](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect) ou [ssh.connect_ex](https://github.com/shellscriptx/bashsrc/wiki/ssh#func-sshconnect_ex))|