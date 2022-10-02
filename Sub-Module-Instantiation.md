VeriPy does automatic instantiation of sub-modules for any RTL integration tasks.

* Parses submodules and load its params/defines/packages.
* Gathers all the ports and their bit definition.
* User has control on overriding the naming at the top using `&Connect` commands.
* If the submodule param/define/package is not available at the top, then it declares in numerical value.
* If the designer maintains the naming across hierarchy, then it does not require much use of `&Connect` commands.
* User has option for parameter overriding.

# ***Various Commands for Auto Instantiation*** 

**`&BeginInstance     <module_name>    [<instance_name>]    [<file_name>];` <br> <br> **
**`&BuildCommand   <build_commandline_option>;` <br> <br> **
**`&Param   <submod_param>   <top_param/top_define/constant>;` <br> <br> **
**`&Connect   <sub_port_name>   <top_port_name>;` <br> <br> **
**`&Connect   <sub_port_name>   <top_port_name>[<bit_definition>];` <br> <br> **
**`&Connect   <sub_port_name>   {<signal1>[<bitdef>],<signal2>,...,<signal_n>}; ` <br> <br> **
**`&Connect   <sub_port_name>   <CONSTANT/PARAMETER/DEFINE>;` <br> <br> **
**`&Connect   <sub_port_name>;` <br> <br> **
**`&Connect   /<search_pattern>/   /<replace_pattern>/;` <br> <br> **
**`&Connect   /<search_pattern>/;` <br> <br> **
**`&Connect   /<search_pattern>/   <CONSTANT/PARAMETER/DEFINE>;` <br> <br> **
**`&Connect   /<search_pattern>/   /<replace_pattern>/   [INPUTS|OUTPUTS];` <br> <br> **
**`&Connect   /<search_pattern>/   /<replace_pattern>/   [INPUTS|OUTPUTS];` <br> <br> **
**`&EndInstance;` <br> <br> **

# &BeginInstance
**`&BeginInstance   <module_name>  [<instance_name>]  [<file_name>]; `**
* <module_name> Module name to be instatiated.
* [<instance_name>]  Option to override the default instance name.
* [<file_name>]  Optional file name if the filename does not match module_name or multi-module file.

# &BuildCommand
**`&BuildCommand  <build_commandline_options>; `**
* Option to pass the additional build command line to be added in the build flow.

# &Param
**`&Param  <submod_param>  <top_param/top_define/constant>;`**
* Parameter overriding from top module. 
* It can be with another parameter/define/constant at the top. 
* With param overriding, it uses the top parameter/define in the bit definition of top level wire declaration.

# &Connect
**`&Connect   <sub_port_name>   <top_port_name>;`**
* Direct mapping of a sub module port to a new wire name at the top.
* When it brings submodule port and bitdef, it checks bitdef present at the top.

**`&Connect   <sub_port_name>   <top_port_name>[<bitdef>];`**
* Direct Mapping with top_name with bit definition. 
* In this case, the tool uses the bit definition from the top name.


**`&Connect  <sub_port_name>   {<signal1>[bitdef],<signal2,..,<signal_n>}; `**
* Top level connections can be a concatenation of several signals. 
* ***No space allowed between the signals with in the curly braces.***

**`&Connect   <sub_port_name>    <CONSTANT|PARAMETER|DEFINE>;`**
* Connect a submodule port to a CONSTANT or parameter or define.

**`&Connect   <sub_port_name>;`**
* Keeps a sub module port unconnected.

**`&Connect   /<search_pattern>/   /<replace_pattern>/   [INPUTS|OUTPUTS];`**
* Search and replace the matched sub module ports. 
* Optional [INPUT|OUTPUT] to apply the renaming only on either input or output ports.

**`&Connect    /<search_pattern>/   “”   [INPUTS|OUTPUTS];`**
* The matched sub module ports will be left unconnected at the top. 
* “” – Nedded in place for replacement value when you use filter option.
* Optional [INPUT|OUTPUT] to apply only on either input or output ports.
 

# &EndInstance;
**`&EndInstance; `**
* Needed to close an auto instantiation commands.

# Example

<img width="250" alt="Auto_Instantiation" src="https://user-images.githubusercontent.com/18280417/193199524-46dff2e5-aaee-4ca6-82a7-9c3d2908edb1.png">

# Build Command
User can embed a build command arguments for a particular sub-module along with the instantiation commands. This command is useful for the hierarchical build flow.

<img width="350" alt="build_command" src="https://user-images.githubusercontent.com/18280417/193199925-126ff4d6-9429-463a-8a5e-aff364d25e90.png"> 
<br> 
<br> 

In the above example, "–hash_define_vars MATRIX_SIZE=16" will be passed to build the sub-module.


# Manual Instantiations
VeriPy supports manual instances in the input *.pv or *.psv.
* It searches the module in the search paths.
* If the file is not found, then it skips parsing the instance.
* It parses the manual instance connections and param overriding.
* Auto declares those top level connections in the manual instances.
* If the top connection has the bit definition, it uses that bit definition for declaration.
* If the top connection does not have bit definition, it bring the bit definition from the sub module.



