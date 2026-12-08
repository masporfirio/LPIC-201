# Lab 01 · CPU, processes, and load average

- **Date** — December 7, 2026
- **Environment** — Debian GNU/Linux 12 (Bookworm) VM with 5 logical CPUs available
- **Objective 200.1** — measure system load, observe CPU usage, and interpret process states.

## Commands run

```bash
cat /etc/os-release
nproc
uptime
top -d 2
ps -eo pid,stat,pcpu,comm --sort=-pcpu | head -n 8
```

`top -d 2` refreshes the display every two seconds. In `ps`, `-e` selects all processes and `-o` specifies the output columns. `--sort=-pcpu` sorts by average CPU usage in descending order. `head -n 8` keeps the header and up to seven processes.

## Results

| VM time | Command | Observation |
| --- | --- | --- |
| 21:28:23 | `uptime` | 41 minutes since boot, one user reported, and 1-, 5-, and 15-minute load averages of `0.00 / 0.01 / 0.02`. |
| 21:29:43 | `top -d 2` | Load averages of `0.10 / 0.03 / 0.02`. Aggregate CPU time was `0.1% us`, `0.2% sy`, `99.7% id`, and `0.0% wa`. The display showed 165 tasks, with one running and 164 sleeping. |

The second reading was taken about 80 seconds after the first. Load remained low for a VM with five logical CPUs. In the `top` sample, 99.7% of aggregate CPU time was idle, and I/O wait rounded to 0.0% at the displayed precision.

`ps` output transcribed from the capture:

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

Every entry in this excerpt starts with `S` in `STAT`, which indicates interruptible sleep. In `Ssl+`, `s` marks a session leader, lowercase `l` marks a multithreaded process, and `+` indicates membership in the terminal's foreground process group.

`Xorg` (PID 612) showed 1.0% in the process CPU column of `top` and 0.2% in `ps`. `top` measures CPU usage between screen updates. `ps` divides accumulated CPU time by the time elapsed since the process started.

## Evidence

The screenshots retain the VM's original display language and decimal separators.

- [Distribution, logical CPUs, and uptime](evidence/day-01-environment-uptime.png)
- [Top sample](evidence/day-01-top.png)

[Command reference](../commands-lpic-201/README.md)
