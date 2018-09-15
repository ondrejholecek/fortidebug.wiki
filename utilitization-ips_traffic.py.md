# Summary

This utility continuously parses the output of "diagnose ips session stat" and displays various IPS session statistics.

It can show (everything per engine + summary):
- TCP/UDP/ICMP/IP sessions currently in use.
- TCP/UDP/ICMP/IP sessions currently active.
- Based on "totals" it can calculate the average number of sessions per second.
   - This was verified with FortiTester.
- Recent packets per seconds as reported by the IPS engine
   - Already counted in both direction together by IPSE
   - This was verified with FortiTester.
- Recent bits per seconds as reported by the IPS engine.
   - This was verified with FortiTester.


You can enable each counter independently (by default all are disabled so it will not display anything), or you can use `--all-counters` to enable all known counters (in that case you may also want to use `--empty-line` parameter to print an empty line after each cycle to make the output more human readable).

Following command line options to enable counters are currently recognized:
- `--sessions-in-use`           Show all sessions in use at each moment.
- `--recent-pps`                Show recent packets per second.
- `--recent-bps`                Show recent bits per second.
- `--tcp-sessions-in-use`       Show TCP sessions in use at each moment.
- `--udp-sessions-in-use`       Show UDP sessions in use at each moment.
- `--icmp-sessions-in-use`      Show ICMP sessions in use at each moment.
- `--ip-sessions-in-use`        Show IP sessions in use at each moment.
- `--tcp-sessions-active`       Show TCP sessions active at each moment.
- `--udp-sessions-active`       Show UDP sessions active at each moment.
- `--icmp-sessions-active`      Show ICMP sessions active at each moment.
- `--ip-sessions-active`        Show IP sessions active at each moment.
- `--tcp-sessions-per-second`   Show TCP sessions per second.
- `--udp-sessions-per-second`   Show UDP sessions per second.
- `--icmp-sessions-per-second`  Show ICMP sessions per second.
- `--ip-sessions-per-second`    Show IP sessions per second.
- `--all-sessions-per-second`   Show all sessions per second.

*Note: For some reason (not only but mainly when somebody else is debugging on the save device) the output of the 
command it not always correct (and showing all the IPS engines). This is because the IPSE outputs for different users are mixed together. The program can recognise the problem, because it knows how many IPS engines there are running. In that case the error is printed. If this only happens occasionally, it is not really a problem.*

## Additional notes

By default, the headers (first line) is shown only as the first line in the whole output. However, with `--repeat-header` command line option, the same header line can be repeated every x lines.

# Example

```
$ ./ips_traffic.py --host 10.0.0.1 --cycle-time 5 --empty-line --recent-pps --recent-bps --all-sessions-per-second
[2018-09-06 18:23:51+02:00] (ips_traffic) counter        IPSE#1   IPSE#2   IPSE#3   IPSE#4   IPSE#5   IPSE#6   IPSE#7   IPSE#8   IPSE#9  IPSE#10        total
[2018-09-06 18:23:51+02:00] (ips_traffic) rec_packps      29160    28959    29354    29047    29229    28733    29275    29322    29315    29336       291730
[2018-09-06 18:23:51+02:00] (ips_traffic) rec_bitps      29.20m   29.00m   29.40m   29.09m   29.27m   28.78m   29.32m   29.36m   29.36m   29.38m      292.16m

[2018-09-06 18:23:56+02:00] (ips_traffic) rec_packps      29256    29024    29014    29443    29239    28716    29743    29322    29315    29336       292408
[2018-09-06 18:23:56+02:00] (ips_traffic) rec_bitps      29.30m   29.07m   29.06m   29.48m   29.28m   28.76m   29.79m   29.36m   29.36m   29.38m      292.83m
[2018-09-06 18:23:56+02:00] (ips_traffic) all_s_p_sec      4225     4183     4158     4155     4238     4151     4252     4152     4320     4124        41958

[2018-09-06 18:24:01+02:00] (ips_traffic) rec_packps      29635    29345    29260    29273    29568    29030    29795    29011    30136    28876       293929
[2018-09-06 18:24:01+02:00] (ips_traffic) rec_bitps      29.68m   29.39m   29.30m   29.32m   29.61m   29.07m   29.84m   29.05m   30.18m   28.92m      294.35m
[2018-09-06 18:24:01+02:00] (ips_traffic) all_s_p_sec      4264     4254     4175     4201     4208     4123     4232     4171     4276     4183        42087
```
