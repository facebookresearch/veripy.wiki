VeriPy has many command-line options to load different input files and modify the default behavior.

      veripy.py   filename.p(s)v

                  --include <inc_dir> ...

                  --package <sv_package_file> ...

                  --output <output_file_name> 

                  --destination <destination_dir>

                  --format [verilog|systemverilog]

                  --interface_spec <interface_spec_file> ...

                  --interface_def <interface_def_file> ... 

                  --module_def <module_def_file>  ...

                  --file <file_name>  ...

                  --list <file list to look for>  ...

                  --verilog_include_files <include_file>  ...  
                
                  --hash_define_files <define_file>  ...

                  --hash_define_vars <define_var[=define_value]>  ...

                  --python  <python_script>  ... 

                  --parser_off             

                  --generate_disable

                  --remove_code

                  --sort_ports

                  --ungroup_ports
  
                  --dependency_list

                  --disable_auto_package

                  --stub

                  --gen_filelist

                  --debug

## Description of different command-line options

**`--include <inc_dir> …`**
* Optional include directory to search for 
* Sub-modules
* Include / Package files
* SPEC files
* You can add multiple directories with this option
* It picks the file from first occurring in the search.


**`--package <sv_package_file>  …`**
* Option to load SystemVerilog package file from command line.
* Loads the same set of package files for the sub-module instantiation.

**`--verilog_include_files <include_file_name>  …`**
* Option to load a Verilog define or parameter file.
* Searches the <include_file_name> from the search dirs or in the file lists.
* User can load one or more one `include files with this option.


**`--output <output_file_name>`**
* By default the output file will be <module_name>.v/sv
* User can override the name with this option


**`--destination  <destination_dir>`**
* By default, the output file is generated in the local directory.
* Use this option to generate the output file in a different directory.

**`--format [verilog|systemverilog]`**
* By default, the format is System Verilog.
* Use this option to turn on verilog mode.

**`--interface_spec <interface_spec_file>  …`**
* Interface spec definition has details of the ports for a particular interface
* This is not a System Verilog Interface.

**`--interface_def <interface_def_file>  …`**
* Interface definition has the list of interface instances.
* User can add more than one file with this option.

**`--module_spec <module_spec_file> …`**
* Module spec file has the list of interfaces in a module declaration.
* Before generating RTL, VeriPy checks the generated IO list with the spec IO list
* Errors out if there is a new port popping at the top or a port is missing.

**`--file <file_name>  …`**
* Option to add file names for VeriPy to search for sub-mods, spec files etc..
* User can add one or more files with this option.

**`--list  <file_list>  …`**
* Option to add file lists for VeriPy to search for sub-mods, spec files etc..
* User can add one or more file lists with this option.

**`--hash_define_files <define_file_name>  …`**
* Option to load a #defile file for pre-processing.
* Searches the <define_file_name> from the search dirs or in the file lists.
* User can load one or more #define files with this option.

**`--hash_define_vars  <define_var[=define_value]>  …`**
* Option to load pre-processor macros through command line.
* User can pass in one or more macros with this option.

--python  <python_script>  … 
* Option to load one or more python scripts file that can be used for code generation.

**`-parser_off`**
* With this option, parser can be turned off and tool can be used for code generation for Test bench etc.

**`--generate_disable`**
* By default, all the generate blocks are expanded and parsed.
* With this option, the tool skips parsing generate blocks.

**`--remove_code `**
* Option to remove the commented code after pre-processor.
* Otherwise all the code that is not enabled by #ifdef will be commented out

**`--sort_ports`**
* By default, the generated ports are not sorted
* This option enables generating sorted port list.

**`--ungroup_ports`**
* By default, the ports are grouped by direction
* This option enables not to group the ports list per direction. This option can be used in combination with –sort_ports

**`--dependency_list `**
* Used for VeriPy build flow to generate all the dependency file list.

**`--disable_auto_package`**
* By default, VeriPy loads package when it brings a sub module port to top which uses typedef.
* This option disables auto loading of packages at top level.

**`--stub`**
* Option to generate stubs from *.psv/*.pv/*.sv/*.v

**`--gen_filelist`**
* Generates filelist for the current top module. 
* It gathers filelist as it builds bottom-up.

**`--debug `**
* Debug option to generate the dump of how the tool parses and understands the code.
* It also dumps all the System Verilog packaged data and final wire/reg/logic/ports information.
* Debug dump will be in <module_name>.p(s)v.debug
* Useful for script debugging





