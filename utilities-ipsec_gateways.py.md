# Summary

This utility analyses the IKE SAs (source and destination IPs and ports, cookies, status and direction) every `--cycle-time` and displays the differences.

This can be useful to identify the phase 1s that are flapping.

## Filters

You can filter by the direction of the tunnel with the `--direction` command line option (`initiator` or `responder`). Or with `--status` option you can filter by the phase 1 status (`established` or `connecting`).

# Output

Each line contains following fields:

* `status` Either `{new}` if the tunnel is seen for the first time or `{deleted}` when the tunnel is not seen any more.
* `vdom` VDOM name.
* `tunnel` Phase 1 name of the tunnel.
* `initiator cookie`
* `responder cookie`
* `local IP:port` It does not matter whether this unit is initiator or responder.
* `remote IP:port` It does not matter whether this unit is initiator or responder.
* `direction` Either `initiator` or `responder` describing the role of this FortiGate.
* `status` Can be `established` or `connecting`.
* `age` How many seconds ago the tunnel was created. 

## Examples

### Flap and rekey

Tunnel is established and rekey happens shorty after the utility is started. Then there are a couple of tunnel flaps. Finally it stabilises and there is a standard rekey after 10 minutes.

```
$ ./ipsec_gateways.py --ignore --host 10.0.0.1 --cycle 1

[2019-03-05 12:38:22+01:00] (ikegw) {new}     root             testtunnel           773a5a6034ca306b/b42a520a60660ae9  10.111.4.52:500        -> 10.111.4.51:500             responder    established       2505
[2019-03-05 12:44:36+01:00] (ikegw) {new}     root             testtunnel           39102eaf3c43d000/e4eba312adad24f9  10.111.4.52:500        -> 10.111.4.51:500             responder    established       2880
[2019-03-05 12:44:36+01:00] (ikegw) {deleted} root             testtunnel           773a5a6034ca306b/b42a520a60660ae9  10.111.4.52:500        -> 10.111.4.51:500             responder    established       2505
[2019-03-05 12:46:17+01:00] (ikegw) {new}     root             testtunnel           76f0fecf1a2bfb90/9ba0441346cd88ef  10.111.4.52:500        -> 10.111.4.51:500             responder    established          0
[2019-03-05 12:46:17+01:00] (ikegw) {deleted} root             testtunnel           39102eaf3c43d000/e4eba312adad24f9  10.111.4.52:500        -> 10.111.4.51:500             responder    established       2880
[2019-03-05 12:46:19+01:00] (ikegw) {deleted} root             testtunnel           76f0fecf1a2bfb90/9ba0441346cd88ef  10.111.4.52:500        -> 10.111.4.51:500             responder    established          0
[2019-03-05 12:46:20+01:00] (ikegw) {new}     root             testtunnel           abb9b48407c9b24b/dd5b857f8110b31d  10.111.4.52:500        -> 10.111.4.51:500             initiator    established          0
[2019-03-05 12:46:22+01:00] (ikegw) {deleted} root             testtunnel           abb9b48407c9b24b/dd5b857f8110b31d  10.111.4.52:500        -> 10.111.4.51:500             initiator    established          0
[2019-03-05 12:46:23+01:00] (ikegw) {new}     root             testtunnel           c0fd9081146eb68e/859d5b9297080208  10.111.4.52:500        -> 10.111.4.51:500             initiator    established          0
[2019-03-05 12:46:32+01:00] (ikegw) {new}     root             testtunnel           2734eb8f930b8b02/0c222effabafcd55  10.111.4.52:500        -> 10.111.4.51:500             responder    established          0
[2019-03-05 12:46:32+01:00] (ikegw) {deleted} root             testtunnel           c0fd9081146eb68e/859d5b9297080208  10.111.4.52:500        -> 10.111.4.51:500             initiator    established          0
[2019-03-05 12:46:38+01:00] (ikegw) {new}     root             testtunnel           2c64ac7715e62dcb/1856786171ca6a35  10.111.4.52:500        -> 10.111.4.51:500             responder    established          0
[2019-03-05 12:46:38+01:00] (ikegw) {deleted} root             testtunnel           2734eb8f930b8b02/0c222effabafcd55  10.111.4.52:500        -> 10.111.4.51:500             responder    established          0
[2019-03-05 12:56:08+01:00] (ikegw) {new}     root             testtunnel           d054a45648e28b3f/6ff6a8abaf630bd9  10.111.4.52:500        -> 10.111.4.51:500             responder    established        570
[2019-03-05 12:56:08+01:00] (ikegw) {deleted} root             testtunnel           2c64ac7715e62dcb/1856786171ca6a35  10.111.4.52:500        -> 10.111.4.51:500             responder    established          0
```
