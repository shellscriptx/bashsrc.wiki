### Biblioteca: [ssh.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/ssh.sh)

***
### Descrição:

Implementa funções para copiar, enviar comandos e executar scripts em hosts remotos via ssh.

***

|Tipo|
|-|
|[ssh_config_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-ssh_config_t)|
|ssh_t|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[ssh.connect](https://github.com/shellscriptx/bashsrc/wiki/net#func-sshconnect)|ssh_t|S.connect|
|[ssh.connect_ex](https://github.com/shellscriptx/bashsrc/wiki/net#func-sshconnect_ex)|ssh_t|S.connect_ex|
|[ssh.shell](https://github.com/shellscriptx/bashsrc/wiki/net#func-sshshell)|ssh_t|S.shell|
|[ssh.exec](https://github.com/shellscriptx/bashsrc/wiki/net#func-sshexec)|ssh_t|S.exec|
|[ssh.copy](https://github.com/shellscriptx/bashsrc/wiki/net#func-sshcopy)|ssh_t|S.copy|
|[ssh.close](https://github.com/shellscriptx/bashsrc/wiki/net#func-sshclose)|ssh_t|S.close|
> 'S' é o identificador da variável.
***
### struct ssh_config_t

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
```
func ssh.connect_ex <[ssh_t]session> <[ssh_config_t]config> => [bool]
```
Inicializa 'session' com as configurações definidas na estrutura apontada por 'config'.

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
```
**Saída:**
```
Host: debianserv
shaman     tty7         2018-06-21 12:38 (:0)
usuario    pts/1        2018-06-21 14:52 (192.168.10.45)
```
## func ssh.connect
```
func ssh.connect <[ssh_t]session> <[str]host> <[str]user> <[str]password> => [bool]
```
Inicializa a sessão com as definições de 'host' e 'autenticação' especificadas.

#### Exemplo: (ssh.connect)
```bash
#!/bin/bash

source builtin.sh
source ssh.sh

# Implementa
var cliente ssh_t

# Inicializa a sessão
cliente.connect '192.168.25.12' 'teste' '123'


# Executando multiplos comandos.
# Cria o arquivo 'info.txt' no 'home' do usuário do host
# remoto, anexando as informações geradas.
cliente.shell 'echo $HOSTNAME >> info.txt'
cliente.shell 'date >> info.txt'
cliente.shell 'ping -c4 google.com.br >> info.txt'

# Exibindo o contéudo.
cliente.shell 'cat info.txt'

# Fecha sessão
cliente.close
```
**Saída:**
```
debiansrv
Thu Jun 21 15:08:47 UTC 2018
PING google.com.br(2800:3f0:4004:806::2003 (2800:3f0:4004:806::2003)) 56 data bytes
64 bytes from 2800:3f0:4004:806::2003 (2800:3f0:4004:806::2003): icmp_seq=1 ttl=54 time=9.32 ms
64 bytes from 2800:3f0:4004:806::2003 (2800:3f0:4004:806::2003): icmp_seq=2 ttl=54 time=33.7 ms
64 bytes from 2800:3f0:4004:806::2003 (2800:3f0:4004:806::2003): icmp_seq=3 ttl=54 time=56.8 ms
64 bytes from 2800:3f0:4004:806::2003 (2800:3f0:4004:806::2003): icmp_seq=4 ttl=54 time=5.70 ms

--- google.com.br ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3001ms
rtt min/avg/max/mdev = 5.707/26.408/56.813/20.613 ms
```
## func ssh.shell
```
func ssh.shell <[ssh_t]session> <[str]commands> => [bool]
```
Executa 'commands' na sessão ativa apontada por 'session'.

## func ssh.exec
```
func ssh.exec <[ssh_t]session> <[file]script> => [bool]
```
Executa o arquivo especificado em 'script' na sessão ativa apontada por 'session'.

## func ssh.copy
```
func ssh.copy <[ssh_t]session> <[str]source> <[str]destination> => [bool]
```
Copia 'source' para o caminho remoto definido em 'destination'.

## func ssh.close
```
func ssh.close <[ssh_t]session> => [bool]
```
Fecha a sessão ativa apontada por 'session'.