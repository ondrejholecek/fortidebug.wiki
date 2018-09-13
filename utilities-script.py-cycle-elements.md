# Commands to execute

## &#60;simple&#62;

Executes a simple command specified as a text of this element. The command has to immediately return its output terminate.
   
### Optional attributes:

- `context` Ignored for devices with VDOMs disabled. Specifies in which context the command should be execute. Can be `global` to execute in global context, `mgmt_vdom` to execute in the context of currently configured management vdom, or `vdom` to execute in the context of VDOM presented in `vdom` attribute. If this attribute is not present, `global` context is used.
- `vdom` Used when the `context` is `vdom` - in that case it is mandatory attribute.

### Example:
```
<simple context="global"> get system performance status </simple>
```

## &#60;continuous&#62;

Executes a command that does not simply return an output and terminates. Instead, such command prints repetitive output with updated values every few seconds. For example `diagnose sys top` or `diagnose sys mpstat`.

### Mandatory attributes:
- `context`, `vdom` Have the same meaning as for `<simple>` element.
- `separator` String in the output that separates two consecutive parts. 
- `timeout` How log in seconds to keep the command running.
- `quit` What sequence of characters to send in order to terminate the command. Escape characters are interpreted.
 
### Optional attributes:
- `ignore` If this string is present in the output of the command, it is removed. This happens even before the output is divided into parts using the `separator` attribute. Escape characters are interpreted in this string.

### Example:

```
<continuous separator="Run Time:" timeout="30" ignore="\x1b[H\x1b[J" quit="q">
   diag sys top 5 30
</continuous>
```
or
```
<continuous separator="   CPU [" timeout="30" ignore="\x1b[H\x1b[J" quit="q">
   diag sys top-summary "-i 5 -s mem"
</continuous>
```

## &#60;parser&#62;

Calls one of the internal parsers. The parser usually runs one or more commands and extract and combine the interesting parts. The results are returned as a parser-dependent JSON structure. 

*Please note that to correctly configure parsers inputs and outputs, one needs to understand the FortiMonitor source code. Therefore such parameters are not explained in depth here and I would suggest to check the sample XML files and the source code to understand it completely.*

### Mandatory attributes:
- `name` Name of the parser in the source code.

### Optional attributes:
- `silent` Normally the JSON output of the parser is printed to standard output and also written to output file. If this is set to "yes", nothing will be printed or saved. Outputs can still be saved to parameters as written bellow.

### Optional child elements:
- `<input>` If the parser expects some input parameters, those must be specified here. 

   The `<input>` element has one or more `param` child elements that specify what local parameter will be forwarded, or `static` child elements to specify the parser parameter manually.

- `<store>` The parser can voluntarily implement a function to convert its results into a simple string or list, which can be further used as a parameter to other functions.
   
   The `<store>` element must have one or more `<param>` child elements with attributes `type` to specify what kind of information should be extracted and `name` to specify the name of the parameter that will store this information.

### Example:

```
<parser name="WADSummary">
   <store>
      <param type="wad_contexts_managers"    name="wad_contexts_managers"/>     <!-- get wad context managers -->
      <param type="wad_contexts_dispatchers" name="wad_contexts_dispatchers"/>  <!-- get wad dispatchers -->
      <param type="wad_contexts_workers"     name="wad_contexts_workers"/>      <!-- get wad workers (+wanopt) -->
      <param type="wad_contexts_informers"   name="wad_contexts_informers"/>    <!-- get wad informers -->
   </store>
</parser>
```
or
```
<parser name="DiagSysTop">
   <input>
      <static value="1" type="int"/>               <!-- collect interval -->
      <static value="pid"/>                        <!-- filter by PID    -->
      <parameter name="wad_pids_all" type="int"/>  <!-- send wad pids    -->
   </input>
</parser>
```

# Command to manipulate with parameters

## &#60;set&#62;

Sets the parameter to specific value provided as the element text.

### Mandatory attributes:
- `name` of the parameter to set.

### Example:
```
<set name="npu_id">1</set>
```

## &#60;unset&#62;

Deletes the parameter from the parameters list.

### Mandatory attributes:
- `name` of the parameter to delete.

### Example:
```
<unset name="npu_id"/>
```

## &#60;merge&#62;

Merges multiple independent parameters into a single list parameter. If the original parameter contains also a list, the result will be a list of lists. 

### Mandatory parameters:
- `name` Name of the parameter where the output will be saved.

### Optional parameters:
- `positions` Space separated indexes to the list-to-be-merged (starting by 0). Only the values on the specified positions will be merged. If only one position is specified, the resulting list will be a simple list and not a list of lists.
- `type` The value is converted to a specific type in the merged list. The possible types are `int` for a number and `str` for a simple string.

### Child elements:
- `<param>` With the only mandatory attribute "name" specifies the parameter name to be merged. It is expected that multiple `<param>` elements will be used.

### Example:
```
<merge name="wad_pids_all" positions="1">
   <param name="wad_contexts_managers"/>
   <param name="wad_contexts_dispatchers"/>
   <param name="wad_contexts_workers"/>
   <param name="wad_contexts_informers"/>
</merge>
```
