### Biblioteca: [cpu.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/cpu.sh)
***
### Descrição:

Implementa funções para obter informações do processador.

***
|Tipo|
|-|
|[cpuinfo_t](https://github.com/shellscriptx/bashsrc/wiki/cpu#struct-cpuinfo_t)|
***
### <a name="cpuinfo\_t">struct cpuinfo_t</a> ###

|membro|Tipo|Descrição|
|-|-|-|
|processor|uint|-|
|vendor_id|str|-|
|family|str|-|
|model|uint|-|
|model_name|str|-|
|stepping|uint|-|
|microcode|hex|-|
|mhz|dec|-|
|cache_size|size|-|
|physical_id|uint|-|
|core_id|uint|-|
|cores|uint|-|
|apicid|uint|-|
|init_apicid|uint|-|
|flags|str|-|
|bogomips|dec|-|
|clflush_size|uint|-|
|address_size|str|-|

***
|Função|Tipo|Implementa 'S' com o método|
|-|-|-|
|[cpu.getinfo](https://github.com/shellscriptx/bashsrc/wiki/cpu#cpu.getinfo)|-|-|
> 'S' é o identificador da variável implementada.

### <a name="cpu.getinfo">func cpu.getinfo</a> ###
```
func cpu.getinfo <[cpuinfo_t[]]struct> => [bool]
```

Obtem as informações da cpu e salva no array implementado por 'cpuinfo_t'

Retorna 'true' para sucesso, caso contrário 'false.'

**Exemplo:**
```
#!/bin/bash

source cpu.sh

# Implementa um array de 4 elementos com 'cpuinfo_t' para
# armazenar as informações dos 4 núcleos do processador.
var info[4] cpuinfo_t

Obtem as informações.
cpu.getinfo info

Exibindo as informações.
info[0].processor
info[0].model_name
info[0].mhz
echo --
info[1].processor
info[1].model_name
info[1].mhz
echo --
info[2].processor
info[2].model_name
info[2].mhz
echo --
info[3].processor
info[3].model_name
info[3].mhz

Saída:

0
Intel(R) Core(TM) i5-3330 CPU @ 3.00GHz
2092.968
--
1
Intel(R) Core(TM) i5-3330 CPU @ 3.00GHz
2599.687
--
2
Intel(R) Core(TM) i5-3330 CPU @ 3.00GHz
2796.328
--
3
Intel(R) Core(TM) i5-3330 CPU @ 3.00GHz
2969.062
```