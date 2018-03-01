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
***
### <a name="iface\_t">struct iface_t</a> ###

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
### <a name="ifacestat\_t">struct ifacestat_t</a> ###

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
### <a name="inet\_t">struct inet_t</a> ###
|Membro|Tipo|
|-|-|
|addr|ipv4|
|mask|ipv4|
|vlan|uint|
***
### <a name="inet6\_t">struct inet6_t</a> ###
|Membro|Tipo|
|-|-|
|addr|ipv6|
|mask|ipv6|
|vlan|uint|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[net.getifaces](https://github.com/shellscriptx/bashsrc/wiki/net#net.getifaces)|-|-|
|[net.getifaddrs](https://github.com/shellscriptx/bashsrc/wiki/net#net.getifaddrs)|-|-|
|[net.getifstats](https://github.com/shellscriptx/bashsrc/wiki/net#net.getifstats)|-|-|
|[net.getifaddr](https://github.com/shellscriptx/bashsrc/wiki/net#net.getifaddr)|-|-|
|[net.getifaddr6](https://github.com/shellscriptx/bashsrc/wiki/net#net.getifaddr6)|-|-|
***
### <a name="net.getifaces">func net.getifaces</a> ###
```
func net.getifaces => [str]
```
Retorna as interfaces de rede do sistema.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source net.sh

var rede iface_t

# Lista as interfaces.
for iface in $(net.getifaces); do
    # Obtem as informações.
    net.getifaddrs "$iface" rede
    echo "Nome:" $(rede.name)
    echo "Status:" $(rede.state)
    echo
done
```
**Saída:**
```
Nome: enp3s0
Status: down

Nome: lo
Status: unknown

Nome: wlx001a3f8329f2
Status: up
```
### <a name="net.getifaddrs">func net.getifaddrs</a> ###
```
func net.getifaddrs <[str]iface> <[iface_t]ifa> => [bool]
```

Lê as informações da interface 'iface' e salva na estrutura apontada por 'ifa'.

**Exemplo:**

```bash
#!/bin/bash

source builtin.sh
source net.sh

# Implementa a estrutura 'iface_t'.
var rede iface_t

# Obtem as informações da interface e salva na estrutura 'rede'.
net.getifaddrs enp3s0 rede

# Informações.
echo "== Interface =="
echo "Nome:" $(rede.name)
echo "IP:" $(rede.ipv4.addr)
echo "Máscara:" $(rede.ipv4.mask)
echo "Mac:" $(rede.hwaddr)
echo "== Bytes =="
echo "Enviados:" $(rede.data.tx_bytes)
echo "Recebidos:" $(rede.data.rx_bytes)
```
**Saída:**
```
== Interface ==
Nome: enp3s0
IP: 192.168.12.6
Máscara: 255.255.255.0
Mac: ff:5c:3f:9f:29:d2
== Bytes ==
Enviados: 37532989
Recebidos: 308191597
```

### <a name="net.getifstats">func net.getifstats</a> ###
```
func net.getifstats <[str]iface> <[ifacestat_t]ifa> => [bool]
```

Lê os dados de estatísticas da interface 'iface' e salva na estrutura apontada por 'ifa'.

### <a name="net.getifaddr">func net.getifaddr</a> ###
```
func net.getifaddr <[str]iface> <[inet_t]ifa> => [bool]
```

Obtem o endereço ipv4 da interface 'iface' e salva na estrtura apontada por 'ifa'.


### <a name="net.getifaddr6">func net.getifaddr6</a> ###
```
func net.getifaddr6 <[str]iface> <[inet6_t]ifa> => [bool]
```

Obtem o endereço ipv6 da interface 'iface' e salva na estrtura apontada por 'ifa'.

[exemplo](https://gist.github.com/shellscriptx/1ff438053b129e07efae81c029662b42)