# Summary

This utility is used to enable some debug outputs (usually with 'diagnose debug application ...' but other commands will work too) and capture the data appearing on the terminal.

The program automatically takes care of the SSH session timeout - by default it sends a space and backspace characters every 30 seconds. The string can be changed with `--keepalive-string` option and the timeout with `--keepalive-time` option. By default the program automatically removes the string from displayed outputs, but in case you use some general purpose string (such as '\n') you may want to disable this feature with `--no-remove-string` option.

By default the output is printed on standard output (if `--no-stdout` is not used). Additionally the same output can be appended to a file specified with `--outfile` parameter.

## Timestamps

As the output from terminal is not prefixed with timestamp, you most probably want to add `diag debug console timestamp enable` as one of the commands.

## Duration

The SSH session will never timeout, but in the latest versions of FortiOS the debugging output from each application is limited to 30 minutes by default. To disable this feature, you most probably want to add `diag debug duration 0` as one of the commands.

## Context

By default all commands are executed in the global context in the order they appear on the command line. The context can be changed globally with `--vdom` or `--mgmt-vdom` parameters.

Also the context can be specified for each command individually with `<...>` command prefix:
- `<>` Means to run the command in management VDOM.
- `<global>` Means to run it in global context.
- `<vdom_name>` Will run the command in the context of VDOM `vdom_name`. 

# Example

Simple IKE debug with output also written to `output.txt` file in the local directory:

```
$ ./debug_output.py  --host 10.0.0.1 --mgmt-vdom --command "diag debug reset" --command "diag debug console timestamp enable" --command "diag debug duration 0"  --command "diag debug app ike -1" --command "diag debug app zebos-launcher -1" --command "diag debug enable" --outfile output.txt
[2018-10-17 22:19:46+03:59] (diag_debug_reset)
[2018-10-17 22:19:46+03:59] (diag_debug_console_timestamp_enable)
[2018-10-17 22:19:46+03:59] (diag_debug_duration_0) Current duration is set to unlimited.
[2018-10-17 22:19:46+03:59] (diag_debug_duration_0)
[2018-10-17 22:19:46+03:59] (diag_debug_app_ike_-1) Debug messages will be on for unlimited time.
[2018-10-17 22:19:46+03:59] (diag_debug_app_ike_-1)
[2018-10-17 22:19:46+03:59] (diag_debug_app_zebos-launcher_-1) Debug messages will be on for unlimited time.
[2018-10-17 22:19:46+03:59] (diag_debug_app_zebos-launcher_-1)
[2018-10-17 22:19:46+03:59] (diag_debug_enable)
2018-10-17 22:19:51.912229 ike 3:outside_map_90:213344: could not send IKE Packet(P1_RETRANSMIT):1.1.1.1:500->2.2.2.2:500, len=404: error 101:Network is unreachable
2018-10-17 22:19:53.912199 ike 3:U-Tunnel:outside_map_3: IPsec SA connect 18 1.1.1.1->2.2.2.2:0
2018-10-17 22:19:53.912215 ike 3:U-Tunnel:outside_map_3: using existing connection
2018-10-17 22:19:53.912223 ike 3:U-Tunnel:outside_map_3: config found
2018-10-17 22:19:53.912230 ike 3:U-Tunnel: request is on the queue
2018-10-17 22:19:53.912242 ike 3:U-Tunnel:outside_map_3_1: IPsec SA connect 18 1.1.1.1->2.2.2.2:0
2018-10-17 22:19:53.912250 ike 3:U-Tunnel:outside_map_3_1: using existing connection
2018-10-17 22:19:53.912256 ike 3:U-Tunnel:outside_map_3_1: config found
2018-10-17 22:19:53.912262 ike 3:U-Tunnel: request is on the queue
2018-10-17 22:19:53.912273 ike 3:U-Tunnel:outside_map_3_2: IPsec SA connect 18 1.1.1.1->2.2.2.2:0
2018-10-17 22:19:53.912281 ike 3:U-Tunnel:outside_map_3_2: using existing connection
[...]
```
