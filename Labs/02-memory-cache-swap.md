# Lab 02 · Memory, cache, and swap

- **Date** — December 8, 2026
- **Environment** — Debian GNU/Linux 12 (Bookworm) VM
- **Objective 200.1** — measure available memory and check for swap activity during sampling.

## Commands run

```bash
free -h
vmstat -y 1 5
```

In `free -h`, `-h` shows values in human-readable units. The summary comes from `/proc/meminfo`. In `vmstat -y 1 5`, `-y` omits the summary since boot, `1` sets the interval in seconds, and `5` sets the sample count. `vmstat` computes `si` and `so` from changes in the `pswpin` and `pswpout` counters in `/proc/vmstat`.

## Results

| Measurement | Observed value |
| --- | --- |
| Total RAM | 1.9 GiB |
| Free RAM | 815 MiB |
| Buffers and cache | 695 MiB |
| Available RAM | 1.4 GiB |
| Total swap | 950 MiB |
| Swap used | 0 B |
| `vmstat` | `swpd = 0`, `si = 0`, and `so = 0` in all five samples. |

The available memory estimate includes some of the buffers and cache the kernel can reclaim, so it was higher than the free RAM reading. `free` showed that all configured swap was free. The five `vmstat` samples showed zero swap occupancy, with swap-in and swap-out rates of zero at the displayed precision.

The VM had memory headroom during the sampling period. When investigating a slowdown, sample while it is happening and track `available` together with the `si` and `so` rates.

## Evidence

The transcript retains the VM's original output. In the headers, `livre` means free, `disponível` means available, and `usada` means used.

- [Free and vmstat terminal transcript](evidence/day-02-free-vmstat.txt)

[Command reference](../commands-lpic-201/README.md)
