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

|Membro|Tipo|
|-|-|
|name|str|
|dev|str|
|hwaddr|mac|
|broadcast|mac|
|mtu|uint|
|state|str|
|ipv4|[inet_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-inet_t)|
|ipv6|[inet6_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-inet6_t)|
|data|[ifacestat_t](https://github.com/shellscriptx/bashsrc/wiki/net#struct-ifacestat_t)|

***
### <a name="ifacestat\_t">struct ifacestat_t</a> ###

|Membro|Tipo|
|-|-|
|tx_packets|uint|
|rx_packets|uint|
|tx_bytes|uint|
|rx_bytes|uint|
|rx_dropped|uint|
|tx_dropped|uint|
|rx_errors|uint|
|tx_errors|uint|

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
