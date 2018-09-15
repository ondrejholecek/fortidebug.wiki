# Summary

This is similar to FortiGate's `diagnose sys top` program.

The statistics are collected for `--collect-time` seconds in each cycle.

## Features

- Also the kernel threads are shown.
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


# Example

```
$ ./cputop.py --host 10.0.0.1
[2018-09-04 12:41:36+02:00] (pcpu) Overall CPU utilization: 9.7 % user, 20.1 % system, 1159.9 % idle
[2018-09-04 12:41:36+02:00] (pcpu) Overall CPU utilization: 0.0 % iowait, 0.7 % irq, 1.4 % softirq
[2018-09-04 12:41:36+02:00] (pcpu) Applied filters: TOP[25] SORT[total]
[2018-09-04 12:41:36+02:00] (pcpu)                                  OF CONSUMED      GLOBAL
[2018-09-04 12:41:36+02:00] (pcpu)    PID NAME             STATE   USER  SYSTEM    USER  SYSTEM  CPU#
[2018-09-04 12:41:36+02:00] (pcpu)    201 np6_0                S    0.0    34.5     0.0     6.9     2
[2018-09-04 12:41:36+02:00] (pcpu)    202 np6_1                S    0.0    34.5     0.0     6.9     0
[2018-09-04 12:41:36+02:00] (pcpu)    257 snmpd                S    0.0    27.6     0.0     5.6     6
[2018-09-04 12:41:36+02:00] (pcpu)  11998 newcli               S   21.4     3.4     2.1     0.7     4
[2018-09-04 12:41:36+02:00] (pcpu)  11995 sshd                 R   14.3     6.9     1.4     1.4     2
[2018-09-04 12:41:36+02:00] (pcpu)    200 bcmLINK.0            S    0.0    13.8     0.0     2.8     4
[2018-09-04 12:41:36+02:00] (pcpu)    260 hasync               S    0.0     3.4     0.0     0.7     0
[2018-09-04 12:41:36+02:00] (pcpu)    328 ipsengine            S    0.0     3.4     0.0     0.7    10
[2018-09-04 12:41:36+02:00] (pcpu)      1 initXXXXXXXXXXX      S    0.0     0.0     0.0     0.0     8
[...]
```
