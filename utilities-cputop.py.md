# Summary

This is similar to FortiGate's `diagnose sys top` program.

The statistics are collected for `--collect-time` seconds in each cycle.

## Features

- Also the kernel threads are shown.
- Shows PID (process ID) as well as PPID (parent process ID) and allows filtering on them.
- CPU # the process was last seen running on is shown.
- CPU utilization is split between "kernel" and "userland" utilization for each process.
- Displays also the "global" utilization (percentage of all possible CPU ticks).
- Displays "of consumed" utilization (percentage out of the running processes - ie. not counting the idle CPU ticks).

## Not supported

- It **does not** display any memory statistics.

## Sort algorithms

Different sorting algorithms can be applied. The command line option `--sort-by` can be following:
- `user` The processes consuming the most of the CPU in userspace are on the top.
- `system` The processes consuming the most of the CPU in kernel are on the top.
- `total` The CPU consumption in userspace and kernel is summarised and the processes with the biggest number are on the top.
- `pid` Sort by process ID.

## Filters

- By default all the processes are shown, but if you want to limit the number of processes to show in each cycle, use `--max` command line option.

- To show only processes with specific name(s) use the `--process-name` command line option, which is the regular expression. To include more different processes, use the `|` syntax.

- To show only processes in specific state use one or more `--state` command line option(s) with the state letter as the value (R, S, D, Z, ...).

- To show only processes running on specific CPU(s) use one or more `--cpu` command line option(s) with the value being the CPU number.

- To show only processes with specific process ID (PID) use one or more `--pid` command line options(s). For filtering based on parent process ID (PPID) use one or more `--ppid` command line options(s). These two can be combined to show processes matching either of them. To negate the selection, use `--negate-pid` switch. There are also aliases `--system` to shown only kernel (PPID 2) processes and `--userland` to show non-kernel processes (PPID > 2).

# Example

### Show all processes including kernel threads

```
$ ./cputop.py --host 10.0.0.1 --max 30

CPU per process utilization    (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-03 13:06:50+01:00] (pcpu) Overall CPU utilization: 424.1 % user, 89.1 % system, 162.6 % idle
[2019-03-03 13:06:50+01:00] (pcpu) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 149.3 % softirq
[2019-03-03 13:06:50+01:00] (pcpu) Applied filters: TOP[30] SORT[total]
[2019-03-03 13:06:50+01:00] (pcpu)                                         OF CONSUMED      GLOBAL
[2019-03-03 13:06:50+01:00] (pcpu)    PID   PPID NAME             STATE   USER  SYSTEM    USER  SYSTEM  CPU#
[2019-03-03 13:06:50+01:00] (pcpu)    232      1 updated              R    3.5    64.2    14.9    57.2     2
[2019-03-03 13:06:50+01:00] (pcpu)   9312    218 ipsengine            R   12.8    44.2    54.2    39.4     0
[2019-03-03 13:06:50+01:00] (pcpu)   9316    218 ipsengine            R   11.6    30.0    49.0    26.7     6
[2019-03-03 13:06:50+01:00] (pcpu)   9315    218 ipsengine            R   14.4    18.3    60.9    16.3     4
[2019-03-03 13:06:50+01:00] (pcpu)   9313    218 ipsengine            S   12.3    14.2    52.0    12.6     3
[2019-03-03 13:06:50+01:00] (pcpu)   9311    218 ipsengine            S   12.8    10.8    54.2     9.7     1
[2019-03-03 13:06:50+01:00] (pcpu)   9317    218 ipsengine            S   13.7     8.3    57.9     7.4     7
[2019-03-03 13:06:50+01:00] (pcpu)   9314    218 ipsengine            S   13.8     3.3    58.7     3.0     5
[2019-03-03 13:06:50+01:00] (pcpu)    262    212 miglogd              S    1.6    10.8     6.7     9.7     3
[2019-03-03 13:06:50+01:00] (pcpu)    260    212 miglogd              R    2.1     6.7     8.9     5.9     2
[2019-03-03 13:06:50+01:00] (pcpu)    263    212 miglogd              S    2.5     5.8    10.4     5.2     3
[2019-03-03 13:06:50+01:00] (pcpu)    261    212 miglogd              S    2.8     5.0    11.9     4.5     3
[2019-03-03 13:06:50+01:00] (pcpu)    179      2 np6_1                S    0.0     7.5     0.0     6.7     7
[2019-03-03 13:06:50+01:00] (pcpu)    178      2 np6_0                S    0.0     6.7     0.0     5.9     5
[2019-03-03 13:06:50+01:00] (pcpu)    212      1 miglogd              S    0.9     5.0     3.7     4.5     3
[2019-03-03 13:06:50+01:00] (pcpu)    177      2 bcmLINK.0            S    0.0     3.3     0.0     3.0     6
[...]
```

