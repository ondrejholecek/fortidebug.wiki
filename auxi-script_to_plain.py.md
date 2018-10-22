# Summary

This program converts the (possibly compressed) `JSON Lines`-formatted output of [[script.py|utilities/script.py]] utility to SSH session-like output, which can be further processed by the internal plotter. 

Be aware that the precise time information from the original file is lost because the parser expects just one time output at the beginning of each cycle.

Also any additional information than the commands and their outputs is lost.

# Input and output 

Input file is specified with `--input` command line argument. By default the file in [[bzip2|http://www.bzip.org/]] compressed [["JSON Lines" format|http://jsonlines.org/]] is expected. If the file has already been decompressed elsewhere, you can also use the `--no-compressed` command line option.

**Warning:** The bzip2 compression in [[script.py|utilities/script.py]] adds a (short) new bzip2 header every couple of lines. This is to allow the file to be written continuously to the disk without risking a corruption in case something goes wrong. On Linux and MacOS `bzip2` and `bzcat` programs can handle it without problem, but for example WinZip can not. Inability to decompress it correctly will result in the significantly shortened "decompressed" file or inability to decompress it completely.

The output is written into file specified by `--output` command line parameter. If not specified, it will be written to standard output.

# Timezone

As the FortiGate `execute time` and `execute date` commands do not show the timezone, this program uses the UTC time by default. If you need the output in a specific timezone, you can specify it with `--tz-output` command line parameter. Its argument should be the standard timezone name like `Europe/Prague`. To list the common timezone names use `--timezone` command line parameter.

# Example

```
$ ./script_to_plain.py --in script-output.jsonl.bz2 --tz-output Europe/Prague
fgt-1 (global) # exe date
current date is: 2018-10-22

fgt-1 (global) # exe time
current time is: 09:02:22
last ntp sync:Mon Oct 10 09:02:22 2018

fgt-1 (global) # get system performance status
CPU states: 0% user 1% system 0% nice 99% idle 0% iowait 0% irq 0% softirq
CPU0 states: 0% user 2% system 0% nice 98% idle 0% iowait 0% irq 0% softirq
CPU1 states: 0% user 0% system 0% nice 100% idle 0% iowait 0% irq 0% softirq
CPU2 states: 0% user 0% system 0% nice 100% idle 0% iowait 0% irq 0% softirq
[...]

fgt-1 (global) # diagnose sys session6 full-stat
session table:           table_size=1048576 max_depth=1 used=2
misc info:       session_count=1 setup_rate=0 exp_count=0 clash=12
        memory_tension_drop=0 ephemeral=0/0 removeable=0
[...]
```