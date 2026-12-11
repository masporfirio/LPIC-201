# LPIC-201 command reference

Study reference for Debian 12. The `iostat` and `sar` examples use the `sysstat` package.

## lsblk, findmnt, and df

| Example | What it shows |
| --- | --- |
| `lsblk -o NAME,TYPE,SIZE,MOUNTPOINTS` | `-o` selects columns for device names, types, sizes, and mount points. |
| `findmnt -T / -o SOURCE,FSTYPE,TARGET` | `-T` finds the filesystem for the specified path. `-o` selects its source, filesystem type, and mount point. |
| `df -h /` | Space used and available on the root filesystem. `-h` uses readable powers of 1024. |
| `df -i /` | Inode usage on the root filesystem. Use `-i` to investigate inode exhaustion. |

`lsblk` reads sysfs device information, such as `/sys/block/vda/`, and the udev database. Mount points are available through `/proc/self/mountinfo`, the default source for `findmnt`. `df` uses mount information to identify the filesystem and a call such as `statvfs()` to retrieve space and inode counters.

[lsblk manual](https://manpages.debian.org/bookworm/util-linux/lsblk.8.en.html) · [findmnt manual](https://manpages.debian.org/bookworm/util-linux/findmnt.8.en.html) · [df manual](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html)

## iostat

Reports aggregate CPU statistics and block device activity.

| Example | What it shows |
| --- | --- |
| `iostat -d` | Device report. |
| `iostat -c` | Aggregate CPU report. |
| `iostat -d 2 5` | Five device reports. After the first report, it updates every two seconds. |
| `iostat -c 2 5` | Five CPU reports with the same interval. |
| `iostat -d -p ALL` | Block devices and their partitions. |
| `iostat -dx 2 5` | Extended device statistics, including average latency and queue size. |
| `iostat -d -x -y vda 1 5` | Extended device statistics for `vda` in five one-second reports. `-y` skips the boot summary. |

By default, the first report summarizes activity since boot. Use `-y` with an interval to skip that first report and observe interval samples. [iostat manual](https://manpages.debian.org/bookworm/sysstat/iostat.1.en.html)

Device counters come from files such as `/sys/block/vda/stat` or `/proc/diskstats`, depending on the options. In the extended report, `r/s` and `w/s` count operations per second, `rkB/s` and `wkB/s` measure throughput, and `r_await` and `w_await` measure average latency in milliseconds, including time queued and serviced. `aqu-sz` is the average queue length. `%util` shows how much of the interval the device was busy. For devices that handle requests in parallel, assess saturation alongside latency and queue length. [Debian sysstat source](https://sources.debian.org/src/sysstat/12.6.1-1/iostat.c/)

## sar

Reports live system statistics or reads previously collected activity data.

| Example | What it shows |
| --- | --- |
| `sar -u 600 3` | Three aggregate CPU samples at 600-second (10-minute) intervals. |
| `sar -u` | CPU history from the default daily data file, if collection has run. |
| `sar -u -P ALL 2 5` | Aggregate and per-CPU usage in five two-second samples. |
| `sar -d 2 5` | Activity per block device. |
| `sar -d -p 2 5` | The device activity report in a more readable format with `-p` (`--pretty`). |
| `sar -r ALL 1 5` | Five memory usage samples. `ALL` expands the report. Check `kbavail`, `kbbuffers`, and `kbcached`. |
| `sar -S 1 5` | Swap occupancy. Check `kbswpused` and `%swpused`. |
| `sar -W 1 5` | Swap activity in pages per second. Check `pswpin/s` and `pswpout/s`. |
| `sar -B 1 5` | Paging activity, including `fault/s` (page faults) and `majflt/s` (major page faults). A major fault can occur when loading a file-backed page. |

For live collection, `sar -r` and `sar -S` use data from `/proc/meminfo`. `sar -W` and `sar -B` use counters from `/proc/vmstat`. [sysstat collector source](https://sources.debian.org/src/sysstat/12.6.1-1/rd_stats.c/)

Historical sampling frequency depends on the collector configuration. On Debian, the default directory for daily activity files is `/var/log/sysstat/`. Lowercase `-p` changes the presentation and uppercase `-P` selects CPUs. [sar manual](https://manpages.debian.org/bookworm/sysstat/sar.1.en.html)

## free and vmstat

| Example | What it shows |
| --- | --- |
| `free -h` | RAM and swap in human-readable units. `available` estimates how much RAM can serve new applications without swapping. |
| `vmstat 2 5` | Five reports on processes, memory, swap, I/O, and CPU, with a two-second interval. The first row shows averages since boot for rates and CPU time. Process and memory fields are snapshots. |
| `vmstat -y 1 5` | Five one-second samples. `-y` skips the summary since boot. |
| `vmstat -a 1 5` | Shows `inact` and `active` in place of `buff` and `cache`. |
| `vmstat -s` | A table of event counters and memory statistics. |
| `vmstat -d` | Block device statistics. |
| `vmstat -p sda1` | Statistics for the selected partition. Replace `sda1` with the partition on your VM. |

`free` reads `/proc/meminfo`. `MemFree` reports free RAM, and `MemAvailable` estimates available RAM. Use `SwapTotal` and `SwapFree` to calculate swap occupancy.

In its default mode, `vmstat` uses `/proc/meminfo` for memory fields and `swpd`, `/proc/vmstat` for paging and swap counters, and `/proc/stat` for CPU, runnable or blocked processes, and system events. `swpd` is current swap usage. `si` measures the rate at which pages are read from swap into RAM, and `so` measures the rate at which pages are written from RAM to swap. `vmstat` derives those rates from changes in the cumulative `pswpin` and `pswpout` counters. [vmstat source in procps](https://github.com/procps-ng/procps/blob/v4.0.2/src/vmstat.c)

[free manual](https://manpages.debian.org/bookworm/procps/free.1.en.html) · [vmstat manual](https://manpages.debian.org/bookworm/procps/vmstat.8.en.html)

For disk triage, check `b` (processes blocked on I/O), `bi` and `bo` (aggregate block-device traffic in KiB/s), and `wa` (CPU time accounted as I/O wait). In the default report, `b` and `wa` come from `/proc/stat`. `bi` and `bo` are derived from `pgpgin` and `pgpgout` in `/proc/vmstat`. In device mode, `vmstat -d` reads `/proc/diskstats`. [vmstat source](https://github.com/procps-ng/procps/blob/v4.0.2/src/vmstat.c)

## swapon

`swapon --show=NAME,TYPE,SIZE,USED,PRIO` lists active swap areas with their name, type, size, usage, and priority. The listing uses `/proc/swaps`. Add `--bytes` to display sizes in bytes. Swap entries in `/etc/fstab` describe persistent configuration. Check `/proc/swaps` to see which areas are currently active. [swapon manual](https://manpages.debian.org/bookworm/mount/swapon.8.en.html)

## uptime, who, and nproc

- `uptime` shows the current time, time since boot, logged-in user count, and 1-, 5-, and 15-minute load averages. On Linux, load includes runnable tasks and tasks in uninterruptible sleep.
- `who` lists recorded login sessions with the user, terminal, and login time.
- `nproc` shows the number of processing units available to the current process. `nproc --all` shows the number of installed processing units.

## top

`top -d 2` opens the interactive monitor and updates the display every two seconds. Press `1` to toggle the per-CPU view, `P` to sort by CPU usage, `M` to sort by `%MEM`, and `q` to quit. In the summary, `id` is idle CPU time and `wa` is time accounted as I/O wait. `RES` is resident memory and `VIRT` includes virtual address space, including reserved regions. The memory summary comes from `/proc/meminfo`, and per-process memory data comes from `/proc/<PID>/`. [top manual](https://manpages.debian.org/bookworm/procps/top.1.en.html)

## ps

```bash
ps -eo pid,stat,pcpu,comm --sort=-pcpu | head -n 8
```

- `-e` selects all processes and `-o` chooses the output columns. These options can be combined as `-eo`.
- `pid` identifies the process, `stat` reports its state and flags, `pcpu` shows average CPU usage over the process lifetime, and `comm` shows its command name.
- `--sort=-pcpu` sorts by average CPU usage in descending order. `head -n 8` keeps the header and up to seven processes.
- In `STAT`, `R` means running or runnable, `S` means interruptible sleep, and `D` means uninterruptible sleep. Lowercase `l` indicates multiple threads, and `+` indicates membership in the terminal's foreground process group.

To find processes with the largest resident memory usage:

```bash
ps -eo pid,comm,rss,%mem --sort=-rss | head -n 8
```

`rss` is resident memory in KiB, `%mem` is its share of physical RAM, and `--sort=-rss` sorts by RSS in descending order. `ps` reads process data from `/proc/<PID>/`, with memory information in files such as `statm`. Shared pages can be counted in the RSS of more than one process. [ps manual](https://manpages.debian.org/bookworm/procps/ps.1.en.html)

## System files

| Example | What to look for |
| --- | --- |
| `cat /etc/os-release` | Distribution name, version, and identifier. Check `PRETTY_NAME`, `ID`, and `VERSION_ID`. |
| `cat /proc/loadavg` | The first three fields are the 1-, 5-, and 15-minute load averages. |
| `head -n 1 /proc/stat` | The `cpu` line contains cumulative CPU time counters. The file also provides `cpu0`, `cpu1`, and subsequent per-CPU lines. Compare two readings to calculate CPU usage over an interval. |
| `grep -E '^(MemTotal\|MemFree\|MemAvailable\|Buffers\|Cached\|SwapTotal\|SwapFree):' /proc/meminfo` | Read RAM, cache, and swap fields directly to interpret `free`. |
| `grep -E '^(pswpin\|pswpout\|pgfault\|pgmajfault) ' /proc/vmstat` | Read cumulative kernel counters for swap and page faults. To calculate rates, divide the change between readings by the elapsed time. |
| `cat /proc/swaps` | List active swap areas with their size, usage, and priority. |
| `grep -E '^(VmSize\|VmRSS\|VmSwap):' /proc/$$/status` | Show virtual memory, resident memory, and swap usage for the current shell. Substitute the target process ID for `$$`. `VmSwap` accounts for swapped private anonymous pages. |
| `cat /proc/diskstats` | Cumulative I/O counters for block devices. Compare readings to calculate interval activity. |
| `cat /sys/block/vda/stat` | I/O counters for the selected block device. Substitute the device name on your VM. |
| `cat /proc/self/mountinfo` | Mount points and sources as seen by the current process. |

[proc/loadavg manual](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html) · [proc/stat manual](https://man7.org/linux/man-pages/man5/proc_stat.5.html) · [proc/meminfo manual](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html) · [proc/vmstat manual](https://man7.org/linux/man-pages/man5/proc_vmstat.5.html) · [proc/PID/status manual](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html)
