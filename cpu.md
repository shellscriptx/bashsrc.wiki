### Biblioteca: [cpu.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/cpu.sh)
***
### Descrição:

Implementa funções para manipulação de elementos em um array associativo.

***
|Tipo|
|-|
|cpuinfo_t|
***

processor       uint \
    vendor_id       str \
    family          str \
    model           uint \
    model_name      str  \
    stepping        uint \
    microcode       hex \
    mhz             dec \
    cache_size      size \
    physical_id     uint \
    core_id         uint \
    cores           uint \
    apicid          uint \
    init_apicid     uint \
    flags           str \
    bogomips        dec \
    clflush_size    uint \
    address_size    str

***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[cpu.getinfo](https://github.com/shellscriptx/bashsrc/wiki/cpu#cpu.getinfo)|-|-|
> 'S' é o identificador da variável implementada.

