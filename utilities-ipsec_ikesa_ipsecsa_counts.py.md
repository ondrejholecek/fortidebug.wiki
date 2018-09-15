# Summary

This utility parses `diagnose vpn ike stats` output every `--cycle-time` and displays the number of new or deleted SAs for phases1 or phases2 in the previous interval.

# Example

```
$ ./ipsec_ikesa_ipsecsa_counts.py --host 10.0.0.1
[2018-09-04 12:37:47+02:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     3 added     1
[2018-09-04 12:38:27+02:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     3 added     1
[2018-09-04 12:38:47+02:00] (vpnsa) IKE SAs: deleted     2 added     0, IPSEC SAs: deleted     2 added     0
[2018-09-04 12:38:52+02:00] (vpnsa) IKE SAs: deleted     0 added     1, IPSEC SAs: deleted     0 added     1
```
