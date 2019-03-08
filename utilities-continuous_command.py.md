# Summary

Runs a specific command every `--cycle-time` seconds. 

If VDOMs are enabled on the unit, the command is run in "global" context by default. You can use `--mgmt-vdom` command line option to run in it the current management VDOM, or `--vdom` to use a specific VDOM name.

The `--command` option can repeat to run multiple commands. If the context in some commands need to be different from the context set by the other parameters, you can start the command with `<...>` modifier:
- `<>` Means to run the command in management VDOM.
- `<global>` Means to run it in global context.
- `<vdom_name>` Will run the command in the context of VDOM "vdom_name". 

You can also use the "--grep" option to only display lines matching the regular expression.

# Output

By default the outputs are shown on the standard output (screen), but if `--directory-output` is specified, then the output from each command for every execution if written into a separate file in this directory. The file name is composed of `hostname`.`command`.`timestamp`.

## Example:

Run single command and selecting two of the output lines:
```
$ ./continuous_command.py --host 10.0.0.1 --cycle-time 10 --command "get sys perf stat" --grep '^Memory:|^CPU states:'
[2018-09-04 12:04:13+02:00] (get_sys_perf_stat) CPU states: 0% user 1% system 0% nice 99% idle 0% iowait 0% irq 0% softirq
[2018-09-04 12:04:13+02:00] (get_sys_perf_stat) Memory: 16449724k total, 3191696k used (19%), 13258028k free (81%)
[2018-09-04 12:04:23+02:00] (get_sys_perf_stat) CPU states: 0% user 0% system 0% nice 100% idle 0% iowait 0% irq 0% softirq
[2018-09-04 12:04:23+02:00] (get_sys_perf_stat) Memory: 16449724k total, 3191796k used (19%), 13257928k free (81%)
```

Run two commands, one in "global" context, another in management VDOM and select on line from each output:
```
$ ./continuous_command.py --host 10.0.0.1 --cycle-time 1 --command 'diag sys session stat' --command '<>diag firewall packet distribution' --grep '\ssession_count|128 bytes'
[2018-09-14 15:59:41+02:00] (diag_sys_session_stat) misc info:	 session_count=7 setup_rate=0 exp_count=0 clash=0
[2018-09-14 15:59:41+02:00] (diag_firewall_packet_distribution) 128 bytes - 255 bytes: 403037 packets
[2018-09-14 15:59:42+02:00] (diag_sys_session_stat) misc info:	 session_count=7 setup_rate=0 exp_count=0 clash=0
[2018-09-14 15:59:42+02:00] (diag_firewall_packet_distribution) 128 bytes - 255 bytes: 403039 packets
[2018-09-14 15:59:43+02:00] (diag_sys_session_stat) misc info:	 session_count=7 setup_rate=0 exp_count=0 clash=0
[2018-09-14 15:59:43+02:00] (diag_firewall_packet_distribution) 128 bytes - 255 bytes: 403041 packets
```
