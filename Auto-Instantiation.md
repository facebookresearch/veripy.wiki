VeriPy does automatic instantiation of sub-modules for any RTL integration tasks.

* Parses submodules and load its params/defines/packages.
* Gathers all the ports and their bit definition.
* User has control on overriding the naming at the top using `&Connect` commands.
* If the submodule param/define/package is not available at the top, then it declares in numerical value.
* If the designer maintains the naming across hierarchy, then it does not require much use of `&Connect` commands.
* User has option for parameter overriding.

# ***Various Commands for Auto Instantiation*** 

`&BeginInstance     <module_name>    [<instance_name>]    [<file_name>];` <br> <br> 
`&BuildCommand   <build_commandline_option>;` <br> <br> 
`&Param   <submod_param>   <top_param/top_define/constant>;` <br> <br> 
`&Connect   <sub_port_name>   <top_port_name>;` <br> <br> 
`&Connect   <sub_port_name>   <top_port_name>[<bit_definition>];` <br> <br> 
`&Connect   <sub_port_name>   {<signal1>[<bitdef>],<signal2>,...,<signal_n>}; ` <br> <br> 
`&Connect   <sub_port_name>   <CONSTANT/PARAMETER/DEFINE>;` <br> <br> 
`&Connect   <sub_port_name>;` <br> <br> 
`&Connect   /<search_pattern>/   /<replace_pattern>/;` <br> <br> 
`&Connect   /<search_pattern>/;` <br> <br> 
`&Connect   /<search_pattern>/   <CONSTANT/PARAMETER/DEFINE>;` <br> <br> 
`&Connect   /<search_pattern>/   /<replace_pattern>/   [INPUTS|OUTPUTS];` <br> <br> 
`&Connect   /<search_pattern>/   /<replace_pattern>/   [INPUTS|OUTPUTS];` <br> <br> 
`&EndInstance;` <br> <br> 