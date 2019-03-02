# Summary

This utility runs a sniffer command on FortiGate but the packets are processed immediately as they come, and dumped in `pcap` format on the standard output.

With the output redirection on MacOSX or Linux (`wireshark -k -i <(./sniffer.py ...`), the Wireshark can be started and continuously fed with the new packets, which creates an illusion of capturing the packets on the local computer.

Windows support is coming...

## Filters and interfaces

The packet sniffer will be started on FortiGate with the filter specified in `--filter` argument (empty by default, ie. capturing everything) and on the interface specified by the `--interface` argument (`any` by default, ie. capturing on all interfaces). 

By default both (incoming and outgoing) directions are shown, but it can be changed with `--direction` parameter (with argument either `in` or `out`). This however works only when the `--interface` is `any`, because if the interface name is specified in sniffer, FortiGate does not show the packet's direction (and this utility will not show any output in that case).

The default values for `--filter` and `--interface` are almost never right to use, because it will match too many packets (including the SSH session itself) and a lot of packets will be dropped (from capture, but still forwarded by FortiGate). 

On the other side, restricting the capture by `--filter` and `--interface` parameters too much will prevent using some advanced filters in Wireshark (because some packets will never appear in the stream transferred from FortiGate).

## Drawbacks

* Because the sniffer command is running continuously on FortiGate, we never know if some packets are dropped (in case there is no buffer space from FortiOS kernel to the sniffer command). For this reason this utility cannot be really used for performance-based troubleshooting.
* In "redirected input" mode the Wireshark does not support better PCAPng format, so you never get the "Packet comment" field with the interface name and direction as you can be used to from [my sniftran converter](https://github.com/ondrejholecek/sniftran).

## Example

### Run Wireshark and capture only the OSPF packets

On Linux or MacOSX:

```
$ wireshark -k -i <(./sniffer.py  --host 1.2.3.4 --filter 'proto 89')
```