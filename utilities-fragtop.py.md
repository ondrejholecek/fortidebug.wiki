# Summary

Shows the number of fragmented packets received by the kernel and the number of reassembled packets. On the outgoing side it also shows how many packets had to be fragmented and how many fragments were sent on wire. It also shows error counters for both directions.

By default it also saves the system (and IRQ) CPU utilization during every collection interval.

As usual, the utility collects the info from kernel every `--collect-time`. 

## Parameters 

The utility will keep a certain history on the screen. By default it is 45 historical statistics, but it can be changed with --history command line parameters.

By default the number of packets is shown as packets per second. If you want to see the plain differences between cycles, use --raw command line option. The outgoing number will in the case show the number of packets per --collect-time.

For each collection interval the percentage of system, hardware and software IRQ CPU utilization is saved and displayed together with each statistics. This can be disabled with `--no-cpu` command line option (for example when it is not fitting the screen).

# Output

On the top of the screen the overall CPU utilization is displayed. The overall means that the maximum percentage is the number of cores * 100.

Then in the statistics, the first column history says how old the line is with the relation to the current time (time shown at the beginning of the line). The newest statistics has history shown as 0. The line collected 10 seconds ago shows -10.

Then the is a section of columns called `Received fragments reassembly counters`. All counters in this section are relevant for received direction. Following columns are shown:
* `fragments` How many fragmented packets ("pieces") were received. 
* `packets` How many full packets were reassembled from the `fragments` received.
* `timeout` How many packets were not reassembled because of the timeout happened (some `fragments` were missing).
* `error` How many packets were not reassembled because of some other error.

Next section is relevant for the packets in the outgoing direction that had to be fragmented:
* `packets` The number of too big packets that needed to be fragmented.
* `fragments` The number of resulting fragments ("pieces").
* `unable` How many packets were not sent because it wasn't possible to fragment them (for example due to the DF bit set).

⚠️ Keep in mind that some kind of traffic can appear twice - for example ping with fragmented packets going through the FortiGate to the destination will be counted as incoming once on the internal interface (ping request) and once on the WAN interface (fragmented ping response). The same applied for the outgoing direction.


And the last section (if not disabled with `--no-cpu` option) shows the CPU utilization for each interval. Keep in mind that it is summarized over all the CPUs in the system, so the maximum is the number of cores * 100.
* `system%` System CPU utilization.
* `irq%` Hardware IRQ handlers CPU utilization.
* `softirq%' SoftIRQ handlers CPU utilization.

## Example

### Collect statistics every second and show 10 additional lines of history.

You can see that in the last 10 seconds there were some fragmented packets received, reassembled, and forwarded. 

```
$ ./fragtop.py --host 10.0.0.1 --collect 1  --history 10

Packet fragmentation   (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-08 18:09:21+01:00] (fragtop) Overall CPU utilization: 1.0 % user, 19.0 % system, 1173.0 % idle
[2019-03-08 18:09:21+01:00] (fragtop) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 1.0 % softirq
[2019-03-08 18:09:21+01:00] (fragtop) Applied filters: CNTS[diff] HIST[10]
[2019-03-08 18:09:21+01:00] (fragtop)          |     Received fragments reassembly counters    |  Outgoing fragmentation counters  |   Historical CPU percentage    |
[2019-03-08 18:09:21+01:00] (fragtop)  history | fragments |   packets |   timeout |     error |   packets | fragments |    unable |  system% |     irq% | softirq% |
[2019-03-08 18:09:21+01:00] (fragtop)        0 |        20 |         3 |         0 |         0 |         0 |         0 |         0 |       19 |        0 |        1 |
[2019-03-08 18:09:21+01:00] (fragtop)       -1 |         0 |         0 |         0 |         0 |         0 |         0 |         0 |        9 |        0 |        1 |
[2019-03-08 18:09:21+01:00] (fragtop)       -2 |        46 |        16 |         0 |         0 |        16 |        46 |         0 |       17 |        0 |        1 |
[2019-03-08 18:09:21+01:00] (fragtop)       -3 |        79 |         8 |         0 |         0 |         7 |        77 |         0 |       11 |        0 |        0 |
[2019-03-08 18:09:21+01:00] (fragtop)       -4 |      2976 |       271 |         0 |         0 |       271 |      2976 |         0 |       16 |        0 |        1 |
[2019-03-08 18:09:21+01:00] (fragtop)       -5 |      2866 |       261 |         0 |         0 |       261 |      2866 |         0 |       21 |        1 |        1 |
[2019-03-08 18:09:21+01:00] (fragtop)       -6 |      2926 |       266 |         0 |         0 |       266 |      2926 |         0 |       16 |        1 |        3 |
[2019-03-08 18:09:21+01:00] (fragtop)       -7 |      2896 |       264 |         0 |         0 |       264 |      2896 |         0 |        9 |        0 |        0 |
[2019-03-08 18:09:21+01:00] (fragtop)       -8 |      2226 |       202 |         0 |         0 |       202 |      2226 |         0 |        6 |        0 |        2 |
[2019-03-08 18:09:21+01:00] (fragtop)       -9 |         6 |         1 |         0 |         0 |         1 |         6 |         0 |       13 |        0 |        1 |
[2019-03-08 18:09:21+01:00] (fragtop)      -10 |         0 |         0 |         0 |         0 |         0 |         0 |         0 |       21 |        0 |        1 |
```