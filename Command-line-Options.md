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
