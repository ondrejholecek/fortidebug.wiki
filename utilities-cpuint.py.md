# Summary

Shows every CPU and all the IRQ handlers assigned to it.

Because on some devices the required data collection can take even more than a minute,
it shows the progress by default, but it can be disabled with `--silent` parameter.

All IRQs and all CPUs are shown by default, but it can be limited using `--cpu` and
`--desc` parameters. Both can be used more than ones. Parameter `--cpu` expects cpu
id and parameter `--desc` expects a regular expression that must match on handler name.

Some IRQs have no affinity, which means those can be handled by any CPU, however to make
the output more readable, those were move to the 'CPU All' section at the end of output,
which will be display unless `--cpu` parameter is used.

By default some well known handlers are colorized (on non-Windows terminals),
this can be disabled with `--no-colors` parameter.

## Examples

### 3700D running 5.6.11

```
CPU   0: cp8_0_vpn0 cp8_0_kxp np6_0-tx-rx0 np6_1-tx-rx0 np6_2-tx-rx0 np6_3-tx-rx0
CPU   1: cp8_0_vpn1 np6_0-tx-rx1 np6_1-tx-rx1 np6_2-tx-rx1 np6_3-tx-rx1
CPU   2: cp8_0_vpn2 np6_0-tx-rx2 np6_1-tx-rx2 np6_2-tx-rx2 np6_3-tx-rx2
CPU   3: cp8_0_vpn3 np6_0-tx-rx3 np6_1-tx-rx3 np6_2-tx-rx3 np6_3-tx-rx3
CPU   4: cp8_1_vpn0 cp8_1_kxp np6_0-tx-rx4 np6_1-tx-rx4 np6_2-tx-rx4 np6_3-tx-rx4
CPU   5: cp8_1_vpn1 np6_0-tx-rx5 np6_1-tx-rx5 np6_2-tx-rx5 np6_3-tx-rx5
CPU   6: cp8_1_vpn2 np6_0-tx-rx6 np6_1-tx-rx6 np6_2-tx-rx6 np6_3-tx-rx6
CPU   7: cp8_1_vpn3 np6_0-tx-rx7 np6_1-tx-rx7 np6_2-tx-rx7 np6_3-tx-rx7
CPU   8: cp8_2_vpn0 cp8_2_kxp np6_0-tx-rx8 np6_1-tx-rx8 np6_2-tx-rx8 np6_3-tx-rx8
CPU   9: cp8_2_vpn1 np6_0-tx-rx9 np6_1-tx-rx9 np6_2-tx-rx9 np6_3-tx-rx9
CPU  10: cp8_2_vpn2 np6_0-tx-rx10 np6_1-tx-rx10 np6_2-tx-rx10 np6_3-tx-rx10
CPU  11: cp8_2_vpn3 np6_0-tx-rx11 np6_1-tx-rx11 np6_2-tx-rx11 np6_3-tx-rx11
CPU  12: cp8_3_vpn0 cp8_3_kxp np6_0-tx-rx12 np6_1-tx-rx12 np6_2-tx-rx12 np6_3-tx-rx12
CPU  13: cp8_3_vpn1 np6_0-tx-rx13 np6_1-tx-rx13 np6_2-tx-rx13 np6_3-tx-rx13
CPU  14: cp8_3_vpn2 np6_0-tx-rx14 np6_1-tx-rx14 np6_2-tx-rx14 np6_3-tx-rx14
CPU  15: cp8_3_vpn3 np6_0-tx-rx15 np6_1-tx-rx15 np6_2-tx-rx15 np6_3-tx-rx15
CPU  16: cp8_4_vpn0 cp8_4_kxp np6_0-tx-rx16 np6_1-tx-rx16 np6_2-tx-rx16 np6_3-tx-rx16
CPU  17: cp8_4_vpn1 np6_0-tx-rx17 np6_1-tx-rx17 np6_2-tx-rx17 np6_3-tx-rx17
CPU  18: cp8_4_vpn2 np6_0-tx-rx18 np6_1-tx-rx18 np6_2-tx-rx18 np6_3-tx-rx18
CPU  19: cp8_4_vpn3 np6_0-tx-rx19 np6_1-tx-rx19 np6_2-tx-rx19 np6_3-tx-rx19
CPU  20: timer cp8_5_vpn0 cp8_5_kxp np6_0-nturbo-tx-rx3 np6_0-nturbo-ips-16 np6_1-nturbo-tx-rx3 np6_2-nturbo-tx-rx3 np6_3-nturbo-tx-rx3
CPU  21: cp8_5_vpn1 np6_0-nturbo-tx-rx2 np6_0-nturbo-err1 np6_1-nturbo-tx-rx2 np6_1-nturbo-err1 np6_2-nturbo-tx-rx2 np6_2-nturbo-err1 np6_3-nturbo-tx-rx2 np6_3-nturbo-err1
CPU  22: cp8_5_vpn2 np6_0-nturbo-tx-rx1 np6_0-nturbo-ips-0 np6_1-nturbo-tx-rx1 np6_2-nturbo-tx-rx1 np6_3-nturbo-tx-rx1
CPU  23: cp8_5_vpn3 np6_0-nturbo-tx-rx0 np6_0-nturbo-err0 np6_1-nturbo-tx-rx0 np6_1-nturbo-err0 np6_2-nturbo-tx-rx0 np6_2-nturbo-err0 np6_3-nturbo-tx-rx0 np6_3-nturbo-err0
CPU  24: cp8_6_vpn0 cp8_6_kxp
CPU  25: cp8_6_vpn1
CPU  26: cp8_6_vpn2
CPU  27: cp8_6_vpn3
CPU  28: cp8_7_vpn0 cp8_7_kxp
CPU  29: cp8_7_vpn1
CPU  30: cp8_7_vpn2
CPU  31: cp8_7_vpn3
CPU  32:
CPU  33:
CPU  34:
CPU  35:
CPU  36:
CPU  37:
CPU  38:
CPU  39:
CPU ALL: cascade serial serial rtc ehci_hcd:usb1, ehci_hcd:usb2, uhci_hcd:usb9, mgmt1 uhci_hcd:usb3, uhci_hcd:usb6, mgmt2 uhci_hcd:usb4, uhci_hcd:usb7, net2280, linux-kernel-bde uhci_hcd:usb5, uhci_hcd:usb8 ahci np6_0-err0 np6_0-nturbo-ips-1 np6_0-nturbo-ips-2 np6_0-nturbo-ips-3 np6_0-nturbo-ips-4 np6_0-nturbo-ips-5 np6_0-nturbo-ips-6 np6_0-nturbo-ips-7 np6_0-nturbo-ips-8 np6_0-nturbo-ips-9 np6_0-nturbo-ips-10 np6_0-nturbo-ips-11 np6_0-nturbo-ips-12 np6_0-nturbo-ips-13 np6_0-nturbo-ips-14 np6_0-nturbo-ips-15 np6_0-err1 np6_0-nturbo-ips-17 np6_0-nturbo-ips-18 np6_0-nturbo-ips-19 np6_0-nturbo-ips-20 np6_0-nturbo-ips-21 np6_0-nturbo-ips-22 np6_0-nturbo-ips-23 np6_0-nturbo-ips-24 np6_0-nturbo-ips-25 np6_0-nturbo-ips-26 np6_0-nturbo-ips-27 np6_0-nturbo-ips-28 np6_0-nturbo-ips-29 np6_0-nturbo-ips-30 np6_0-nturbo-ips-31 np6_1-err0 np6_1-err1 np6_2-err0 np6_2-err1 np6_3-err0 np6_3-err1
```

