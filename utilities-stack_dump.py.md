# Summary

This utility prints the current stack trace (exact part of the code which is being executed) for a specific program every `--cycle-time`.

The `--process-name` is actually a regular expression and all the process names matching it will display their stack dumps.

# Example

```
$ ./stack_dump.py --host 10.0.0.1 --process-name miglogd
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff80382734>] rb_insert_color+0xa4/0x140
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff80385001>] timerqueue_add+0x61/0xb0
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff80278c60>] enqueue_hrtimer+0x20/0x50
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff802790bb>] __hrtimer_start_range_ns+0xfb/0x1c0
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff80278c10>] hrtimer_wakeup+0x0/0x30
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff80300a83>] ep_poll+0x2c3/0x340
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff80256610>] default_wake_function+0x0/0x10
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff80301664>] sys_epoll_wait+0xc4/0xf0
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffff8059993b>] system_call_fastpath+0x16/0x1b
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S) [<ffffffffffffffff>] 0xffffffffffffffff
[2018-09-04 12:12:55+02:00] ('/bin/miglogd':237:S)
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffff802509db>] update_rq_clock+0x2b/0xe0
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffff8025357d>] task_sched_runtime+0x4d/0x90
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffff80277216>] thread_group_cputime+0x76/0xb0
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffff8025c6c1>] do_syslog+0x571/0x610
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffff80275c20>] autoremove_wake_function+0x0/0x30
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffff8025c76b>] sys_syslog+0xb/0x20
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffff8059993b>] system_call_fastpath+0x16/0x1b
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S) [<ffffffffffffffff>] 0xffffffffffffffff
[2018-09-04 12:12:55+02:00] ('/bin/kmiglogd':239:S)
[...]
```
