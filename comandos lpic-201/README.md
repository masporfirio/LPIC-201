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

No modo histórico, a frequência depende da configuração do coletor. No Debian, os arquivos diários ficam por padrão em `/var/log/sysstat/`. Em `sar`, `-p` muda a apresentação e `-P` seleciona CPUs. [Manual do sar](https://manpages.debian.org/bookworm/sysstat/sar.1.en.html)

## free e vmstat

| Exemplo | Explicação |
| --- | --- |
| `free -h` | Resume RAM e swap em unidades legíveis. `available` estima quanta RAM pode atender novas aplicações sem recorrer à swap. |
| `vmstat 2 5` | Mostra processos, memória, swap, I/O e CPU em cinco relatórios, com intervalo de dois segundos. A primeira linha traz médias acumuladas desde o boot para as taxas e os tempos de CPU. Os campos de processos e memória são instantâneos. |
| `vmstat -s` | Exibe uma tabela de contadores e estatísticas de memória. |
| `vmstat -d` | Exibe estatísticas de dispositivos de bloco. |
| `vmstat -p sda1` | Detalha a partição escolhida. Substitua `sda1` pela partição da sua VM. |

Em `vmstat`, `si` e `so` mostram as taxas de leitura da swap para a RAM e de gravação da RAM para a swap. [Manual do free](https://manpages.debian.org/bookworm/procps/free.1.en.html) · [Manual do vmstat](https://manpages.debian.org/bookworm/procps/vmstat.8.en.html)

## uptime, who e nproc

- `uptime` mostra hora atual, tempo desde a inicialização, contagem de usuários conectados e médias de carga de 1, 5 e 15 minutos. A carga inclui tarefas executáveis e em espera ininterruptível.
- `who` lista as sessões de login registradas, com usuário, terminal e horário.
- `nproc` mostra quantas unidades de processamento estão disponíveis ao processo atual. `nproc --all` mostra o número de unidades de processamento instaladas.

## top

`top -d 2` abre o monitor interativo e atualiza a tela a cada dois segundos. Use `1` para alternar a visão por CPU lógica, `P` para ordenar por uso de CPU e `q` para sair. No cabeçalho, `id` é o tempo ocioso e `wa` é o tempo contabilizado como espera por I/O. [Manual do top](https://manpages.debian.org/bookworm/procps/top.1.en.html)

## ps

```bash
ps -eo pid,stat,pcpu,comm --sort=-pcpu | head -n 8
```

- `-e` seleciona todos os processos e `-o` escolhe as colunas. As duas opções podem ser escritas juntas como `-eo`.
- `pid` identifica o processo, `stat` mostra estado e flags, `pcpu` mostra a média de uso de CPU desde seu início e `comm` mostra o nome do comando.
- `--sort=-pcpu` ordena por uso médio de CPU em ordem decrescente. `head -n 8` mantém o cabeçalho e até sete processos.
- Em `STAT`, `R` indica executando ou pronto para executar, `S` indica espera interrompível e `D` indica espera ininterruptível. Entre as flags adicionais, `l` indica várias threads e `+` indica o grupo em primeiro plano.

[Manual do ps](https://manpages.debian.org/bookworm/procps/ps.1.en.html)

## Arquivos do sistema

| Exemplo | O que consultar |
| --- | --- |
| `cat /etc/os-release` | Nome, versão e identificador da distribuição. Veja `PRETTY_NAME`, `ID` e `VERSION_ID`. |
| `cat /proc/loadavg` | Os três primeiros campos mostram a carga de 1, 5 e 15 minutos. |
| `head -n 1 /proc/stat` | Linha `cpu`, com os contadores acumulados de tempo de CPU. O arquivo também traz as linhas `cpu0`, `cpu1` e seguintes. Use a diferença entre duas leituras para calcular o uso no intervalo. |

[Manual de /proc/loadavg](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html) · [Manual de /proc/stat](https://man7.org/linux/man-pages/man5/proc_stat.5.html)
