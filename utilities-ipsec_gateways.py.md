# Summary

Every `--cycle-type` this program parses the output of `diagnose vpn ike gateway list` and shows the changes from the previous cycle.

You can filter by the direction of the VPN (i.e. whether the FortiGate you are querying is the "initiator" or "responder") with the `--direction` command line option. Or you can filter by the phase1 status (ie. "established" or "connecting") with the `--status` command line option.

# Example

```
$ ./ipsec_gateways.py --host 10.0.0.1
[2018-09-04 12:26:19+02:00] (ikegw) {new}     root             Lab-Xxxxxx           abxxxxxxxxxxxx34/65xxxxxxxxxxxxe6  1.2.3.4:500      -> 2.2.2.2:500          initiator    established     483618
[2018-09-04 12:26:19+02:00] (ikegw) {new}     root             Priv_xxxxx           22xxxxxxxxxxxxd7/abxxxxxxxxxxxx18  1.2.3.4:500      -> 3.3.3.3:500          responder    established     409238

[2018-09-04 12:27:04+02:00] (ikegw) {new}     root             Priv_xxxxx           43xxxxxxxxxxxxa3/7cxxxxxxxxxxxxfd  1.2.3.4:500      -> 3.3.3.3:500          responder    established          0
[2018-09-04 12:27:04+02:00] (ikegw) {deleted} root             Priv_xxxxx           22xxxxxxxxxxxxd7/abxxxxxxxxxxxx18  1.2.3.4:500      -> 3.3.3.3:500          responder    established     409238
```
