# Summary

Collects the hardware and software interrupt counters and calculates the number of interrupt handlers executed in last x seconds. 

The interrupt handlers are sorted and displayed together with the CPU number in top-like output. 

## Interrupt types

By default both hardware interrupts and softirqs are shown. Either of those can be hidden by using command line parameter `--no-soft` or `--no-hard`. Current settings can be see in the `TYPE` field in the "Applied filters" header.

## Per CPU(-core) interrupts vs. summarized

By default, for every interrupt handler there are as many lines as the number of CPU(core)s in the system. That is because when a new interrupt request is received, it can be handled on any of the available CPUs and the occurrences on each CPU are calculated independently. In this utility this mode is recognized by `CPU[separate]` status in "Applied filters" header.

_Note: While the explanation above is correct, in FortiOS a lot of hardware interrupts are bound to a specific CPU ("SMP IRQ affinity"). In that case only the counters associated with that CPU will group and the counters for the other CPUs will stay at 0. That is not a problem because those lines will be at the very bottom of the output and most probably filtered out by the `--max` parameter._

If you are not interested in the distribution of the handlers among different CPUs, you can use the `--summarize` parameter. That will summarize the handler occurrences over all the CPUs and display it as a single line. This mode can be recognized by seeing `CPU[total]` in the "Applied filters" header.

It is also possible to summarize only counters for specific CPUs and ignore the others. In that case use `--cpu x` parameter on the command line, where the `x` is replaced by the CPU number. This parameter can be specified multiple times with different CPUs. This mode can be recognized by seeing the CPU header with the CPU numbers that are summarized (like `CPU[0,6,7]` for cores 0, 6 and 7) in the "Applied filters" header.

## Other parameters

* `--collect-time` How long the collecting cycle lasts. The longer cycle hides short time peaks.
* `--max` Maximum count of interrupt handlers to show on screen. The lines are sorted from the highest number of handler `RUNS` in the last interval, so the lines being dropped by this option should be the least significant ones. Specifying `0` causes displaying all available data except the lines with zero `RUNS` (use `--show-zeros` to display that as well).


# Outputs

## Format

First two lines show system wide CPU utilization (where the maximal percentage is the number of cores * 100):
```
[2019-03-02 19:58:54+01:00] (inttop) Overall CPU utilization: 429.0 % user, 94.0 % system, 137.0 % idle
[2019-03-02 19:58:54+01:00] (inttop) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 142.0 % softirq
```

