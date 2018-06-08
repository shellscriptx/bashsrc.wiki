### Biblioteca: [net.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/net.sh)
***
### Descrição:

Implementa funções para obter informações da interface de rede.

***
|Tipo|
|-|
|[inet_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-inet_t)|
|[inet6_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-inet6_t)|
|[iface_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-iface_t)|
|[ifacestat_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-ifacestat_t)|
|address_t||
|interface_t||
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[net.getifaces](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgetifaces)|interface_t|S.getifaces|
|[net.getifaddrs](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgetifaddrs)|interface_t|S.getifaddrs|
|[net.getifstats](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgetifstats)|interface_t|S.getifstats|
|[net.getifaddr](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgetifaddr)|interface_t|S.getifaddr|
|[net.getifaddr6](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgetifaddr6)|interface_t|S.getifaddr6|
|[net.getifaceinfo](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgetifaceinfo)|interface_t|S.getifaceinfo|
|[net.gethostbyname](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgethostbyname)|address_t|S.gethostbyname|
|[net.gethostbyaddr](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgethostbyaddr)|address_t|S.gethostbyaddr|
|[net.nslookup](https://github.com/shellscriptx/bashsrc/wiki/net#func-netnslookup)|address_t|S.nslookup|
|[net.getexternalip](https://github.com/shellscriptx/bashsrc/wiki/net#func-netgetexternalip)|-|-|
|[net.ping](https://github.com/shellscriptx/bashsrc/wiki/net#func-netping)|address_t|S.ping|
|[net.isaddr4](https://github.com/shellscriptx/bashsrc/wiki/net#func-netisaddr4)|address_t|S.isaddr4|
|[net.isaddr6](https://github.com/shellscriptx/bashsrc/wiki/net#func-netisaddr6)|address_t|S.isaddr6|
> 'S' é o identificador da variável.

## struct iface_t

|Membro|Tipo|Descrição|
|-|-|-|
|name|str|Identificação do dispositivo.|
|dev|str|Flag da interface.|
|hwaddr|mac|Endereço MAC Address.|
|broadcast|mac|Brocadcast da rede.|
|mtu|uint|Unidade máxima de transmissão.|
|state|str|Status da interface. (`up`, `down` ou `unknown`).|
|ipv4|[inet_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-inet_t)|struct|
|ipv6|[inet6_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-inet6_t)|struct|
|data|[ifacestat_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-ifacestat_t)|struct|

***
## struct ifacestat_t

|Membro|Tipo|Descrição|
|-|-|-|
|tx_packets|uint|Pacotes transmitidos.|
|rx_packets|uint|Pacotes recebidos.|
|tx_bytes|uint|Bytes transmitidos.|
|rx_bytes|uint|Bytes recebidos.|
|rx_dropped|uint|Bytes recebidos e descartados.|
|tx_dropped|uint|Bytes transmitidos e descartados.|
|rx_errors|uint|Erros recebidos.|
|tx_errors|uint|Erros transmitidos.|

***
## struct inet_t
|Membro|Tipo|
|-|-|
|addr|ipv4|
|mask|ipv4|
|vlan|uint|
***
## struct inet6_t
|Membro|Tipo|
|-|-|
|addr|ipv6|
|mask|ipv6|
|vlan|uint|
***
## func net.getifaces
```
func net.getifaces => [str]
```
Retorna as interfaces de rede do sistema.

#### Exemplo: (net.getifaces)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Obtendo as interfaces do sistema.
net.getifaces
```
**Saída:**
```
enp3s0
lo
wlx001a3f8329f2
```
## func net.getifaddrs
```
func net.getifaddrs <[str]interface> <[iface_t]ifa> => [bool]
```

Lê as informações de 'interface' e salva na estrutura apontada por 'ifa'.

Retorna 'true' para sucesso, caso contário 'false'.

#### Exemplo: (net.getifaddrs)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Declara a estrutura que irá receber as informações.
var rede iface_t

# Lê as informações da interface e salva na
# estrutura apontada por 'rede'.
net.getifaddrs 'wlx001a3f8329f2' rede

echo -e 'Informações:\n'
echo 'Interface:' $(rede.name)
echo 'Dispositivo:' $(rede.dev)
echo 'Mac Address:' $(rede.hwaddr)
echo 'Broadcast:' $(rede.broadcast)
echo 'MTU:' $(rede.mtu)
echo 'Status:' $(rede.state)
echo 'Endereço IPV4:' $(rede.ipv4.addr)
echo 'Sub-rede:' $(rede.ipv4.mask)
echo 'VLAN:' $(rede.ipv4.vlan)
```
**Saída:**
```
Informações:

Interface: wlx001a3f8329f2
Dispositivo: wlan
Mac Address: 00:7f:ff:23:2c:c2
Broadcast: ff:ff:ff:ff:ff:ff
MTU: 1500
Status: up
Endereço IPV4: 192.168.10.23
Sub-rede: 255.255.255.0
VLAN: 24
```
## func net.getifstats
```
func net.getifstats <[str]interface> <[ifacestat_t]ifa> => [bool]
```

Lê os dados de estatísticas de 'interface' e salva na estrutura apontada por 'ifa'.

Retorna 'true' para sucesso, caso contrário 'false'.

#### Exemplo: (net.getifstats)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Estrutura
var stats ifacestat_t

# Salva em 'rede' as estatística da interface.
net.getifstats 'wlx001a3f8329f2' stats

# Imprimindo
echo -e 'Estatísticas:\n'
echo 'Pacotes transmitidos:' $(stats.tx_packets)
echo 'Pacotes recebidos:' $(stats.rx_packets)
echo 'Bytes transmitidos:' $(stats.tx_bytes)
echo 'Bytes recebidos:' $(stats.rx_bytes)
```
**Saída:**
```
Estatísticas:

Pacotes transmitidos: 762669
Pacotes recebidos: 1329550
Bytes transmitidos: 89007041
Bytes recebidos: 1677283805
```

## func net.getifaddr
```
func net.getifaddr <[str]interface> <[inet_t]ifa> => [bool]
```

Obtem o endereço ipv4 de 'interface' e salva na estrutura apontada por 'ifa'.

#### Exemplo: (net.ifaddr)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Implementa interface
var placa interface_t

# Estrutura
var rede inet_t

# Definindo o nome da interface.
placa='wlx001a3f8329f2'

# Salva as informações da interface em 'rede'.
placa.getifaddr rede    # Chama o método implementado por 'interface_t'.

echo -e "Interface: $placa\n"
echo 'Endereço IPV4:' $(rede.addr)
echo 'Sub-rede:' $(rede.mask)
echo 'VLAN:' $(rede.vlan)
```
**Saída:**
```
Interface: wlx001a3f8329f2

Endereço IPV4: 192.168.10.23
Sub-rede: 255.255.255.0
VLAN: 24

```
## func net.getifaddr6
```
func net.getifaddr6 <[str]interface> <[inet6_t]ifa> => [bool]
```

Obtem o endereço ipv6 de 'interface' e salva na estrutura apontada por 'ifa'.

## func net.gethostbyname
```
func net.gethostbyname <[str]address> => [str]
```
Retorna os endereços ipv4 e ipv6 (se disponível) de 'host'

#### Exemplo: (net.gethostbyname)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Obtendo os endereços do host.
net.gethostbyname 'google.com'

```
**Saída:**
```
216.58.202.238
2800:3f0:4004:806::200e
```

## func net.gethostbyaddr
```
func net.gethostbyaddr <[ip]address> => [str]
```

Retorna o(s) nome(s) mapeado(s) para 'address'.

Obs: Address dever ser um endereço ipv4 ou ipv6 válido.

#### Exemplo: (net.gethostbyaddr)
```bash
#!/bin/bash

source builtin.sh
source net.sh

net.gethostbyaddr '216.58.202.238'
```
**Saída:**
```
rio01s22-in-f238.1e100.net.
rio01s22-in-f14.1e100.net.
```
## func net.nslookup
```
func net.nslookup <[str]address> => [str]|[str]|[str]
```

Resolve os registros dns de 'address'
> Retorno: endereço|tipo|valor

#### Exemplo: (net.nslookup)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Implementando 'address_t'
var host address_t

# Definindo o host.
host='google.com'

# Resolvendo.
host.nslookup
```
**Saída:**
```
google.com.|AAAA|2800:3f0:4004:800::200e
google.com.|NS|ns4.google.com.
google.com.|NS|ns2.google.com.
google.com.|NS|ns3.google.com.
google.com.|NS|ns1.google.com.
google.com.|A|216.58.202.238
google.com.|MX|20 alt1.aspmx.l.google.com.
google.com.|MX|10 aspmx.l.google.com.
google.com.|MX|50 alt4.aspmx.l.google.com.
google.com.|MX|30 alt2.aspmx.l.google.com.
google.com.|MX|40 alt3.aspmx.l.google.com.
ns4.google.com.|A|216.239.38.10
ns4.google.com.|AAAA|2001:4860:4802:38::a
ns2.google.com.|A|216.239.34.10
ns2.google.com.|AAAA|2001:4860:4802:34::a
ns3.google.com.|A|216.239.36.10
ns3.google.com.|AAAA|2001:4860:4802:36::a
ns1.google.com.|A|216.239.32.10
ns1.google.com.|AAAA|2001:4860:4802:32::a
alt2.aspmx.l.google.com.|A|108.177.126.27
alt1.aspmx.l.google.com.|A|66.102.1.27
aspmx.l.google.com.|A|64.233.190.27
alt4.aspmx.l.google.com.|A|74.125.24.27
```
## func net.getexternalip
```
func net.getexternalip => [str]
```

Obtem o endereço de ip externo.

## func net.ping
```
func net.ping <[str]address> <[flag]protocol> <[uint]count> <[uint]timeout> => [str]|[uint]|[uint]|[uint]|[uint]
```

Envia 'count' ICMP HOST_REQUEST para o endereço de rede usando 'protocol'.

Flags: `(ipv4, ipv6)`

> Retorno: ip|pacotes_enviados|pacotes_recebidos|%_pacotes_perdidos|tempo_em_milissegundos

#### Exemplo: (net.ping)
```bash
#!/bin/bash

source builtin.sh
source string.sh
source net.sh

                        #   Implementa
var host address_t      #   'address_t'
var retorno string_t    #   'string_t'

# Definindo o host.
host='youtube.com'

# Envia 4 pacotes com o tempo limite de 2 segundos e salva o resultado.
retorno=$(host.ping ipv4 4 2)

# Exibindo.
echo 'Host:' $host
echo 'IP:' $(retorno.field '|' 1)
echo 'Pacotes enviados:' $(retorno.field '|' 2)
echo 'Pacotes recebidos:' $(retorno.field '|' 3)
echo 'Pacotes perdidos:' $(retorno.field '|' 4)%
echo 'Tempo:' $(retorno.field '|' 5)ms
```
**Saída:**
```
Host: youtube.com
IP: 216.58.202.238
Pacotes enviados: 4
Pacotes recebidos: 4
Pacotes perdidos: 0 %
Tempo: 3005 ms
```
## func net.isaddr4
```
func net.isaddr4 <[str]address> => [bool]
```

Retorna true se 'address' é do tipo ipv4. 

Caso contrário retorna false.

#### Exemplo: (net.isaddr4)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Implementa 'address_t'
var ip address_t

# IPV4
ip='216.58.202.238'

echo 'IP:' $ip
echo -n 'IPV4: '
ip.isaddr4 && echo true || echo false
echo -n 'IPV6: '
ip.isaddr6 && echo true || echo false

echo ================================

# IPV6
ip='2800:3f0:4004:806::200e'

echo 'IP:' $ip
echo -n 'IPV4: '
ip.isaddr4 && echo true || echo false
echo -n 'IPV6: '
ip.isaddr6 && echo true || echo false
```
**Saída:**
```
IP: 216.58.202.238
IPV4: true
IPV6: false
================================
IP: 2800:3f0:4004:806::200e
IPV4: false
IPV6: true
```
## func net.isaddr6
```
func net.isaddr6 <[str]address> => [bool]
```

Retorna true se 'address' é do tipo ipv6. Caso contrário
retorna false.

## func net.getifaceinfo
```
func net.getifaceinfo <[str]interface> => [str]|[str]|[str]|[str]
```

Lê as informações de 'interface'.
> Retorno: ip|sub-rede|vlan|mac

#### Exemplo: (net.ifaceinfo)
```bash
#!/bin/bash

source builtin.sh
source net.sh

# Obtém as informações.
net.getifaceinfo 'wlx001a3f8329f2'
```
**Saída:**
```
192.168.10.23|255.255.255.0|24|00:7f:ff:23:2c:c2
```