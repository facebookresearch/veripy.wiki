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
