# Summary

This utility is checking the HA counters in `diag vpn ike stats` and showing the changes in the counters presumably measuring the numbers of IKE and IPSec SAs added and deleted from the slave unit. 

It only works on a device with HA enabled.


# Output

Writes the number of IKE SAs deleted (`ha.ike.sa.del.tx`), IKE SAs added (`ha.ike.sa.add.tx.queued`), IPSec SAs deleted (`ha.ipsec.sa.add.tx`) and IPSec SAs added (`ha.ipsec.sa.del.tx`) during the last cycle (specified as usual with `--cycle-time` parameter.

## Examples

```
$ ./ipsec_ikesa_ipsecsa_counts.py --ignore --host 10.0.0.1 --cycle 1
[2019-03-05 13:09:29+01:00] (vpnsa) IKE SAs: deleted     1 added     1, IPSEC SAs: deleted   194 added     9
[2019-03-05 13:09:34+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added   141
[2019-03-05 13:09:35+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added    36
[...]
[2019-03-05 13:11:05+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added    13
[2019-03-05 13:11:06+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added    15
[2019-03-05 13:11:07+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added    15
[2019-03-05 13:11:22+01:00] (vpnsa) IKE SAs: deleted     0 added     1, IPSEC SAs: deleted     0 added   285
[2019-03-05 13:11:29+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     6 added     0
[2019-03-05 13:11:34+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted    44 added     0
[2019-03-05 13:12:24+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     2
[2019-03-05 13:12:28+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     2
[2019-03-05 13:12:29+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     5
[2019-03-05 13:12:30+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     3
[2019-03-05 13:12:31+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     7
[2019-03-05 13:12:32+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     8
[2019-03-05 13:12:33+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added    14
[2019-03-05 13:12:34+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added    16
[2019-03-05 13:12:35+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     9
[2019-03-05 13:12:36+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added    17
[2019-03-05 13:12:37+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     4
[2019-03-05 13:12:38+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     5
[2019-03-05 13:12:39+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     7
[...]
[2019-03-05 13:28:29+01:00] (vpnsa) IKE SAs: deleted     0 added     1, IPSEC SAs: deleted     0 added     0
[2019-03-05 13:28:46+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     1
[...]
[2019-03-05 13:28:58+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     4
[2019-03-05 13:28:59+01:00] (vpnsa) IKE SAs: deleted     1 added     0, IPSEC SAs: deleted     0 added     6
[2019-03-05 13:29:00+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     8
[...]
[2019-03-05 13:29:31+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     2 added     0
[2019-03-05 13:29:32+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     1 added     0
[2019-03-05 13:29:33+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     3 added     0
[2019-03-05 13:29:34+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     2 added     0
[2019-03-05 13:29:35+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     3 added     0
[2019-03-05 13:29:37+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     2 added     0
[2019-03-05 13:29:38+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     1 added     0
[2019-03-05 13:29:39+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     3 added     0
[2019-03-05 13:29:41+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     1 added     0
[2019-03-05 13:29:42+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     1 added     0
[2019-03-05 13:29:43+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     1 added     0
[2019-03-05 13:29:47+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     1 added     0
[2019-03-05 13:29:49+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     2 added     0
[2019-03-05 13:30:17+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     1
[...]
[2019-03-05 13:38:00+01:00] (vpnsa) IKE SAs: deleted     0 added     1, IPSEC SAs: deleted     0 added     5
[2019-03-05 13:38:01+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     7
[...]
[2019-03-05 13:38:29+01:00] (vpnsa) IKE SAs: deleted     1 added     0, IPSEC SAs: deleted     0 added     0
[2019-03-05 13:39:10+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     1
[2019-03-05 13:39:13+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     1
[2019-03-05 13:39:14+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     1
[2019-03-05 13:39:20+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     1
[2019-03-05 13:39:22+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     3
[2019-03-05 13:39:23+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     3
[2019-03-05 13:39:24+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     6
[2019-03-05 13:39:26+01:00] (vpnsa) IKE SAs: deleted     0 added     0, IPSEC SAs: deleted     0 added     1
```
