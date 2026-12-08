# Lab 02 · Memória, cache e swap

- **Data** — 8 de dezembro de 2026
- **Ambiente** — VM Debian GNU/Linux 12 (Bookworm)
- **Objetivo 200.1** — medir a memória disponível e verificar se houve atividade de swap durante a amostragem.

## Comandos executados

```bash
free -h
vmstat -y 1 5
```

Em `free -h`, `-h` mostra os valores em unidades legíveis. O resumo vem de `/proc/meminfo`. Em `vmstat -y 1 5`, `-y` omite o relatório desde a inicialização, `1` define o intervalo em segundos e `5` define o número de amostras. As taxas `si` e `so` são calculadas a partir das diferenças dos contadores `pswpin` e `pswpout` de `/proc/vmstat`.

## Resultados

| Medição | Resultado observado |
| --- | --- |
| RAM total | 1,9 GiB |
| RAM livre | 815 MiB |
| Buffers e cache | 695 MiB |
| RAM disponível | 1,4 GiB |
| Swap total | 950 MiB |
| Swap em uso | 0 B |
| `vmstat` | `swpd = 0`, `si = 0` e `so = 0` nas cinco amostras. |

A estimativa de memória disponível inclui parte dos buffers e caches que o kernel pode recuperar. Por isso, ela ficou acima da memória livre. A swap estava totalmente livre no `free`. Nas cinco amostras do `vmstat`, nenhuma ocupação de swap foi registrada e as taxas de leitura e gravação ficaram em zero na precisão exibida.

A VM apresentou folga de memória no período observado. Em uma investigação de lentidão, vale repetir a amostragem durante o sintoma e observar, em conjunto, a evolução de `available` e das taxas `si` e `so`.

## Evidências

- [Saídas de free e vmstat transcritas do terminal da VM](evidencias/dia-02-free-vmstat.txt)

[Referência de comandos, flags e arquivos de origem](../comandos%20lpic-201/README.md)
