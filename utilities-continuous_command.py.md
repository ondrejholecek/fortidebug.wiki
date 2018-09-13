# Summary
Runs a specific command every x seconds. If VDOMs are enabled on the unit, you can choose whether to run this command in "global" context or in a specific VDOM context. If you don't care about the specific VDOM, you can run it in a management vdom.

You can also use the "--grep" option to only display lines matching the regular expression.

## Example:

```
$ ./continuous_command.py --host 10.0.0.1 --cycle-time 10 --command "get sys perf stat" --grep '^Memory:|^CPU states:'
[2018-09-04 12:04:13+02:00] (get_sys_perf_stat) CPU states: 0% user 1% system 0% nice 99% idle 0% iowait 0% irq 0% softirq
[2018-09-04 12:04:13+02:00] (get_sys_perf_stat) Memory: 16449724k total, 3191696k used (19%), 13258028k free (81%)
[2018-09-04 12:04:23+02:00] (get_sys_perf_stat) CPU states: 0% user 0% system 0% nice 100% idle 0% iowait 0% irq 0% softirq
[2018-09-04 12:04:23+02:00] (get_sys_perf_stat) Memory: 16449724k total, 3191796k used (19%), 13257928k free (81%)
```