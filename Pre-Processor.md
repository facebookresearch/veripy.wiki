VeriPy has an in-built pre-processor similar to C language that enables configurable code generation.

* Pre-Processor macros are defined using `#define`
* They can be passed to the RTL build by following methods.
* You can embed a `#define` inside *.pv or *.psv
* You can define a `#define` through command line using –hash_define_vars option
* You can put all the #defines in an `#include` file
* `#include` file can be embedded inside the *.pv or *.psv with #include option.
* `#include` file can be passed through command line using `--hash_define_files` option
* In the generated *.v or *.sv file, these macros are commented out.
* If you have used the `#define` variables anywhere in your code, they will be replaced with the value in the *.v or *.sv

# ***Pre-Processor Macro Definition*** 
**`#define  <MACRO_NAME>   [<expression/constant>]`** 

* The tool should be able to calculate if the macro is derived by a formula. 
* Expression or Constant is optional.
* Expression can be a mix of macros and python variables
* Expression should use python operators

**Examples:**  

**`#define  HIGH_TIER`** <br> 
**`#define  NUM_DATAPATHS    4`** <br> 
**`#define  DATA_WIDTH     NUM_DATAPATHS*32`** <br> 

# ***Un-Define a Pre-Processor Macro*** 

`#undef   <MACRO_NAME>`
* Undefines a macro.
 
# \#ifdef / \#ifndef / \#elif / \#else / \#endif 
VeriPy supports various conditional macro usage in an input *.psv or *.pv to enable configurable code generation. 
 
 
**`#ifdef   <MACRO_NAME/EXPRESSION>`** <br> <br> 

**`#ifndef   <MACRO_NAME/EXPRESSION>`** <br> <br> 

**`#elif   <MACRO_NAME/EXPRESSION>`**  <br> <br> 

**`#else`** <br> <br> 

**`#endif`** <br> <br> 