Next line displays the applied filters in different fields: 
* `CPU` Shows how the handler runs are(n't) summarized across the CPUs (see [Per CPU(-core) interrupts vs. summarized](https://github.com/ondrejholecek/fortidebug/wiki/utilities-inttop.py#per-cpu-core-interrupts-vs-summarized) section for more information).
* `TYPE` Shows `soft` if softirqs are displayed, `hard` is hardware interrupts are displayed, or both.
* `TOP` If present, it shows the maximum number of lines that can be displayed. 
* `ZERO` Can be `yes` or `no` and indicates whether the handlers that never ran are included.
```
[2019-03-02 19:58:54+01:00] (inttop) Applied filters: CPU[total] TOP[30] TYPE[soft,hard] ZERO[no]
```

The rest are the interrupt handler counters. 
* `LINE` Shows the IRQ number of the interrupt name if it is not hardware-based. 
* `SOURCE` Can be either `H` for hardware interrupt or `S` for softirq. 
* `CPU(s)` Contains the core number associated with the interrupt handler (when summarization is disabled by default) or the string `total` when summarizing over all the CPUs or the string `selected` when summarizing only over specific CPUs.
* `RUNS` Shows the number of the interrupt handler executions in the last interval.
* `PERC` Out of all different handler runs in the interval, how many percents this handler did. **Be careful** as this is not based on CPU time but rather on the number of runs (... and a single run of different handlers can take different time and consume different amount of CPU resources). This is also calculated independently for hardware and software interrupts (ie. there can be two lines showing 100 % for example).
* `DESCRIPTION` Description of the interrupt handler. Some descriptions are taken directly from kernel and some are added by this utility to improve intelligibility. Descriptions that are too long and cut.
```
[2019-03-02 19:58:54+01:00] (inttop) LINE        SOURCE    CPU(s)       RUNS PERC  DESCRIPTION
[2019-03-02 19:58:54+01:00] (inttop) NET_RX           S     total     163962   87  Incoming packets (NAPI)
[2019-03-02 19:58:54+01:00] (inttop) 98               H     total      93745   30  np6_1-nturbo-tx-rx0
[...]
```

## Examples

### Show top 30 handlers on a specific CPUs

By default software and hardware interrupts are mixed together. 

```
$ ./inttop.py --host 1.2.3.4 --max 30 --collect-time 1

Interrupt lines utilization    (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-02 19:39:03+01:00] (inttop) Overall CPU utilization: 401.0 % user, 88.0 % system, 156.0 % idle
[2019-03-02 19:39:03+01:00] (inttop) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 159.0 % softirq
[2019-03-02 19:39:03+01:00] (inttop) Applied filters: CPU[separate] TOP[30] TYPE[soft,hard]
[2019-03-02 19:39:03+01:00] (inttop) LINE        SOURCE    CPU(s)       RUNS PERC  DESCRIPTION
[2019-03-02 19:39:03+01:00] (inttop) 98               H         2      94668   30  np6_1-nturbo-tx-rx0
[2019-03-02 19:39:03+01:00] (inttop) NET_RX           S         2      66689   35  Incoming packets (NAPI)
[2019-03-02 19:39:03+01:00] (inttop) NET_RX           S         0      43631   23  Incoming packets (NAPI)
[2019-03-02 19:39:03+01:00] (inttop) NET_RX           S         6      27815   14  Incoming packets (NAPI)
[2019-03-02 19:39:03+01:00] (inttop) 100              H         6      27774    9  np6_1-tx-rx3
[2019-03-02 19:39:03+01:00] (inttop) NET_RX           S         4      27225   14  Incoming packets (NAPI)
[2019-03-02 19:39:03+01:00] (inttop) 96               H         4      27177    8  np6_1-tx-rx2
[2019-03-02 19:39:03+01:00] (inttop) 101              H         0      26102    8  np6_1-tx-rx4
[2019-03-02 19:39:03+01:00] (inttop) 94               H         0      25970    8  np6_1-tx-rx0
[2019-03-02 19:39:03+01:00] (inttop) 102              H         2      24087    7  np6_1-tx-rx5
[2019-03-02 19:39:03+01:00] (inttop) 95               H         2      23533    7  np6_1-tx-rx1
[2019-03-02 19:39:03+01:00] (inttop) 83               H         3       7803    2  np6_0-nturbo-ips-2
[2019-03-02 19:39:03+01:00] (inttop) 85               H         5       7043    2  np6_0-nturbo-ips-4
[2019-03-02 19:39:03+01:00] (inttop) 82               H         1       6922    2  np6_0-nturbo-ips-1
[2019-03-02 19:39:03+01:00] (inttop) 87               H         7       6841    2  np6_0-nturbo-ips-6
[2019-03-02 19:39:03+01:00] (inttop) RES              H         5       4779    1  Rescheduling interrupts
[2019-03-02 19:39:03+01:00] (inttop) RES              H         7       4240    1  Rescheduling interrupts
[2019-03-02 19:39:03+01:00] (inttop) 84               H         4       4008    1  np6_0-nturbo-ips-3
[2019-03-02 19:39:03+01:00] (inttop) 86               H         6       3979    1  np6_0-nturbo-ips-5
[2019-03-02 19:39:03+01:00] (inttop) RCU              S         2       3765    1  Kernel housekeeping
[2019-03-02 19:39:03+01:00] (inttop) RES              H         4       3387    1  Rescheduling interrupts
[2019-03-02 19:39:03+01:00] (inttop) RES              H         6       2991    0  Rescheduling interrupts
[2019-03-02 19:39:03+01:00] (inttop) TASKLET          S         0       2642    1  Normal priority tasklet
[2019-03-02 19:39:03+01:00] (inttop) TASKLET          S         2       2525    1  Normal priority tasklet
[2019-03-02 19:39:03+01:00] (inttop) RCU              S         0       2479    1  Kernel housekeeping
[2019-03-02 19:39:03+01:00] (inttop) RES              H         1       1927    0  Rescheduling interrupts
[2019-03-02 19:39:03+01:00] (inttop) RCU              S         6       1569    0  Kernel housekeeping
[2019-03-02 19:39:03+01:00] (inttop) TASKLET          S         6       1545    0  Normal priority tasklet
[2019-03-02 19:39:03+01:00] (inttop) RCU              S         4       1539    0  Kernel housekeeping
[2019-03-02 19:39:03+01:00] (inttop) TASKLET          S         4       1536    0  Normal priority tasklet
```

### Show to 30 softirq handlers with all CPU counters summarized to one line

In this case only 6 softirqs are present, therefore only 6 lines are printed.

```
$ ./inttop.py --host 1.2.3.4 --max 30 --summarize --no-hard

Interrupt lines utilization    (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-02 19:44:58+01:00] (inttop) Overall CPU utilization: 443.0 % user, 87.0 % system, 124.0 % idle
[2019-03-02 19:44:58+01:00] (inttop) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 148.0 % softirq
[2019-03-02 19:44:58+01:00] (inttop) Applied filters: CPU[total] TOP[30] TYPE[soft]
[2019-03-02 19:44:58+01:00] (inttop) LINE        SOURCE    CPU(s)       RUNS PERC  DESCRIPTION
[2019-03-02 19:44:58+01:00] (inttop) NET_RX           S     total     162673   87  Incoming packets (NAPI)
[2019-03-02 19:44:58+01:00] (inttop) RCU              S     total      12391    6  Kernel housekeeping
[2019-03-02 19:44:58+01:00] (inttop) TASKLET          S     total      10356    5  Normal priority tasklet
[2019-03-02 19:44:58+01:00] (inttop) TIMER            S     total        800    0  Kernel housekeeping
[2019-03-02 19:44:58+01:00] (inttop) SCHED            S     total        100    0  Kernel housekeeping
[2019-03-02 19:44:58+01:00] (inttop) BLOCK            S     total          1    0  Block device (disk)
```

### Show all hardware interrupts with CPUs summarized, including those that never ran

```
./inttop.py --host 1.2.3.4 --max 0 --summarize --no-soft --show-zeros

Interrupt lines utilization    (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-02 19:48:05+01:00] (inttop) Overall CPU utilization: 426.0 % user, 99.0 % system, 134.0 % idle
[2019-03-02 19:48:05+01:00] (inttop) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 140.0 % softirq
[2019-03-02 19:48:05+01:00] (inttop) Applied filters: CPU[total] TYPE[hard]
[2019-03-02 19:48:05+01:00] (inttop) LINE        SOURCE    CPU(s)       RUNS PERC  DESCRIPTION
[2019-03-02 19:48:05+01:00] (inttop) 98               H     total      92941   30  np6_1-nturbo-tx-rx0
[2019-03-02 19:48:05+01:00] (inttop) 100              H     total      27598    9  np6_1-tx-rx3
[2019-03-02 19:48:05+01:00] (inttop) 96               H     total      27354    9  np6_1-tx-rx2
[2019-03-02 19:48:05+01:00] (inttop) 101              H     total      25905    8  np6_1-tx-rx4
[2019-03-02 19:48:05+01:00] (inttop) 94               H     total      25776    8  np6_1-tx-rx0
[2019-03-02 19:48:05+01:00] (inttop) 102              H     total      23784    7  np6_1-tx-rx5
[2019-03-02 19:48:05+01:00] (inttop) 95               H     total      23293    7  np6_1-tx-rx1
[2019-03-02 19:48:05+01:00] (inttop) RES              H     total      17766    5  Rescheduling interrupts
[2019-03-02 19:48:05+01:00] (inttop) 82               H     total       7389    2  np6_0-nturbo-ips-1
[2019-03-02 19:48:05+01:00] (inttop) 87               H     total       7175    2  np6_0-nturbo-ips-6
[2019-03-02 19:48:05+01:00] (inttop) 85               H     total       6960    2  np6_0-nturbo-ips-4
[2019-03-02 19:48:05+01:00] (inttop) 83               H     total       6924    2  np6_0-nturbo-ips-2
[2019-03-02 19:48:05+01:00] (inttop) 84               H     total       3814    1  np6_0-nturbo-ips-3
[2019-03-02 19:48:05+01:00] (inttop) 86               H     total       3793    1  np6_0-nturbo-ips-5
[2019-03-02 19:48:05+01:00] (inttop) LOC              H     total        800    0  Local timer interrupts
[2019-03-02 19:48:05+01:00] (inttop) 81               H     total        256    0  np6_0-nturbo-ips-0
[2019-03-02 19:48:05+01:00] (inttop) PMI              H     total         13    0  Performance monitoring in[...]
[2019-03-02 19:48:05+01:00] (inttop) NMI              H     total         13    0  Non-maskable interrupts
[2019-03-02 19:48:05+01:00] (inttop) 16               H     total         10    0  ehci_hcd:usb1, ehci_hcd:u[...]
[2019-03-02 19:48:05+01:00] (inttop) ERR              H     total          0    0  unknown
[2019-03-02 19:48:05+01:00] (inttop) 67               H     total          0    0  cp8_0_vpn2
[2019-03-02 19:48:05+01:00] (inttop) 104              H     total          0    0  np6_1-nturbo-err1
[2019-03-02 19:48:05+01:00] (inttop) 68               H     total          0    0  cp8_0_vpn3
[2019-03-02 19:48:05+01:00] (inttop) 88               H     total          0    0  np6_0-nturbo-ips-7
[2019-03-02 19:48:05+01:00] (inttop) 89               H     total          0    0  np6_0-tx-rx3
[2019-03-02 19:48:05+01:00] (inttop) 64               H     total          0    0  ahci
[2019-03-02 19:48:05+01:00] (inttop) 65               H     total          0    0  cp8_0_vpn0
[2019-03-02 19:48:05+01:00] (inttop) 66               H     total          0    0  cp8_0_vpn1
[2019-03-02 19:48:05+01:00] (inttop) CAL              H     total          0    0  Function call interrupts
[2019-03-02 19:48:05+01:00] (inttop) 69               H     total          0    0  cp8_0_kxp
[2019-03-02 19:48:05+01:00] (inttop) MIS              H     total          0    0  unknown
[2019-03-02 19:48:05+01:00] (inttop) 80               H     total          0    0  np6_0-nturbo-err0
[2019-03-02 19:48:05+01:00] (inttop) SPU              H     total          0    0  Spurious interrupts
[2019-03-02 19:48:05+01:00] (inttop) IWI              H     total          0    0  IRQ work interrupts
[2019-03-02 19:48:05+01:00] (inttop) 0                H     total          0    0  timer
[2019-03-02 19:48:05+01:00] (inttop) 3                H     total          0    0  serial
[2019-03-02 19:48:05+01:00] (inttop) 2                H     total          0    0  cascade
[2019-03-02 19:48:05+01:00] (inttop) 4                H     total          0    0  serial
[2019-03-02 19:48:05+01:00] (inttop) 8                H     total          0    0  rtc
[2019-03-02 19:48:05+01:00] (inttop) 97               H     total          0    0  np6_1-err0
[2019-03-02 19:48:05+01:00] (inttop) 77               H     total          0    0  np6_0-tx-rx2
[2019-03-02 19:48:05+01:00] (inttop) 75               H     total          0    0  np6_0-tx-rx0
[2019-03-02 19:48:05+01:00] (inttop) 74               H     total          0    0  cp8_1_kxp
[2019-03-02 19:48:05+01:00] (inttop) 73               H     total          0    0  cp8_1_vpn3
[2019-03-02 19:48:05+01:00] (inttop) 72               H     total          0    0  cp8_1_vpn2
[2019-03-02 19:48:05+01:00] (inttop) 71               H     total          0    0  cp8_1_vpn1
[2019-03-02 19:48:05+01:00] (inttop) 70               H     total          0    0  cp8_1_vpn0
[2019-03-02 19:48:05+01:00] (inttop) 90               H     total          0    0  np6_0-tx-rx4
[2019-03-02 19:48:05+01:00] (inttop) 92               H     total          0    0  np6_0-err1
[2019-03-02 19:48:05+01:00] (inttop) 79               H     total          0    0  np6_0-nturbo-tx-rx0
[2019-03-02 19:48:05+01:00] (inttop) 78               H     total          0    0  np6_0-err0
[2019-03-02 19:48:05+01:00] (inttop) 91               H     total          0    0  np6_0-tx-rx5
[2019-03-02 19:48:05+01:00] (inttop) 99               H     total          0    0  np6_1-nturbo-err0
[2019-03-02 19:48:05+01:00] (inttop) 17               H     total          0    0  uhci_hcd:usb3, uhci_hcd:u[...]
[2019-03-02 19:48:05+01:00] (inttop) 76               H     total          0    0  np6_0-tx-rx1
[2019-03-02 19:48:05+01:00] (inttop) 19               H     total          0    0  uhci_hcd:usb8, net2280
[2019-03-02 19:48:05+01:00] (inttop) 18               H     total          0    0  uhci_hcd:usb4, uhci_hcd:usb7
[2019-03-02 19:48:05+01:00] (inttop) 93               H     total          0    0  np6_0-nturbo-err1
[2019-03-02 19:48:05+01:00] (inttop) TLB              H     total          0    0  TLB shootdowns
[2019-03-02 19:48:05+01:00] (inttop) 103              H     total          0    0  np6_1-err1
```