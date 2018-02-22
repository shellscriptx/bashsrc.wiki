### Biblioteca: [mem.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/mem.sh)
***
### Descrição:

Implementa funções para obter informações do uso da memória no sistema.

***
|Tipo|
|-|
|[memstat_t](https://github.com/shellscriptx/bashsrc/wiki/mem#struct-memstat_t)|
|[mem_t](https://github.com/shellscriptx/bashsrc/wiki/mem#struct-mem_t)|
|[swap_t](https://github.com/shellscriptx/bashsrc/wiki/mem#struct-swap_t)|
***
### <a name="memstat\_t">struct memstat_t</a> ###

|membro|Tipo|
|-|-|
|mem|[mem_t](https://github.com/shellscriptx/bashsrc/wiki/mem#struct-mem_t)|
|swap|[swap_t](https://github.com/shellscriptx/bashsrc/wiki/mem#struct-swap_t)|
|buffers|uint|
|cached|uint|
|active|uint|
|inactive|uint|
|active_anon|uint|
|inactive_anon|uint|
|active_file|uint|
|inactive_file|uint|
|unevictable|uint|
|mlocked|uint|
|dirty|uint|
|write_back|uint|
|anon_pages|uint|
|mapped|uint|
|shmem|uint|
|slab|uint|
|sreclaimable|uint|
|sunreclaim|uint|
|kernel_stack|uint|
|page_tables|uint|
|nfs_unstable|uint|
|bounce|uint|
|write_back_tmp|uint|
|commit_limit|uint|
|committed_as|uint|
|vm_alloc_total|uint|
|vm_alloc_used|uint|
|vm_alloc_chunk|uint|
|hardware_corrupted|uint|
|anonhuge_pages|uint|
|cma_total|uint|
|cma_free|uint|
|huge_pages_total|uint|
|huge_pages_free|uint|
|huge_pages_rsvd|uint|
|huge_pages_surp|uint|
|huge_page_size|uint|
|direct_map_4k|uint|
|direct_map_2m|uint|

### <a name="mem\_t">struct mem_t</a> ###

|membro|Tipo|
|-|-|
|total|uint|
|free|uint|
|avail|uint|
|cached|uint|

### <a name="swap\_t">struct swap_t</a> ###

|membro|Tipo|
|-|-|
|total|uint|
|free|uint|
|cached|uint|
***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[mem.stats](https://github.com/shellscriptx/bashsrc/wiki/mem#mem.stats)|-|-|
|[mem.physical](https://github.com/shellscriptx/bashsrc/wiki/mem#mem.physical)|-|-|
|[mem.swap](https://github.com/shellscriptx/bashsrc/wiki/mem#mem.swap)|-|-|
***
### <a name="mem.stats">func mem.stats</a> ###
```
func mem.stats <[memstat_t]struct> => [bool]
```

Obtem as estatisticas de uso da memória do sistema e salva na estrutura 'memstat_t'.

Retorna 'true' para sucesso, caso contrário 'false'.


### <a name="mem.physical">func mem.physical</a> ###
```
func mem.physical <[mem_t]struct> => [bool]
```

Obtem informações da memória física e salva na estrutura 'mem_t'.

Retorna 'true' para sucesso, caso contrário 'false'.


### <a name="mem.swap">func mem.swap</a> ###
```
func mem.swap <[swap_t]struct> => [bool]
```

Obtem informações da memória virtual e salva na estrutura 'swap_t'.

Retorna 'true' para sucesso, caso contrário 'false'.