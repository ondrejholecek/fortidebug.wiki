# script.py

## Summary

This utility executes custom commands as defined in provided XML file.

The XML file can contain simple or more complex commands, it can conditionally execute some parts based on remote FortiOS version, run internal parses and use their results, save and operated based on user define parameters, etc.

## Usage

Besides the standard command line parameters that most utilities share, following local commands are recognized:

### Action parameters - exactly one of these must be specified:

* `--list` Checks what cycle names are available in the file referenced by `--script` option and shown a simple description as specified within the file.

* `--cycle` Runs the cycle specified by its name. This option can be used multiple times to run more different cycles (sequentially). If `--cycle-time` option is also used (see bellow), this time is counted for all cycles together.

### Mandatory parameters:

* `--script` Path to the XML script to process. If the path is simple filesystem path, that file is loaded directly. It can also be a URL, in which case this is first downloaded and then executed in the same way as if it was a local file. 

   Example of a local file can be "/home/user/myscript.xml" for Linux-based systems or "c:\users\user\desktop\myscript.xml" when running on Windows. 

   For URLs, at least HTTP and HTTPs protocols are supported (HTTPs is strongly recommended due to sensitive nature of the script - the commands are not restricted anyhow). There are some URL that are usable by anybody:
   * [[https://scripts.fortimonitor.com/global/latest.xml]] - Contains general troubleshooting commands for many different subsystems on FortiOS. It automatically redirects to the latest version.

### Not-so-optional parameters:

* `--output` If used, the output of each command is appended to the specified file. The format of the file is "JSON Line". See the "Output file" section for detailed format description.

   This option should be used most of the time when you plan to analyse the commands output later (like when sending the output file to the support).

### Optional parameters:

* `--cycle-time` Minimal time (in seconds) one big cycle can run. If the cycle finished before this time, the next cycle will be delayed until the rest of the `--cycle-time` passes. If the last cycle took more time than this minimum, the next cycle is started immediately.

* `--profile` Specifies the profile name to use. Each profile must be defined inside the XML file. Each cycle definition has the default profile name for the cycle, but this option can be used force different profile.

   Profile contains the "administrative" parameters for the cycle, like the delay between subsequent commands.

* `--param` The command definition can use some parameters. Some are defined automatically when the script is running, but it is possible to also specify the parameters manually. This option can be specified multiple times to set different parameters.

   It can be useful for example when the script focuses on specific network interface, but it is unknown which interface it should be when the script is being written. 

   Following formats are recognized:
   * "s:name:value" - Parameter called "name" will have the simple string "value". Example: "s:test:value".
   * "l:name:delimiter:value1,value2,..." - Parameter called "name" will be a list of strings. The delimiter is used to control how to split the values. For example "l:test:,:v1,v2,v3" means that the parameter "test" will contain values "v1", "v2" and "v3".

* `--quiet` By default (without using this option) the output of each command is written to the standard program output. This is mainly to see the progress of the script and it is not meant for saving the output (see `--output` option). If `--quiet` is specified, output of the commands will not be shown and only debug and error messages will be printed on the console.


## Output file