### 3980E running 5.6 special build

```
CPU   0: cp9vpn_0_p0v0 cp9kxp_0_p0v0
CPU   1: cp9vpn_0_p1v0
CPU   2: cp9vpn_0_p2v0 cp9kxp_0_p2v0 np6_0-nturbo-tx-rx0 np6_0-nturbo-err0 np6_1-nturbo-tx-rx0 np6_1-nturbo-err0 np6_2-nturbo-tx-rx0 np6_2-nturbo-err0 np6_3-nturbo-tx-rx0 np6_3-nturbo-err0 np6_4-nturbo-tx-rx0 np6_4-nturbo-err0 np6_5-nturbo-tx-rx0 np6_5-nturbo-err0 np6_6-nturbo-tx-rx0 np6_6-nturbo-err0 np6_7-nturbo-tx-rx0 np6_7-nturbo-err0 np6_8-nturbo-tx-rx0 np6_8-nturbo-err0 np6_9-nturbo-tx-rx0 np6_9-nturbo-err0 np6_10-nturbo-tx-rx0 np6_10-nturbo-err0 np6_11-nturbo-tx-rx0 np6_11-nturbo-err0 np6_12-nturbo-tx-rx0 np6_12-nturbo-err0 np6_13-nturbo-tx-rx0 np6_13-nturbo-err0 np6_14-nturbo-tx-rx0 np6_14-nturbo-err0 np6_15-nturbo-tx-rx0 np6_15-nturbo-err0 np6_16-nturbo-tx-rx0 np6_16-nturbo-err0 np6_17-nturbo-tx-rx0 np6_17-nturbo-err0 np6_18-nturbo-tx-rx0 np6_18-nturbo-err0 np6_19-nturbo-tx-rx0 np6_19-nturbo-err0 np6_20-nturbo-tx-rx0 np6_20-nturbo-err0 np6_21-nturbo-tx-rx0 np6_21-nturbo-err0 np6_22-nturbo-tx-rx0 np6_22-nturbo-err0 np6_23-nturbo-tx-rx0 np6_23-nturbo-err0 np6_24-nturbo-tx-rx0 np6_24-nturbo-err0 np6_25-nturbo-tx-rx0 np6_25-nturbo-err0 np6_26-nturbo-tx-rx0 np6_26-nturbo-err0 np6_27-nturbo-tx-rx0 np6_27-nturbo-err0
CPU   3: cp9vpn_0_p3v0 cp9kxp_0_p3v0 np6_0-nturbo-tx-rx1 np6_0-nturbo-ips-0 np6_1-nturbo-tx-rx1 np6_2-nturbo-tx-rx1 np6_3-nturbo-tx-rx1 np6_4-nturbo-tx-rx1 np6_5-nturbo-tx-rx1 np6_6-nturbo-tx-rx1 np6_7-nturbo-tx-rx1 np6_8-nturbo-tx-rx1 np6_9-nturbo-tx-rx1 np6_10-nturbo-tx-rx1 np6_11-nturbo-tx-rx1 np6_12-nturbo-tx-rx1 np6_13-nturbo-tx-rx1 np6_14-nturbo-tx-rx1 np6_15-nturbo-tx-rx1 np6_16-nturbo-tx-rx1 np6_17-nturbo-tx-rx1 np6_18-nturbo-tx-rx1 np6_19-nturbo-tx-rx1 np6_20-nturbo-tx-rx1 np6_21-nturbo-tx-rx1 np6_22-nturbo-tx-rx1 np6_23-nturbo-tx-rx1 np6_24-nturbo-tx-rx1 np6_25-nturbo-tx-rx1 np6_26-nturbo-tx-rx1 np6_27-nturbo-tx-rx1
CPU   4: cp9vpn_1_p0v0 cp9kxp_1_p0v0
CPU   5: cp9vpn_1_p1v0 cp9kxp_1_p1v0
CPU   6: cp9vpn_1_p2v0 cp9kxp_1_p2v0
CPU   7: cp9vpn_1_p3v0 cp9kxp_1_p3v0
CPU   8: cp9vpn_2_p0v0 cp9kxp_2_p0v0
CPU   9: cp9vpn_2_p1v0 cp9kxp_2_p1v0
CPU  10: cp9vpn_2_p2v0 cp9kxp_2_p2v0
CPU  11: cp9vpn_2_p3v0 cp9kxp_2_p3v0
CPU  12: cp9vpn_3_p0v0 cp9kxp_3_p0v0
CPU  13: cp9vpn_3_p1v0 cp9kxp_3_p1v0
CPU  14: cp9vpn_3_p2v0 cp9kxp_3_p2v0
CPU  15: cp9vpn_3_p3v0 cp9kxp_3_p3v0
CPU  16:
CPU  17:
CPU  18:
CPU  19:
CPU  20: np6_0-nturbo-tx-rx2 np6_0-nturbo-ips-1 np6_1-nturbo-tx-rx2 np6_2-nturbo-tx-rx2 np6_3-nturbo-tx-rx2 np6_4-nturbo-tx-rx2 np6_5-nturbo-tx-rx2 np6_6-nturbo-tx-rx2 np6_7-nturbo-tx-rx2 np6_8-nturbo-tx-rx2 np6_9-nturbo-tx-rx2 np6_10-nturbo-tx-rx2 np6_11-nturbo-tx-rx2 np6_12-nturbo-tx-rx2 np6_13-nturbo-tx-rx2 np6_14-nturbo-tx-rx2 np6_15-nturbo-tx-rx2 np6_16-nturbo-tx-rx2 np6_17-nturbo-tx-rx2 np6_18-nturbo-tx-rx2 np6_19-nturbo-tx-rx2 np6_20-nturbo-tx-rx2 np6_21-nturbo-tx-rx2 np6_22-nturbo-tx-rx2 np6_23-nturbo-tx-rx2 np6_24-nturbo-tx-rx2 np6_25-nturbo-tx-rx2 np6_26-nturbo-tx-rx2 np6_27-nturbo-tx-rx2
CPU  21: np6_0-nturbo-tx-rx3 np6_0-nturbo-err1 np6_1-nturbo-tx-rx3 np6_1-nturbo-err1 np6_2-nturbo-tx-rx3 np6_2-nturbo-err1 np6_3-nturbo-tx-rx3 np6_3-nturbo-err1 np6_4-nturbo-tx-rx3 np6_4-nturbo-err1 np6_5-nturbo-tx-rx3 np6_5-nturbo-err1 np6_6-nturbo-tx-rx3 np6_6-nturbo-err1 np6_7-nturbo-tx-rx3 np6_7-nturbo-err1 np6_8-nturbo-tx-rx3 np6_8-nturbo-err1 np6_9-nturbo-tx-rx3 np6_9-nturbo-err1 np6_10-nturbo-tx-rx3 np6_10-nturbo-err1 np6_11-nturbo-tx-rx3 np6_11-nturbo-err1 np6_12-nturbo-tx-rx3 np6_12-nturbo-err1 np6_13-nturbo-tx-rx3 np6_13-nturbo-err1 np6_14-nturbo-tx-rx3 np6_14-nturbo-err1 np6_15-nturbo-tx-rx3 np6_15-nturbo-err1 np6_16-nturbo-tx-rx3 np6_16-nturbo-err1 np6_17-nturbo-tx-rx3 np6_17-nturbo-err1 np6_18-nturbo-tx-rx3 np6_18-nturbo-err1 np6_19-nturbo-tx-rx3 np6_19-nturbo-err1 np6_20-nturbo-tx-rx3 np6_20-nturbo-err1 np6_21-nturbo-tx-rx3 np6_21-nturbo-err1 np6_22-nturbo-tx-rx3 np6_22-nturbo-err1 np6_23-nturbo-tx-rx3 np6_23-nturbo-err1 np6_24-nturbo-tx-rx3 np6_24-nturbo-err1 np6_25-nturbo-tx-rx3 np6_25-nturbo-err1 np6_26-nturbo-tx-rx3 np6_26-nturbo-err1 np6_27-nturbo-tx-rx3 np6_27-nturbo-err1
CPU  22:
CPU  23:
CPU  24:
CPU  25:
CPU  26:
CPU  27:
CPU  28: np6_0-tx-rx0 np6_2-tx-rx0 np6_4-tx-rx0 np6_6-tx-rx0 np6_8-tx-rx0 np6_15-tx-rx0 np6_22-tx-rx0
CPU  29: np6_0-tx-rx1 np6_2-tx-rx1 np6_4-tx-rx1 np6_6-tx-rx1 np6_8-tx-rx1 np6_15-tx-rx1 np6_22-tx-rx1
CPU  30: np6_0-tx-rx2 np6_2-tx-rx2 np6_4-tx-rx2 np6_6-tx-rx2 np6_8-tx-rx2 np6_15-tx-rx2 np6_22-tx-rx2
CPU  31: np6_0-tx-rx3 np6_2-tx-rx3 np6_4-tx-rx3 np6_6-tx-rx3 np6_8-tx-rx3 np6_15-tx-rx3 np6_22-tx-rx3
CPU  32: np6_0-tx-rx4 np6_2-tx-rx4 np6_4-tx-rx4 np6_6-tx-rx4 np6_9-tx-rx0 np6_16-tx-rx0 np6_23-tx-rx0
CPU  33: np6_0-tx-rx5 np6_2-tx-rx5 np6_4-tx-rx5 np6_6-tx-rx5 np6_9-tx-rx1 np6_16-tx-rx1 np6_23-tx-rx1
CPU  34: np6_0-tx-rx6 np6_2-tx-rx6 np6_4-tx-rx6 np6_6-tx-rx6 np6_9-tx-rx2 np6_16-tx-rx2 np6_23-tx-rx2
CPU  35: np6_0-tx-rx7 np6_2-tx-rx7 np6_4-tx-rx7 np6_6-tx-rx7 np6_9-tx-rx3 np6_16-tx-rx3 np6_23-tx-rx3
CPU  36: np6_0-tx-rx8 np6_2-tx-rx8 np6_4-tx-rx8 np6_6-tx-rx8 np6_10-tx-rx0 np6_17-tx-rx0 np6_24-tx-rx0
CPU  37: np6_0-tx-rx9 np6_2-tx-rx9 np6_4-tx-rx9 np6_6-tx-rx9 np6_10-tx-rx1 np6_17-tx-rx1 np6_24-tx-rx1
CPU  38: np6_0-tx-rx10 np6_0-nturbo-tx-rx4 np6_0-nturbo-ips-24 np6_1-nturbo-tx-rx4 np6_2-tx-rx10 np6_2-nturbo-tx-rx4 np6_3-nturbo-tx-rx4 np6_4-tx-rx10 np6_4-nturbo-tx-rx4 np6_5-nturbo-tx-rx4 np6_6-tx-rx10 np6_6-nturbo-tx-rx4 np6_7-nturbo-tx-rx4 np6_8-nturbo-tx-rx4 np6_9-nturbo-tx-rx4 np6_10-tx-rx2 np6_10-nturbo-tx-rx4 np6_11-nturbo-tx-rx4 np6_12-nturbo-tx-rx4 np6_13-nturbo-tx-rx4 np6_14-nturbo-tx-rx4 np6_15-nturbo-tx-rx4 np6_16-nturbo-tx-rx4 np6_17-tx-rx2 np6_17-nturbo-tx-rx4 np6_18-nturbo-tx-rx4 np6_19-nturbo-tx-rx4 np6_20-nturbo-tx-rx4 np6_21-nturbo-tx-rx4 np6_22-nturbo-tx-rx4 np6_23-nturbo-tx-rx4 np6_24-tx-rx2 np6_24-nturbo-tx-rx4 np6_25-nturbo-tx-rx4 np6_26-nturbo-tx-rx4 np6_27-nturbo-tx-rx4
CPU  39: timer np6_0-tx-rx11 np6_0-nturbo-tx-rx5 np6_0-nturbo-ips-25 np6_1-nturbo-tx-rx5 np6_2-tx-rx11 np6_2-nturbo-tx-rx5 np6_3-nturbo-tx-rx5 np6_4-tx-rx11 np6_4-nturbo-tx-rx5 np6_5-nturbo-tx-rx5 np6_6-tx-rx11 np6_6-nturbo-tx-rx5 np6_7-nturbo-tx-rx5 np6_8-nturbo-tx-rx5 np6_9-nturbo-tx-rx5 np6_10-tx-rx3 np6_10-nturbo-tx-rx5 np6_11-nturbo-tx-rx5 np6_12-nturbo-tx-rx5 np6_13-nturbo-tx-rx5 np6_14-nturbo-tx-rx5 np6_15-nturbo-tx-rx5 np6_16-nturbo-tx-rx5 np6_17-tx-rx3 np6_17-nturbo-tx-rx5 np6_18-nturbo-tx-rx5 np6_19-nturbo-tx-rx5 np6_20-nturbo-tx-rx5 np6_21-nturbo-tx-rx5 np6_22-nturbo-tx-rx5 np6_23-nturbo-tx-rx5 np6_24-tx-rx3 np6_24-nturbo-tx-rx5 np6_25-nturbo-tx-rx5 np6_26-nturbo-tx-rx5 np6_27-nturbo-tx-rx5
CPU  40: np6_0-tx-rx12 np6_2-tx-rx12 np6_4-tx-rx12 np6_6-tx-rx12 np6_11-tx-rx0 np6_18-tx-rx0 np6_25-tx-rx0
CPU  41: np6_0-tx-rx13 np6_2-tx-rx13 np6_4-tx-rx13 np6_6-tx-rx13 np6_11-tx-rx1 np6_18-tx-rx1 np6_25-tx-rx1
CPU  42: np6_1-tx-rx0 np6_3-tx-rx0 np6_5-tx-rx0 np6_7-tx-rx0 np6_11-tx-rx2 np6_18-tx-rx2 np6_25-tx-rx2
CPU  43: np6_1-tx-rx1 np6_3-tx-rx1 np6_5-tx-rx1 np6_7-tx-rx1 np6_11-tx-rx3 np6_18-tx-rx3 np6_25-tx-rx3
CPU  44: np6_1-tx-rx2 np6_3-tx-rx2 np6_5-tx-rx2 np6_7-tx-rx2 np6_12-tx-rx0 np6_19-tx-rx0 np6_26-tx-rx0
CPU  45: np6_1-tx-rx3 np6_3-tx-rx3 np6_5-tx-rx3 np6_7-tx-rx3 np6_12-tx-rx1 np6_19-tx-rx1 np6_26-tx-rx1
CPU  46: np6_1-tx-rx4 np6_3-tx-rx4 np6_5-tx-rx4 np6_7-tx-rx4 np6_12-tx-rx2 np6_19-tx-rx2 np6_26-tx-rx2
CPU  47: np6_1-tx-rx5 np6_3-tx-rx5 np6_5-tx-rx5 np6_7-tx-rx5 np6_12-tx-rx3 np6_19-tx-rx3 np6_26-tx-rx3
CPU  48: np6_1-tx-rx6 np6_3-tx-rx6 np6_5-tx-rx6 np6_7-tx-rx6 np6_13-tx-rx0 np6_20-tx-rx0 np6_27-tx-rx0
CPU  49: np6_1-tx-rx7 np6_3-tx-rx7 np6_5-tx-rx7 np6_7-tx-rx7 np6_13-tx-rx1 np6_20-tx-rx1 np6_27-tx-rx1
CPU  50: np6_1-tx-rx8 np6_3-tx-rx8 np6_5-tx-rx8 np6_7-tx-rx8 np6_13-tx-rx2 np6_20-tx-rx2 np6_27-tx-rx2
CPU  51: np6_1-tx-rx9 np6_3-tx-rx9 np6_5-tx-rx9 np6_7-tx-rx9 np6_13-tx-rx3 np6_20-tx-rx3 np6_27-tx-rx3
CPU  52: np6_1-tx-rx10 np6_3-tx-rx10 np6_5-tx-rx10 np6_7-tx-rx10 np6_14-tx-rx0 np6_21-tx-rx0
CPU  53: np6_1-tx-rx11 np6_3-tx-rx11 np6_5-tx-rx11 np6_7-tx-rx11 np6_14-tx-rx1 np6_21-tx-rx1
CPU  54: np6_1-tx-rx12 np6_3-tx-rx12 np6_5-tx-rx12 np6_7-tx-rx12 np6_14-tx-rx2 np6_21-tx-rx2
CPU  55: np6_1-tx-rx13 np6_3-tx-rx13 np6_5-tx-rx13 np6_7-tx-rx13 np6_14-tx-rx3 np6_21-tx-rx3
CPU ALL: cascade serial serial rtc ehci_hcd:usb1, ehci_hcd:usb2, , linux-kernel-bde, linux-kernel-bde ahci mgmt1 mgmt1-TxRx-0 mgmt2 mgmt2-TxRx-0 cp9vpn_0 cp9vpn_0-prng cp9vpn_1 cp9vpn_1-prng cp9vpn_2 cp9vpn_2-prng cp9vpn_3 cp9vpn_3-prng cp9kxp_0_p1v0 cp9kxp_0 cp9kxp_0-prng cp9kxp_1 cp9kxp_1-prng cp9kxp_2 cp9kxp_2-prng cp9kxp_3 cp9kxp_3-prng np6_0-err0 np6_0-nturbo-ips-2 np6_0-nturbo-ips-3 np6_0-nturbo-ips-4 np6_0-nturbo-ips-5 np6_0-nturbo-ips-6 np6_0-nturbo-ips-7 np6_0-nturbo-ips-8 np6_0-nturbo-ips-9 np6_0-nturbo-ips-10 np6_0-nturbo-ips-11 np6_0-nturbo-ips-12 np6_0-nturbo-ips-13 np6_0-nturbo-ips-14 np6_0-nturbo-ips-15 np6_0-nturbo-ips-16 np6_0-nturbo-ips-17 np6_0-nturbo-ips-18 np6_0-nturbo-ips-19 np6_0-nturbo-ips-20 np6_0-nturbo-ips-21 np6_0-nturbo-ips-22 np6_0-nturbo-ips-23 np6_0-err1 np6_0-nturbo-ips-26 np6_0-nturbo-ips-27 np6_0-nturbo-ips-28 np6_0-nturbo-ips-29 np6_0-nturbo-ips-30 np6_0-nturbo-ips-31 np6_0-nturbo-ips-32 np6_0-nturbo-ips-33 np6_0-nturbo-ips-34 np6_0-nturbo-ips-35 np6_0-nturbo-ips-36 np6_0-nturbo-ips-37 np6_0-nturbo-ips-38 np6_0-nturbo-ips-39 np6_0-nturbo-ips-40 np6_0-nturbo-ips-41 np6_0-nturbo-ips-42 np6_0-nturbo-ips-43 np6_0-nturbo-ips-44 np6_0-nturbo-ips-45 np6_0-nturbo-ips-46 np6_0-nturbo-ips-47 np6_1-err0 np6_1-err1 np6_2-err0 np6_2-err1 np6_3-err0 np6_3-err1 np6_4-err0 np6_4-err1 np6_5-err0 np6_5-err1 np6_6-err0 np6_6-err1 np6_7-err0 np6_7-err1 np6_8-err0 np6_8-err1 np6_9-err0 np6_9-err1 np6_10-err0 np6_10-err1 np6_11-err0 np6_11-err1 np6_12-err0 np6_12-err1 np6_13-err0 np6_13-err1 np6_14-err0 np6_14-err1 np6_15-err0 np6_15-err1 np6_16-err0 np6_16-err1 np6_17-err0 np6_17-err1 np6_18-err0 np6_18-err1 np6_19-err0 np6_19-err1 np6_20-err0 np6_20-err1 np6_21-err0 np6_21-err1 np6_22-err0 np6_22-err1 np6_23-err0 np6_23-err1 np6_24-err0 np6_24-err1 np6_25-err0 np6_25-err1 np6_26-err0 np6_26-err1 np6_27-err0 np6_27-err1
```
