# check_linux_use

Nagios plugin that samples `/proc` twice and reports the delta. One mode per service. No extra packages.

```
check_linux_use -m cpu|mem|disk|net|tcp [-i seconds] [-w warn] [-c crit]
```

Exit codes: `0` OK, `1` WARNING, `2` CRITICAL, `3` UNKNOWN.

The plugin sleeps for `-i` seconds between samples (default `1`). Point Nagios `service_check_timeout` above that interval. Output is one status line plus perfdata:

```
OK: message | name=value;warn;crit;min;max
```

Copy `check_linux_use` to the Nagios plugin directory (`$USER1$`, often `/usr/lib/nagios/plugins`) and make it executable.

## Commands

```
define command {
    command_name check_linux_use_cpu
    command_line $USER1$/check_linux_use -m cpu
}
define command {
    command_name check_linux_use_mem
    command_line $USER1$/check_linux_use -m mem
}
define command {
    command_name check_linux_use_disk
    command_line $USER1$/check_linux_use -m disk
}
define command {
    command_name check_linux_use_net
    command_line $USER1$/check_linux_use -m net -w 1,70,10000 -c 50,90
}
define command {
    command_name check_linux_use_tcp
    command_line $USER1$/check_linux_use -m tcp
}
```

## cpu

Reads `/proc/stat` and the 1-minute load from `/proc/loadavg`. Busy percent is everything except idle and iowait.

`-w` and `-c` are `busy%,iowait%,steal%`. Defaults: `-w 90,20,10 -c 98,50,25`.

Also alerts when runnable tasks (`procs_running`) exceed the online CPU count (WARNING) or twice that count (CRITICAL). Those limits are not set by `-w` or `-c`.

`blocked`, `load1`, and `hotcpu` are reported and graphed. They do not change the exit code. `hotcpu` is the busiest single CPU in the sample; its perfdata thresholds are fixed at 90 and 100.

## mem

Reads `/proc/meminfo` and `pswpin` / `pswpout` from `/proc/vmstat`. Available memory is `MemAvailable`, or `MemFree + Buffers + Cached` when `MemAvailable` is absent.

`-w` and `-c` are `available%,swap_pages_per_sec`. Defaults: `-w 10,1 -c 5,100`.

WARNING when available percent is at or below the warn value, or swap in+out reaches the warn rate. CRITICAL at the crit values. `swap_used` is reported only.

## disk

Reads `/proc/diskstats` for whole disks named `sd*`, `vd*`, `xvd*`, `hd*`, `nvme*n*`, or `mmcblk*`. Partitions are skipped.

`-w` and `-c` are `await_ms,util%`. Defaults: `-w 20,60 -c 100,80`.

`await` is checked on every matched disk. `util` is checked only when `/sys/block/<dev>/queue/rotational` is `1`. `r/s`, `w/s`, and `aqu` are reported only. UNKNOWN if no disk matches.

## net

Reads `/proc/net/dev`. Skips `lo` and names starting with `veth`, `br-`, `docker`, `virbr`, `bridge`, `vnet`, `tap`, or `tun`.

Without commas, `-w` and `-c` are fault rates per second (rx/tx errs, drops, and fifo). Defaults: `-w 1 -c 50`.

With commas, `-w` is `faults_per_sec,util%,link_megabits` and `-c` is `faults_per_sec,util%`. Link speed is taken from `-w` only. Utilization is `(rx+tx bytes) * 8 / (megabits * 1000000)`, capped at 100, and is alerted only when link speed is non-zero. Example for a 10 Gbit/s link: `-w 1,70,10000 -c 50,90`.

UNKNOWN if no interface remains after the skip list.

## tcp

Reads the `Tcp` counters in `/proc/net/snmp`: established connections, outbound segments, retransmitted segments, and inbound errors.

`-w` and `-c` are the retransmit percentage of outbound segments in the sample. Defaults: `-w 1 -c 5`.

The percentage is judged only when the sample has at least 100 outbound segments. Below that, the count is still printed and the exit code stays OK unless `InErrs` increased. Any increase in `InErrs` is WARNING.
