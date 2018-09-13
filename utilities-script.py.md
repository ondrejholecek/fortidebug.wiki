# Summary

This utility executes custom commands as defined in provided XML file.

The XML file can contain simple or more complex commands, it can conditionally execute some parts based on remote FortiOS version, run internal parses and use their results, save and operated based on user define parameters, etc.

# Usage

Besides the standard command line parameters that most utilities share, following local commands are recognized:

## Action parameters - exactly one of these must be specified:

* `--list` Checks what cycle names are available in the file referenced by `--script` option and shown a simple description as specified within the file.

* `--cycle` Runs the cycle specified by its name. This option can be used multiple times to run more different cycles (sequentially). If `--cycle-time` option is also used (see bellow), this time is counted for all cycles together.

## Mandatory parameters:

* `--script` Path to the XML script to process. If the path is simple filesystem path, that file is loaded directly. It can also be a URL, in which case this is first downloaded and then executed in the same way as if it was a local file. 

   Example of a local file can be "/home/user/myscript.xml" for Linux-based systems or "c:\users\user\desktop\myscript.xml" when running on Windows. 

   For URLs, at least HTTP and HTTPs protocols are supported (HTTPs is strongly recommended due to sensitive nature of the script - the commands are not restricted anyhow). There are some URL that are usable by anybody:
   * [[https://scripts.fortimonitor.com/global/latest.xml]] - Contains general troubleshooting commands for many different subsystems on FortiOS. It automatically redirects to the latest version.

## Not-so-optional parameters:

* `--output` If used, the output of each command is appended to the specified file. The format of the file is "JSON Line". See the "Output file" section for detailed format description.

   This option should be used most of the time when you plan to analyse the commands output later (like when sending the output file to the support).

## Optional parameters:

* `--compress` By default the `--output` file is compressed using bzip2 algorithm. This option specifies the number of outputs to be buffered before they are compressed and written to the output file. By default it is saved every 10 outputs and the resulting file is about 20 % of the uncompressed file. To disable compression completely use 0.

   If the program is terminated nicely (using CTRL+c, also on Windows - closing the window does not work correctly), the latest buffer is also saved. However, if the program crashes for some reason, the unsaved data is lost, so set the number reasonably.

* `--cycle-time` Minimal time (in seconds) one big cycle can run. If the cycle finished before this time, the next cycle will be delayed until the rest of the `--cycle-time` passes. If the last cycle took more time than this minimum, the next cycle is started immediately.

* `--profile` Specifies the profile name to use. Each profile must be defined inside the XML file. Each cycle definition has the default profile name for the cycle, but this option can be used force different profile.

   Profile contains the "administrative" parameters for the cycle, like the delay between subsequent commands.

* `--param` The command definition can use some parameters. Some are defined automatically when the script is running, but it is possible to also specify the parameters manually. This option can be specified multiple times to set different parameters.

   It can be useful for example when the script focuses on specific network interface, but it is unknown which interface it should be when the script is being written. 

   Following formats are recognized:
   * `s:name:value` Parameter called "name" will have the simple string "value". Example: "s:test:value".
   * `l:name:delimiter:value1,value2,...` Parameter called "name" will be a list of strings. The delimiter is used to control how to split the values. For example "l:test:,:v1,v2,v3" means that the parameter "test" will contain values "v1", "v2" and "v3".

* `--quiet` By default (without using this option) the output of each command is written to the standard program output. This is mainly to see the progress of the script and it is not meant for saving the output (see `--output` option). If `--quiet` is specified, output of the commands will not be shown and only debug and error messages will be printed on the console.


# Output file

The output is always appended (ie. it is never automatically truncated). The format is "JSON Lines", meaning that each command output is a separate JSON structure on its own line.

The structure contains a hash array with following elements:
- `command` Full command that was executed (including inline replacements and parameters).
- `context` The context in which the command was executed, can be:
   - `null` when executed in global context
   - `""` (empty) when executed in management VDOM
   - `"vdom name"` when executed in a specific VDOM
- `output` Output of the command. If the command was a simple FortiOS command, this is the text output received on terminal. 
   
   If the internal parser was called, the output is a JSON structure containing the data as received from the parser. Parsers are used to run one or more commands on the background and calculate some parser-specific results (for example extract multiple similar parts of the command output and prepare some kind of summary).

- `time` Time when the command was executed. 

  This can either be time on the FortiGate device (default) or the local time on the computer running the script (see `--time-source` option shared by most of the utilities). The time format can also vary as specified by the shared option `--time-format` (by default it is human readable timestamp with the UTC offset).

- `flags` Used to describe operation parameters of the script. Currently following flags are saved:
   - `time_source` Value of `--time-source` option used when the script was started.
   - `time_format` Value of `--time-format` option used when the script was started.
   - `filename` Script file or URL specified on the command line.
   - `real_filename` Script final URL after all redirections.

- `parameters` Hash array of the parameters at the time the command was executed. Be aware that only parameters with name starting with `>` character are saved (without the `>` character).
  
  The main reason for this element is to save some specific device state when the command was executed. For example when some command output depends on previously executed commands. The parameter usually has to be set manually in the XML script and its meaning is not standardised.

# XML script file format

## Generic structure 

The top level element must be `<fortimonitor_scriptfile>` with mandatory `version` attribute. The current version is "1".

### Optional blocks

- `<profiles>` Specifies a list of profiles that can be either associated with each cycle in its definition, or overridden by the command line option. Profiles control the operational parameters of the cycle.
  
   There is the built-in "default" profile that is used in case the cycle specifies no profile name or the profile it specified does not exist.

   Following are the options currently configurable:
   - `<intercommand_sleep>` Delay in seconds (can be decimal number) between subsequent commands. This is implemented to prevent overloading the FortiGate with too much commands. The default value is 0.5 seconds.

   Example of custom profile called "myprofile" with reduced delay:
   ```
   <profiles>
      <profile name="mmyprofile">
         <intercommand_sleep>0.1</intercommand_sleep>
      </profile>
   </profiles>
   ```

- `<plists>` Parameter list name can be specified by each cycle. This is a space where the runtime parameters are stored during the cycle lifetime, but there can be also some parameters prepared before the cycle is started. This can be done either by defining it inside this parameter list element or by command line option. Command line option overwrites the parameters specified in the XML file.

   This can be used for example when writing XML scripts to troubleshoot one network interface when the interface name is unknown in advance. In that case, the parameter such as "iface" can be defined and used in the cycle instead of the real interface name (as `${iface}`). The person running the script then uses the `--param` command line option to select the right interface name.

   Example with "iface" parameter and default value "port3":
   ```
   <plists>
      <parameters name="main">
         <param name="iface" value="port3"/>
      </parameters>
   </plists>
   ```

   In the cycle the command can look like following. Any occurrence of `${param}` will be replaced by the value of the parameter:
   ```
   <simple> diagnose hardware deviceinfo nic ${iface} </simple>
   ```

   
   And to overwrite it on command line use `--param s:iface:port5` option.

### Mandatory blocks

- `<cycles>` Contains definitions of the commands to be executed on the device (aka "cycle"). 

   Each cycle is specified in its own `<cycle>` child element with at least the "name" attribute. Following attributes are recognized:
   - `name` Name of the cycle. Mandatory. Used on command line to start the right cycle.
   - `desc` Description of the cycle. Is is printed when user runs the utility with `--list` option.
   - `profile` Profile name to apply when running the cycle. Can be overridden on command line with `--profile` option. If not specified, built-in "default" is used.
   - `parameters` Parameter list name to apply when running the cycle. If not specified, empty list is created.

   Child elements of the `<cycle>` element control the flow of the script and the commands to be executed.

   Example of a cycle called "mycycle" with profile and parameter list, running just one simple command:
   ```
   <cycles>
      <cycle name="mycycle" desc="Documentation example cycle" profile="main" parameters="main">
         <simple> get system performance status </simple>
      </cycle>
   </cycles>

## Cycle command elements

Please see the dedicated wiki page for [[cycle command elements|utilities/script.py/cycle-elements]].

# FAQ
1. How do I know what commands will be executed on my device?

   You can open the script file in your favourite XML editor (built-in XML viewer in Chrome or Firefox will do well). If you got the URL, you can download it first. The syntax is quite self-explanatory and you can refer to [XML script file format section](https://github.com/ondrejholecek/fortimonitor/wiki/utilities-script.py#xml-script-file-format) if you have any doubts.

2. How to read the compressed output file on Windows?

   The output file is [bzip2](https://en.wikipedia.org/wiki/Bzip2) compressed text file with [JSON Lines](http://jsonlines.org/) structure. You can install any utility that supports this format to decompress it and then open in a text editor. The one that was tested is [[https://www.7-zip.org/]].