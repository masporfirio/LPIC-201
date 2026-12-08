# Comandos LPIC-201

Referência de estudo para o Debian 12. Os exemplos de `iostat` e `sar` usam o pacote `sysstat`.

## iostat

Mostra estatísticas agregadas de CPU e atividade de dispositivos de bloco.

| Exemplo | Explicação |
| --- | --- |
| `iostat -d` | Mostra o relatório de dispositivos. |
| `iostat -c` | Mostra o relatório agregado de CPU. |
| `iostat -d 2 5` | Emite cinco relatórios de dispositivos. Após o primeiro, atualiza a cada dois segundos. |
| `iostat -c 2 5` | Emite cinco relatórios de CPU com o mesmo intervalo. |
| `iostat -d -p ALL` | Inclui os dispositivos de bloco e suas partições. |
| `iostat -dx 2 5` | Inclui estatísticas estendidas de dispositivos, como latência média e fila. |

Por padrão, o primeiro relatório resume desde a inicialização. Use `-y` com um intervalo para omitir esse primeiro resumo e observar as amostras do período solicitado. [Manual do iostat](https://manpages.debian.org/bookworm/sysstat/iostat.1.en.html)

## sar

Consulta estatísticas do sistema em tempo real ou dados de atividade já coletados.

| Exemplo | Explicação |
| --- | --- |
| `sar -u 600 3` | Mede o uso agregado da CPU a cada 600 segundos (10 minutos), com três amostras. |
| `sar -u` | Consulta o histórico de CPU do arquivo diário padrão, se houver dados coletados. |
| `sar -u -P ALL 2 5` | Mostra o agregado e cada CPU lógica em cinco amostras de dois segundos. |
| `sar -d 2 5` | Mede a atividade por dispositivo de bloco. |
| `sar -d -p 2 5` | Mostra a atividade dos dispositivos em um formato de leitura mais fácil com `-p` (`--pretty`). |
| `sar -r ALL 1 5` | Mede memória em cinco amostras. `ALL` amplia o relatório. Observe `kbavail`, `kbbuffers` e `kbcached`. |
| `sar -S 1 5` | Mede a ocupação da swap. Observe `kbswpused` e `%swpused`. |
| `sar -W 1 5` | Mede a movimentação de swap em páginas por segundo. Observe `pswpin/s` e `pswpout/s`. |
| `sar -B 1 5` | Mede paginação, incluindo `fault/s` (faltas de página) e `majflt/s` (faltas maiores). Uma falta maior pode ocorrer ao carregar uma página de um arquivo. |

Na coleta ao vivo, `sar -r` e `sar -S` usam dados de `/proc/meminfo`. `sar -W` e `sar -B` usam contadores de `/proc/vmstat`. [Código do coletor sysstat](https://sources.debian.org/src/sysstat/12.6.1-1/rd_stats.c/)

No modo histórico, a frequência depende da configuração do coletor. No Debian, os arquivos diários ficam por padrão em `/var/log/sysstat/`. Em `sar`, `-p` muda a apresentação e `-P` seleciona CPUs. [Manual do sar](https://manpages.debian.org/bookworm/sysstat/sar.1.en.html)

## free e vmstat

| Exemplo | Explicação |
| --- | --- |
| `free -h` | Resume RAM e swap em unidades legíveis. `available` estima quanta RAM pode atender novas aplicações sem recorrer à swap. |
| `vmstat 2 5` | Mostra processos, memória, swap, I/O e CPU em cinco relatórios, com intervalo de dois segundos. A primeira linha traz médias acumuladas desde o boot para as taxas e os tempos de CPU. Os campos de processos e memória são instantâneos. |
| `vmstat -y 1 5` | `-y` omite o resumo desde a inicialização. `1 5` solicita cinco amostras em intervalos de um segundo. |
| `vmstat -a 1 5` | `-a` mostra as colunas `inact` e `active`, para memória inativa e ativa. |
| `vmstat -s` | Exibe uma tabela de contadores e estatísticas de memória. |
| `vmstat -d` | Exibe estatísticas de dispositivos de bloco. |
| `vmstat -p sda1` | Detalha a partição escolhida. Substitua `sda1` pela partição da sua VM. |

`free` lê `/proc/meminfo`. Use `MemFree` para a RAM livre, `MemAvailable` para a estimativa de RAM disponível e `SwapTotal` e `SwapFree` para calcular o espaço de swap ocupado.

No modo padrão, `vmstat` combina `/proc/meminfo` (memória e `swpd`), `/proc/vmstat` (contadores de paginação e swap) e `/proc/stat` (CPU, processos executáveis ou bloqueados e eventos do sistema). `swpd` é a ocupação atual. `si` e `so` são taxas de leitura da swap para a RAM e de gravação da RAM para a swap. O `vmstat` calcula as taxas a partir dos contadores acumulados `pswpin` e `pswpout`. [Código do vmstat no procps](https://github.com/procps-ng/procps/blob/v4.0.2/src/vmstat.c)

[Manual do free](https://manpages.debian.org/bookworm/procps/free.1.en.html) · [Manual do vmstat](https://manpages.debian.org/bookworm/procps/vmstat.8.en.html)

## swapon

`swapon --show=NAME,TYPE,SIZE,USED,PRIO` lista as áreas de swap ativas e mostra nome, tipo, tamanho, espaço usado e prioridade. Essa forma de consulta usa `/proc/swaps`. Com `--bytes`, os tamanhos são exibidos em bytes. Entradas de swap em `/etc/fstab` descrevem a configuração persistente. Confira `/proc/swaps` para saber o que está ativo agora. [Manual do swapon](https://manpages.debian.org/bookworm/mount/swapon.8.en.html)

## uptime, who e nproc

- `uptime` mostra hora atual, tempo desde a inicialização, contagem de usuários conectados e médias de carga de 1, 5 e 15 minutos. A carga inclui tarefas executáveis e em espera ininterruptível.
- `who` lista as sessões de login registradas, com usuário, terminal e horário.
- `nproc` mostra quantas unidades de processamento estão disponíveis ao processo atual. `nproc --all` mostra o número de unidades de processamento instaladas.

## top

`top -d 2` abre o monitor interativo e atualiza a tela a cada dois segundos. Use `1` para alternar a visão por CPU lógica, `P` para ordenar por uso de CPU e `q` para sair. No cabeçalho, `id` é o tempo ocioso e `wa` é o tempo contabilizado como espera por I/O. Pressione `M` para ordenar por `%MEM`. `RES` representa a RAM residente e `VIRT` inclui espaço de endereçamento virtual, inclusive regiões reservadas. O resumo da memória vem de `/proc/meminfo`, e a memória por processo vem dos dados em `/proc/<PID>/`. [Manual do top](https://manpages.debian.org/bookworm/procps/top.1.en.html)

## ps

```bash
ps -eo pid,stat,pcpu,comm --sort=-pcpu | head -n 8
```

- `-e` seleciona todos os processos e `-o` escolhe as colunas. As duas opções podem ser escritas juntas como `-eo`.
- `pid` identifica o processo, `stat` mostra estado e flags, `pcpu` mostra a média de uso de CPU desde seu início e `comm` mostra o nome do comando.
- `--sort=-pcpu` ordena por uso médio de CPU em ordem decrescente. `head -n 8` mantém o cabeçalho e até sete processos.
- Em `STAT`, `R` indica executando ou pronto para executar, `S` indica espera interrompível e `D` indica espera ininterruptível. Entre as flags adicionais, `l` indica várias threads e `+` indica o grupo em primeiro plano.

Para localizar processos com maior memória residente:

```bash
ps -eo pid,comm,rss,%mem --sort=-rss | head -n 8
```

`rss` é a memória residente em KiB, `%mem` é sua proporção em relação à RAM física e `--sort=-rss` ordena do maior para o menor. O `ps` obtém dados dos processos em `/proc/<PID>/`, com informações de memória em arquivos como `statm`. Páginas compartilhadas podem aparecer no RSS de vários processos. [Manual do ps](https://manpages.debian.org/bookworm/procps/ps.1.en.html)

## Arquivos do sistema

| Exemplo | O que consultar |
| --- | --- |
| `cat /etc/os-release` | Nome, versão e identificador da distribuição. Veja `PRETTY_NAME`, `ID` e `VERSION_ID`. |
| `cat /proc/loadavg` | Os três primeiros campos mostram a carga de 1, 5 e 15 minutos. |
| `head -n 1 /proc/stat` | Linha `cpu`, com os contadores acumulados de tempo de CPU. O arquivo também traz as linhas `cpu0`, `cpu1` e seguintes. Use a diferença entre duas leituras para calcular o uso no intervalo. |
| `grep -E '^(MemTotal\|MemFree\|MemAvailable\|Buffers\|Cached\|SwapTotal\|SwapFree):' /proc/meminfo` | Lê diretamente os campos de RAM, cache e swap usados para interpretar `free`. |
| `grep -E '^(pswpin\|pswpout\|pgfault\|pgmajfault) ' /proc/vmstat` | Lê contadores acumulados do kernel para swap e faltas de página. Para obter taxas, compare duas leituras e divida a diferença pelo intervalo. |
| `cat /proc/swaps` | Mostra as áreas de swap ativas, seus tamanhos, uso e prioridades. |
| `grep -E '^(VmSize\|VmRSS\|VmSwap):' /proc/$$/status` | Mostra memória virtual, residente e swap do shell atual. Troque `$$` pelo PID do processo que deseja investigar. `VmSwap` contabiliza páginas anônimas privadas na swap. |

[Manual de /proc/meminfo](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html) · [Manual de /proc/vmstat](https://man7.org/linux/man-pages/man5/proc_vmstat.5.html) · [Manual de /proc/PID/status](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html)

[Manual de /proc/loadavg](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html) · [Manual de /proc/stat](https://man7.org/linux/man-pages/man5/proc_stat.5.html)
