# Summary

Shows differences in the number of currently active and/or totally created IKE and/or IPSEC security associations for each tunnnel on FortiGate per specified interval.

This can be useful to track the rate of tunnel rekeys. 

## Filtering

The most interesting information can be retrieved with `--age` parameter set to `total` as this shows the increases in total number of IKE and/or IPSEC SAs. Another option for this parameter is `current` which shows the currently established SAs.

By default both IKE and IPSEC SAs are shown, but the output columns can be limited either to IKE SAs with `--phase 1` or to IPSEC SAs with `--phase 2` parameter.

If needed, only tunnels with specific direction can be shown with `--direction initiator` or `--direction responder`. Also only the established tunnel can be selected with `--status established` (or `--status --connecting` can be used if needed for whatever reason).

## Another options

* `--cycle-time` Used as usual to specify the collection interval.
* `--no-colors` Disable colorising the output on Linux or MacOSX.
* `--repeat-header` By default the description line is printed every 20 lines. It can be changed with this parameter. Use 0 to never repeat the description line.

# Output

## Columns

* `vdom` VDOM name.
* `name` Phase 1 name of the tunnel.
* `direction` Either `initiator` or `responder`.
* `status` Either `established` or `connecting`.

Following counters show the difference in following number in the last interval:

```
# diag vpn ike gateway list
[...]
IKE SA: created 2/5  established 2/4  time 0/2/10 ms
IPsec SA: created 137/1433  established 137/1433  time 0/50/1040 ms
[...]
```

* `P1:CreAll` `IKE SA` line, `created` field (second number)
* `P1:EstAll` `IKE SA` line, `established` field (second number)
* `P2:CreAll` `IPsec SA` line, `created` field (second number)
* `P2:EstAll` `IPsec SA` line, `established` field (second number)
* `P1:CreCur` `IKE SA` line, `created` field (first number)
* `P1:EstCur` `IKE SA` line, `established` field (first number)
* `P2:CreCur` `IPsec SA` line, `created` field (first number)
* `P2:EstCur` `IPsec SA` line, `established` field (first number)

* `repeat%` This is very abstract number (and should be treated as such!) - it tries to describe in how many cycles the numbers for the same tunnel are changing. High percentage might mean the tunnel is rekeying too much.

## Examples

### Show numbers of newly established IKE and IPSEC SAs every second

In this case there was one IKE SA rekeying every 10 minutes and 1 IPSEC SA rekeying every 2 minutes.

_Scroll to right to see everything. (Removed date & time columns to save screen space)_

```
$ ./ipsec_rekeys.py --ignore --host 10.0.0.1 --cycle 1 --age total

vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established          +1         +1          0          0       7
root             testtunnel           responder  established           0          0         +1         +1      12
root             testtunnel           responder  established           0          0         +1         +1       3
root             testtunnel           responder  established           0          0         +1         +1       2
root             testtunnel           responder  established           0          0         +1         +1       2
root             testtunnel           responder  established           0          0         +1         +1       2
root             testtunnel           responder  established           0          0         +1         +1       2
root             testtunnel           responder  established           0          0         +1         +1       1
root             testtunnel           responder  established          +1         +1          0          0       2
root             testtunnel           responder  established           0          0         +1         +1       2
root             testtunnel           responder  established           0          0         +1         +1       1
root             testtunnel           responder  established           0          0         +1         +1       1
root             testtunnel           responder  established           0          0         +1         +1       1
root             testtunnel           responder  established           0          0         +1         +1       1
root             testtunnel           responder  established           0          0         +1         +1       1
root             testtunnel           responder  established          +1         +1          0          0       1
root             testtunnel           responder  established           0          0         +1         +1       1
root             testtunnel           responder  established           0          0         +1         +1       1
```

### The same things collected every 2 seconds with more SAs

In this case there was one IKE SA rekeying every 10 minutes and 99 IPSec SAs rekeying every 2 minutes (with a rekey time slightly shifted for each).

_Scroll to right to see everything. (Removed date & time columns to save screen space)_

