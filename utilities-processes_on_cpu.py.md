# Summary

This program displays the processes running on each CPU (core) at one moment.

Be aware that the processes can jump between different cores during their lifetime, but this utility collects the actual status only once per `--cycle-time`, hence this is not very accurate.  It can still be used to identify the process(es) occupying the specific core all the time.

There is one line for each CPU for every cycle and it contains the space separated processes in format 
'processname'\[STATE\](PID).

# Example

```
$ ./processes_on_cpu.py --host 10.0.0.1
[2018-09-04 12:15:49+02:00] CPU#0: 'initXXXXXXXXXXX'[S](1) 'ksoftirqd/0'[S](3) 'migration/0'[S](6) 'watchdog/0'[S](7) 'kworker/0:1'[S](11) 'sync_supers'[S](59) 'scsi_eh_0'[S](127) 'scsi_eh_1'[S](128) 'scsi_eh_2'[S](129) 'scsi_eh_3'[S](130) 'bcm-shell'[S](196) 'kjournald'[S](209) 'zebos_launcher'[S](225) 'ripd'[S](227) 'fnbamd'[S](245) 'forticron'[S](250) 'foauthd'[S](251) 'ntpd'[S](258) 'dnsproxy'[S](263) 'wpad_ac'[S](268) 'cu_acd'[S](270) 'authd2'[S](291) 'kworker/0:2'[S](2594) 'sshd'[S](2770) 'sshd'[R](2808)
[2018-09-04 12:15:49+02:00] CPU#1: 'migration/1'[S](8) 'kworker/1:0'[S](9) 'ksoftirqd/1'[S](10) 'watchdog/1'[S](12) 'kworker/1:1'[S](56) 'pyfcgid'[S](277)
[2018-09-04 12:15:49+02:00] CPU#2: 'migration/2'[S](13) 'ksoftirqd/2'[S](15) 'watchdog/2'[S](16) 'kworker/2:1'[S](55) 'np6_0'[S](203) 'nsm'[S](226) 'httpsd'[S](240) 'getty'[S](242) 'merged_daemons'[S](244) 'forticldd'[S](248) 'dhcpd'[S](256) 'acd'[S](257) 'sshd'[S](259) 'fgfmd'[S](266) 'authd5'[S](294) 'kworker/2:2'[S](385) 'kworker/u:0'[S](2676) 'kworker/u:1'[S](2778) 'newcli'[S](2811)
