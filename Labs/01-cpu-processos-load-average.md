# Lab 01 · CPU, processos e load average

- **Data** — 7 de dezembro de 2026
- **Ambiente** — VM Debian GNU/Linux 12 (Bookworm), com 5 CPUs lógicas disponíveis
- **Objetivo 200.1** — medir a carga, observar a CPU e interpretar os estados dos processos.

## Comandos executados

```bash
cat /etc/os-release
nproc
uptime
top -d 2
ps -eo pid,stat,pcpu,comm --sort=-pcpu | head -n 8
```

Em `top -d 2`, as atualizações ocorrem a cada dois segundos. No `ps`, `-e` seleciona todos os processos e `-o` escolhe as colunas. A ordenação `--sort=-pcpu` começa pelo maior uso médio de CPU, e `head -n 8` mantém o cabeçalho e até sete processos.

## Resultados

| Hora da VM | Comando | Resultado |
| --- | --- | --- |
| 21:28:23 | `uptime` | 41 min ligada, 1 usuário na saída, load de 1, 5 e 15 min de `0,00 / 0,01 / 0,02`. |
| 21:29:43 | `top -d 2` | Load de `0,10 / 0,03 / 0,02`. CPU agregada com `0,1% us`, `0,2% sy`, `99,7% id` e `0,0% wa`. A tela mostra 165 tarefas, com 1 em execução e 164 dormindo. |

A segunda medição ocorreu cerca de 80 segundos depois da primeira. Os valores de carga permaneceram baixos para a VM de 5 CPUs lógicas. Na amostra do `top`, o tempo ocioso foi de 99,7%, e o tempo contabilizado como espera por I/O foi de 0,0% na precisão exibida.

Trecho do `ps` transcrito da captura:

```text
  PID STAT %CPU COMMAND
21047 SNs+  0.5 zsh
  612 Ssl+  0.2 Xorg
 1397 Sl    0.1 panel-8-pulseau
 1585 Sl    0.1 xfce4-terminal
 1602 Ss    0.1 zsh
 1276 Sl    0.0 xfwm4
 1184 Ss    0.0 dbus-daemon
```

Todos os processos desse recorte tinham `S` como primeiro caractere de `STAT`, indicando espera interrompível. Em `Ssl+`, `s` identifica o líder da sessão, `l` minúsculo indica várias threads e `+` identifica o grupo de processos em primeiro plano.

O `Xorg` (PID 612) apareceu com 1,0% na coluna de processo do `top` e 0,2% no `ps`. O `top` mede o intervalo recente entre atualizações. O `ps` divide o tempo acumulado de CPU pelo tempo decorrido desde o início do processo.

## Evidências

- [Distribuição, CPUs lógicas e uptime](evidencias/dia-01-ambiente-uptime.png)
- [Amostra de top](evidencias/dia-01-top.png)

[Referência de comandos e flags](../comandos%20lpic-201/README.md)
