# Summary

The same as the `diagnose sys mpstat` on FortiGate, but prefix each line with the timestamp to make it easier to
process for subsequent scripts.

As true for most of the utilities, the timestamp format can be configured with `--time-format` command line option and the time source with `--time-source` command line option.

## Example:

```
$ ./continuous_mpstat.py --host 10.0.0.1
[2018-09-04 12:07:44+02:00] (mpstat) TIME        CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal   %idle
[2018-09-04 12:07:44+02:00] (mpstat) 12:07:44 PM all    0.00    0.00    0.91    0.00    0.00    0.00    0.00   99.09
[2018-09-04 12:07:44+02:00] (mpstat)               0    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00
[2018-09-04 12:07:44+02:00] (mpstat)               1    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00
[...]
[2018-09-04 12:07:44+02:00] (mpstat)
[2018-09-04 12:07:45+02:00] (mpstat) TIME        CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal   %idle
[2018-09-04 12:07:45+02:00] (mpstat) 12:07:45 PM all    0.00    0.00    1.57    0.00    0.00    0.00    0.00   98.43
[2018-09-04 12:07:45+02:00] (mpstat)               0    0.00    0.00    7.92    0.00    0.00    0.00    0.00   92.08
[2018-09-04 12:07:45+02:00] (mpstat)               1    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00
[...]
```
