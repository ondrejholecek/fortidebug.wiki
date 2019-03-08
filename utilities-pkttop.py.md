# Summary

Collect packet distribution size counters and display the differences every `--collect-time`.

⚠️ This can only count packets that are processed by FortiOS kernel. Packets processed by any NP are not counted.

⚠️ Be cautious when using this utility, as it seems that not all packets that appear in the kernel are really counted (... to be investigated later)

## Parameters

The utility will keep a certain history on the screen. By default it is 45 historical statistics, but it can be changed with `--history` command line parameters. 

By default the number of packets is shown as packets per second. If you want to see the plain differences between cycles, use `--raw` command line option. The outgoing number will in the case show the number of packets per `--collect-time`.

Sometimes one is interested in the percentage of packets of certain size rather than the real number, in that case add `--percentage` command line option and all the counters (except total packets count) will be in percents of total packets per interval.


# Output

On the top of the screen the overall CPU utilization is displayed. The overall means that the maximum percentage is the number of cores * 100. 

Then in the statistics, the first column `history` says how old the line is with the relation to the current time (time shown at the beginning of the line). The newest statistics has `history` shown as `0`. The line collected 10 seconds ago shows `-10`.

Then there are columns for different packet size ranges.

The last column counts all the packet together. If `--percentage` is used to show percents instead of the real numbers, this column still shows the real number of total packets.

## Example

### Collect data every 5 seconds and keep 10 historical lines

```
$ ./pkttop.py --host 10.0.0.1 --collect 5 --hist 10
Packet size distribution   (written by Ondrej Holecek <oholecek@fortinet.com>)
[2019-03-08 17:34:15+01:00] (pkttop) Overall CPU utilization: 2.0 % user, 17.0 % system, 1180.0 % idle
[2019-03-08 17:34:15+01:00] (pkttop) Overall CPU utilization: 0.0 % iowait, 0.0 % irq, 1.0 % softirq
[2019-03-08 17:34:15+01:00] (pkttop) Applied filters: CNTS[diff] PERC[no] HIST[10]
[2019-03-08 17:34:15+01:00] (pkttop)  history |        <= 63 |    <64, 127> |   <128, 255> |   <256, 383> |   <384, 511> |   <512, 767> |  <768, 1023> | <1024, 1279> | <1280, 1500> |      >= 1501 |   total pkts |
[2019-03-08 17:34:15+01:00] (pkttop)        0 |            7 |            5 |           20 |            0 |           16 |            3 |            0 |           11 |            0 |            0 |           62 |
[2019-03-08 17:34:15+01:00] (pkttop)       -5 |            7 |            9 |            1 |            1 |           21 |            3 |            0 |           11 |            0 |            0 |           53 |
[2019-03-08 17:34:15+01:00] (pkttop)      -10 |            9 |            7 |            2 |            1 |           14 |            1 |            1 |           11 |            0 |            0 |           46 |
[2019-03-08 17:34:15+01:00] (pkttop)      -15 |            6 |            3 |            1 |            0 |            9 |            1 |            0 |           11 |            0 |            0 |           31 |
[2019-03-08 17:34:15+01:00] (pkttop)      -20 |           10 |            6 |            3 |            0 |           13 |            3 |            0 |           11 |            0 |            0 |           46 |
[2019-03-08 17:34:15+01:00] (pkttop)      -25 |            9 |            2 |            2 |            0 |           19 |            3 |            0 |           11 |            0 |            0 |           46 |
[2019-03-08 17:34:15+01:00] (pkttop)      -30 |            8 |            6 |            2 |            0 |           18 |            3 |            0 |           11 |            0 |            0 |           48 |
[2019-03-08 17:34:15+01:00] (pkttop)      -35 |            7 |            4 |            1 |            0 |            7 |            1 |            0 |           11 |            0 |            0 |           31 |
[2019-03-08 17:34:15+01:00] (pkttop)      -40 |           10 |            6 |            2 |            1 |           13 |            3 |            0 |           11 |            0 |            0 |           46 |
[2019-03-08 17:34:15+01:00] (pkttop)      -45 |           10 |            5 |            1 |            0 |           14 |            3 |            0 |           11 |            0 |            0 |           44 |
[2019-03-08 17:34:15+01:00] (pkttop)      -50 |            9 |            6 |           20 |            1 |           19 |            3 |            0 |           11 |            0 |            0 |           69 |
```