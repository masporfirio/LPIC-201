# Lab 03 · Disk activity and I/O wait

- **Date** — December 11, 2026
- **Environment** — Debian GNU/Linux 12 (Bookworm) VM, ARM64, 5 logical CPUs
- **Objective 200.1** — identify the device behind the root filesystem and distinguish disk activity, latency, CPU I/O wait, and available space.

## Commands run

```bash
lsblk -o NAME,TYPE,SIZE,MOUNTPOINTS
iostat -d -x -y vda 1 5
vmstat -y 1 5
df -h /
```

| Command | Options and data sources |
| --- | --- |
| `lsblk -o NAME,TYPE,SIZE,MOUNTPOINTS` | `-o` selects columns. The device tree comes from sysfs, such as `/sys/block/vda/`, supplemented by the udev database. Mount points come from the current mount table, exposed on Linux through `/proc/self/mountinfo`. |
| `iostat -d -x -y vda 1 5` | `-d` selects the device report, `-x` adds extended statistics, and `-y` skips the boot summary. `vda` selects the disk and `1 5` requests five one-second reports. The counters come from sysfs, such as `/sys/block/vda/stat`, or `/proc/diskstats`, depending on the options. |
| `vmstat -y 1 5` | Reports five one-second samples and skips the boot summary. In the default report, `/proc/stat` supplies CPU and blocked-process data, and `/proc/vmstat` supplies aggregate I/O and swap counters. |
| `df -h /` | `-h` uses human-readable units and `/` selects the filesystem containing the root path. The mount table identifies the filesystem and a filesystem statistics call such as `statvfs()` supplies the space figures. |

## Results

| Measurement | Observation |
| --- | --- |
| Block devices | `vda` was a 20 GiB virtual disk. `vda1` was mounted at `/boot/efi`, `vda2` at `/`, and `vda3` was active as swap. |
| Disk I/O | Four of five reports showed zeros. The second showed 3.96 writes/s, 15.84 KiB/s written, and a mean write latency (`w_await`) of 1.00 ms. `aqu-sz` displayed 0.00 in all five reports. |
| System wait | In a separate five-sample window, `vmstat` showed `b = 0`, `bi = 0`, `bo = 0`, and `wa = 0` throughout. |
| Root filesystem | `df -h /` reported 19 GiB total, 10 GiB used, 7.2 GiB available, and 59% usage for `/dev/vda2`. |

The sample with writes illustrates the difference between **throughput** (`wkB/s`) and **latency** (`w_await`, in milliseconds, including time queued and serviced). The `vmstat` window also showed 2,060 KiB of occupied swap (`swpd`) while `si` and `so` displayed zero.

The VM showed little disk activity and no sustained I/O wait in the sampled windows. The 7.2 GiB available describes filesystem capacity. A performance investigation would sample latency, queue depth, and I/O wait during the slowdown itself.

## Evidence

- [Device tree and mount points](evidence/day-03-lsblk.png)
- [Extended iostat report for vda](evidence/day-03-iostat.png)
- [vmstat samples and df output](evidence/day-03-vmstat-df.png)
- [Terminal transcript, including selected iostat columns for all five samples](evidence/day-03-terminal.txt)

The screenshots and transcript retain the VM's locale formatting.

[Command reference](../commands-lpic-201/README.md)
