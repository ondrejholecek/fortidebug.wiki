# Summary

This program collects the traffic counters from network interfaces. 

It collects:
- `front port counters` On "wire" counters on the incoming ports.
- `npu counters` Traffic hitting the NPU.
- `kernel counters` Traffic that is not offloaded and reached the FortiOS. 

All bandwidth counters are shown in the relevant units and the program uses the SI to calculate them (i.e. dividing by 1000 **not** by 1024).

## Platform specific information

**This program needs a definition of ports used by each platform.** It is quite possible that your platform is not yet supported, but it should not be a problem to add the right definition - just create an "Issue" here.

# Usage

## Interfaces

By default it only shows the interface in the up state, but it can be changed with `--all-ifaces` option or by pressing the `a` key. 

To show only specific interfaces, multiple `--iface` command line options can be used with the interface name as a value.

## GUI customisation

*Note that on Windows the function key work alone, but on Linux and MacOSX you must press Enter to apply.*

By default all counters are shown and they can be enabled or disabled by pressing `f`, `n` or `k` keys. 

It is also possible to start the program with only specific columns displayed, using the `--display` command line option with a string composed of flags:
- `f` Front port counters.
- `n` NPU counters.
- `k` Kernel counters.
- `o` Offloaded percentage calculation.
- `d` NPU Drop counters.

## NPU lanes

Be aware that on some models the NPU lanes are shared. This program displays the NPU column for each interface,
but in case of shared lanes the same counter will be displayed for all the relevant interfaces.

## NPU drops

There are also NPU drop counters collected. Visibility of this field can be enabled or disabled with `d` key. 

Following drop counters are displayed (note that some can overlap):
- DCE
- HRX
- Anomaly

Similar to NPU traffic counters, the NPU drop counters are displayed for each interface, but they are collected for the whole NPU, hence the numbers will be the same for all the ports on the same NPU. Unlike others, these counters are not averaged per second, but instead the total number of drops is shown. They can be zeroed with `z` key.

## Additional notes

This is one of the few utilities that do not display the timestamps by default to conserve some terminal space.

If you are running this program with the output redirected to file, you most probably want to use `--show-timestamp` and `--no-colors` options.

# Example

```
$ ./nic_utilization.py --host 10.0.0.1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Interface      Speed |                   Front port                    |                       NPU                       |                     Kernel                      |   Offloaded %   |     NPU Drops (sum)     |
                     | Rx packets       Rx bps Tx packets       Tx bps | Rx packets       Rx bps Tx packets       Tx bps | Rx packets       Rx bps Tx packets       Tx bps | RxP RxB TxP TxB |     dce     hrx anomaly |
mgmt1           1000 |         67     42.22 kb         54    244.35 kb |        ---          ---        ---          --- |         67     42.22 kb         54    244.35 kb |   0   0   0   0 |     ---     ---     --- |
port17          1000 |      16794     10.35 mb      27700    315.69 mb |      37308     24.14 mb      17456     11.34 mb |          0        336 b          0          0 b | 100 100 100 100 |       0       0       0 |
port18          1000 |      42803     26.25 mb      76256    896.01 mb |      23180     14.95 mb      43029     27.75 mb |          0        336 b          0          0 b | 100 100 100 100 |       0       0       0 |
port25          1000 |      27612    316.29 mb      16959     10.47 mb |      63850    741.31 mb      28443    324.92 mb |          1        440 b          0          0 b | 100 100 100 100 |       0       0       0 |
port38         10000 |      76330    895.01 mb      42663     26.15 mb |      41594    490.89 mb      77035      0.91 gb |          1        720 b          0          0 b | 100 100 100 100 |       0       0       0 |
```