### Show just IPS-related processes and refresh every second

```
$ ./cputop.py --host 10.0.0.1 --max 30 --collect 1 --process ips

CPU per process utilization    (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-03 13:09:47+01:00] (pcpu) Overall CPU utilization: 431.8 % user, 88.4 % system, 137.7 % idle
[2019-03-03 13:09:47+01:00] (pcpu) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 146.1 % softirq
[2019-03-03 13:09:47+01:00] (pcpu) Applied filters: NAME[ips] TOP[30] SORT[total]
[2019-03-03 13:09:47+01:00] (pcpu)                                         OF CONSUMED      GLOBAL
[2019-03-03 13:09:47+01:00] (pcpu)    PID   PPID NAME             STATE   USER  SYSTEM    USER  SYSTEM  CPU#
[2019-03-03 13:09:47+01:00] (pcpu)   9312    218 ipsengine            R   12.3    48.4    53.0    42.8     0
[2019-03-03 13:09:47+01:00] (pcpu)   9315    218 ipsengine            R   11.4    29.5    49.3    26.1     4
[2019-03-03 13:09:47+01:00] (pcpu)   9316    218 ipsengine            R   11.9    27.4    51.2    24.2     6
[2019-03-03 13:09:47+01:00] (pcpu)   9313    218 ipsengine            S   12.1    11.6    52.1    10.2     3
[2019-03-03 13:09:47+01:00] (pcpu)   9317    218 ipsengine            R   12.5     8.4    54.0     7.4     7
[2019-03-03 13:09:47+01:00] (pcpu)   9311    218 ipsengine            R   12.9     7.4    55.8     6.5     1
[2019-03-03 13:09:47+01:00] (pcpu)   9314    218 ipsengine            S   13.4     4.2    57.7     3.7     5
[2019-03-03 13:09:47+01:00] (pcpu)    218      1 ipsmonitor           S    0.0     0.0     0.0     0.0     7
[2019-03-03 13:09:47+01:00] (pcpu)    254    218 ipshelper            S    0.0     0.0     0.0     0.0     7
```

### Show only kernel threads

```
$ ./cputop.py --host 10.109.48.162 --max 30 --system

CPU per process utilization    (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-03 13:11:21+01:00] (pcpu) Overall CPU utilization: 396.4 % user, 85.4 % system, 141.6 % idle
[2019-03-03 13:11:21+01:00] (pcpu) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 145.2 % softirq
[2019-03-03 13:11:21+01:00] (pcpu) Applied filters: TOP[30] SORT[total]
[2019-03-03 13:11:21+01:00] (pcpu)                                         OF CONSUMED      GLOBAL
[2019-03-03 13:11:21+01:00] (pcpu)    PID   PPID NAME             STATE   USER  SYSTEM    USER  SYSTEM  CPU#
[2019-03-03 13:11:21+01:00] (pcpu)    179      2 np6_1                R    0.0     7.5     0.0     6.4     2
[2019-03-03 13:11:21+01:00] (pcpu)    178      2 np6_0                R    0.0     6.7     0.0     5.7     2
[2019-03-03 13:11:21+01:00] (pcpu)    177      2 bcmLINK.0            S    0.0     4.2     0.0     3.6     2
[2019-03-03 13:11:21+01:00] (pcpu)     15      2 ksoftirqd/2          R    0.0     3.3     0.0     2.8     2
[2019-03-03 13:11:21+01:00] (pcpu)      3      2 ksoftirqd/0          S    0.0     2.5     0.0     2.1     0
[2019-03-03 13:11:21+01:00] (pcpu)     23      2 ksoftirqd/4          S    0.0     0.8     0.0     0.7     4
[2019-03-03 13:11:21+01:00] (pcpu)     31      2 ksoftirqd/6          S    0.0     0.8     0.0     0.7     6
[...]
```