```
$ ./ipsec_rekeys.py --ignore --host 10.109.20.52 --cycle 2 --age total
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established          +1         +1        +99        +12      14
root             testtunnel           responder  established           0          0          0        +87      25
root             testtunnel           responder  established           0          0        +11        +11       6
root             testtunnel           responder  established           0          0        +37        +37       8
root             testtunnel           responder  established           0          0        +29        +29       9
root             testtunnel           responder  established           0          0        +22        +22      11
root             testtunnel           responder  established           0          0         +7         +7       7
root             testtunnel           responder  established           0          0        +12        +12       8
root             testtunnel           responder  established           0          0        +22        +22       9
root             testtunnel           responder  established           0          0        +34        +34      10
root             testtunnel           responder  established           0          0        +12        +12      11
root             testtunnel           responder  established           0          0         +8         +8      12
root             testtunnel           responder  established           0          0         +4         +4      13
root             testtunnel           responder  established           0          0         +2         +2      10
root             testtunnel           responder  established           0          0         +3         +3      11
root             testtunnel           responder  established           0          0         +8         +8      11
root             testtunnel           responder  established           0          0        +18        +18      12
root             testtunnel           responder  established           0          0        +15        +15      13
root             testtunnel           responder  established           0          0        +18        +18      13
root             testtunnel           responder  established           0          0        +24        +24      14
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0         +7         +7      14
root             testtunnel           responder  established           0          0         +3         +3      15
root             testtunnel           responder  established           0          0         +1         +1      16
root             testtunnel           responder  established           0          0         +1         +1      13
root             testtunnel           responder  established           0          0         +2         +2      14
root             testtunnel           responder  established           0          0         +1         +1      14
root             testtunnel           responder  established           0          0         +9         +9      15
root             testtunnel           responder  established           0          0        +21        +21      15
root             testtunnel           responder  established           0          0        +20        +20      16
root             testtunnel           responder  established           0          0        +13        +13      16
root             testtunnel           responder  established           0          0        +15        +15      16
root             testtunnel           responder  established           0          0        +10        +10      17
root             testtunnel           responder  established           0          0         +3         +3      17
root             testtunnel           responder  established           0          0         +4         +4      18
root             testtunnel           responder  established           0          0         +1         +1      16
root             testtunnel           responder  established           0          0         +1         +1      16
root             testtunnel           responder  established           0          0         +2         +2      16
root             testtunnel           responder  established           0          0         +7         +7      17
root             testtunnel           responder  established           0          0        +13        +13      17
root             testtunnel           responder  established           0          0        +10        +10      17
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0        +14        +14      18
root             testtunnel           responder  established           0          0        +18        +18      18
root             testtunnel           responder  established           0          0        +19        +19      18
root             testtunnel           responder  established           0          0         +6         +6      19
root             testtunnel           responder  established           0          0         +3         +3      19
root             testtunnel           responder  established           0          0         +4         +4      19
root             testtunnel           responder  established           0          0         +1         +1      20
root             testtunnel           responder  established           0          0         +1         +1      18
root             testtunnel           responder  established           0          0         +1         +1      18
root             testtunnel           responder  established           0          0         +2         +2      18
root             testtunnel           responder  established           0          0         +2         +2      19
root             testtunnel           responder  established           0          0         +5         +5      19
root             testtunnel           responder  established           0          0        +13        +13      19
root             testtunnel           responder  established           0          0        +13        +13      20
root             testtunnel           responder  established           0          0        +14        +14      20
root             testtunnel           responder  established           0          0        +13        +13      20
root             testtunnel           responder  established           0          0        +14        +14      20
root             testtunnel           responder  established           0          0        +11        +11      21
root             testtunnel           responder  established           0          0         +3         +3      21
root             testtunnel           responder  established           0          0         +5         +5      21
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0         +1         +1      21
root             testtunnel           responder  established           0          0         +1         +1      22
root             testtunnel           responder  established          +1         +1          0          0      22
root             testtunnel           responder  established           0          0         +1         +1      20
root             testtunnel           responder  established           0          0         +1         +1      21
root             testtunnel           responder  established           0          0         +2         +2      21
root             testtunnel           responder  established           0          0         +3         +3      21
root             testtunnel           responder  established           0          0         +9         +9      21
root             testtunnel           responder  established           0          0         +8         +8      22
root             testtunnel           responder  established           0          0        +13        +13      22
root             testtunnel           responder  established           0          0        +11        +11      22
root             testtunnel           responder  established           0          0        +20        +20      22
root             testtunnel           responder  established           0          0        +11        +11      23
root             testtunnel           responder  established           0          0         +9         +9      23
root             testtunnel           responder  established           0          0         +6         +6      23
root             testtunnel           responder  established           0          0         +3         +3      23
root             testtunnel           responder  established           0          0         +1         +1      23
root             testtunnel           responder  established           0          0         +1         +1      24
root             testtunnel           responder  established           0          0         +1         +1      22
root             testtunnel           responder  established           0          0         +4         +4      22
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0         +6         +6      22
root             testtunnel           responder  established           0          0         +4         +4      23
root             testtunnel           responder  established           0          0        +13        +13      23
root             testtunnel           responder  established           0          0         +9         +9      23
root             testtunnel           responder  established           0          0        +20        +20      23
root             testtunnel           responder  established           0          0        +10        +10      23
root             testtunnel           responder  established           0          0        +12        +12      24
root             testtunnel           responder  established           0          0         +8         +8      24
root             testtunnel           responder  established           0          0         +6         +6      24
root             testtunnel           responder  established           0          0         +1         +1      24
root             testtunnel           responder  established           0          0         +3         +3      24
root             testtunnel           responder  established           0          0         +1         +1      25
root             testtunnel           responder  established           0          0         +1         +1      25
root             testtunnel           responder  established           0          0         +1         +1      23
root             testtunnel           responder  established           0          0         +4         +4      23
root             testtunnel           responder  established           0          0         +3         +3      24
root             testtunnel           responder  established           0          0         +4         +4      24
root             testtunnel           responder  established           0          0         +9         +9      24
root             testtunnel           responder  established           0          0        +13        +13      24
root             testtunnel           responder  established           0          0        +12        +12      24
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0        +13        +13      25
root             testtunnel           responder  established           0          0        +13        +13      25
root             testtunnel           responder  established           0          0         +9         +9      25
root             testtunnel           responder  established           0          0         +4         +4      25
root             testtunnel           responder  established           0          0         +4         +4      25
root             testtunnel           responder  established           0          0         +6         +6      25
root             testtunnel           responder  established           0          0         +2         +2      26
root             testtunnel           responder  established           0          0         +1         +1      26
root             testtunnel           responder  established           0          0         +1         +1      26
root             testtunnel           responder  established           0          0         +1         +1      24
root             testtunnel           responder  established           0          0         +3         +3      25
root             testtunnel           responder  established           0          0         +2         +2      25
root             testtunnel           responder  established           0          0         +5         +5      25
root             testtunnel           responder  established           0          0         +6         +6      25
root             testtunnel           responder  established           0          0         +7         +7      25
root             testtunnel           responder  established           0          0         +5         +5      25
root             testtunnel           responder  established           0          0        +12        +12      26
root             testtunnel           responder  established           0          0        +15        +15      26
root             testtunnel           responder  established           0          0        +15        +15      26
root             testtunnel           responder  established           0          0         +8         +8      26
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0         +7         +7      26
root             testtunnel           responder  established           0          0         +3         +3      26
root             testtunnel           responder  established           0          0         +6         +6      27
root             testtunnel           responder  established           0          0         +2         +2      27
root             testtunnel           responder  established           0          0         +1         +1      27
root             testtunnel           responder  established           0          0         +1         +1      27
root             testtunnel           responder  established           0          0         +4         +4      26
root             testtunnel           responder  established           0          0         +2         +2      26
root             testtunnel           responder  established           0          0         +6         +6      26
root             testtunnel           responder  established           0          0         +3         +3      26
root             testtunnel           responder  established           0          0         +8         +8      26
root             testtunnel           responder  established           0          0        +12        +12      26
root             testtunnel           responder  established           0          0        +10        +10      27
root             testtunnel           responder  established           0          0        +18        +18      27
root             testtunnel           responder  established           0          0         +9         +9      27
root             testtunnel           responder  established           0          0         +7         +7      27
root             testtunnel           responder  established           0          0         +5         +5      27
root             testtunnel           responder  established           0          0         +7         +7      27
root             testtunnel           responder  established           0          0         +5         +5      27
root             testtunnel           responder  established           0          0         +1         +1      28
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0         +1         +1      28
root             testtunnel           responder  established           0          0         +1         +1      28
root             testtunnel           responder  established           0          0         +2         +2      27
root             testtunnel           responder  established           0          0         +2         +2      27
root             testtunnel           responder  established           0          0         +3         +3      27
root             testtunnel           responder  established           0          0         +4         +3      27
root             testtunnel           responder  established           0          0         +5         +6      27
root             testtunnel           responder  established           0          0         +9         +9      27
root             testtunnel           responder  established           0          0        +10        +10      27
root             testtunnel           responder  established           0          0        +13        +13      27
root             testtunnel           responder  established           0          0        +16        +16      28
root             testtunnel           responder  established           0          0         +8         +8      28
root             testtunnel           responder  established           0          0         +6         +6      28
root             testtunnel           responder  established           0          0         +6         +6      28
root             testtunnel           responder  established           0          0         +7         +7      28
root             testtunnel           responder  established           0          0         +3         +3      28
root             testtunnel           responder  established           0          0         +3         +3      28
root             testtunnel           responder  established           0          0         +1         +1      28
root             testtunnel           responder  established           0          0         +1         +1      28
root             testtunnel           responder  established          +1         +1          0          0      28
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0         +1         +1      28
root             testtunnel           responder  established           0          0         +2         +2      28
root             testtunnel           responder  established           0          0         +1         +1      28
root             testtunnel           responder  established           0          0         +1         +1      28
root             testtunnel           responder  established           0          0         +4         +4      28
root             testtunnel           responder  established           0          0        +10        +10      28
root             testtunnel           responder  established           0          0        +11        +11      28
root             testtunnel           responder  established           0          0         +8         +8      28
root             testtunnel           responder  established           0          0        +11        +11      29
root             testtunnel           responder  established           0          0        +15        +15      29
root             testtunnel           responder  established           0          0        +11        +11      29
root             testtunnel           responder  established           0          0         +4         +4      29
root             testtunnel           responder  established           0          0         +5         +5      29
root             testtunnel           responder  established           0          0         +6         +6      29
root             testtunnel           responder  established           0          0         +3         +3      29
root             testtunnel           responder  established           0          0         +2         +2      29
root             testtunnel           responder  established           0          0         +2         +2      30
root             testtunnel           responder  established           0          0         +1         +1      30
root             testtunnel           responder  established           0          0         +1         +1      30
root             testtunnel           responder  established           0          0         +1         +1      29
vdom             name                 direction  status        P1:CreAll  P1:EstAll  P2:CreAll  P2:EstAll repeat%
root             testtunnel           responder  established           0          0         +3         +3      29
root             testtunnel           responder  established           0          0         +3         +3      29
root             testtunnel           responder  established           0          0         +4         +4      29
root             testtunnel           responder  established           0          0         +8         +8      29
root             testtunnel           responder  established           0          0         +9         +9      29
root             testtunnel           responder  established           0          0         +8         +7      29
root             testtunnel           responder  established           0          0        +14        +15      29
root             testtunnel           responder  established           0          0        +13        +13      30
root             testtunnel           responder  established           0          0        +12        +12      30
root             testtunnel           responder  established           0          0         +5         +5      30
root             testtunnel           responder  established           0          0         +4         +4      30
root             testtunnel           responder  established           0          0         +5         +5      30
root             testtunnel           responder  established           0          0         +7         +7      30
root             testtunnel           responder  established           0          0         +1         +1      30
root             testtunnel           responder  established           0          0         +1         +1      30
```