This section describes how the automatic module declaration function works in Veripy with various hacks to modify the default behavior to achieve your desired IO declarations.

There are two ways a module declaration can be generated.


## ***Automated IO Declaration*** 

`&Module;` 

* Generates module declaration automatically
 

## ***Spec Flow Based IO Declaration*** 

`&ModuleDef; ` 

* Generates module declaration from the Spec Flow
* Checks with the module specification and reports error for missing port or any additional port generated
* This avoids compile errors at higher level blocks due to missing ports or new ports.

## ***Module IO Generation with Parameters*** 
 
`&Module(<PARAMS>);` 
* <PARAMS> option allows user to add parameters as part of module definition.
* Supports multi-line param declaration in the &Module.

**Example:** 

`&Module(parameter MATRIX_SIZE=16, N_BITS=8, OVERFLOW_BITS=3);`

**Output:** 

`module cannon_array # ( ` 
  `parameter MATRIX_SIZE = 16,` 
            `N_BITS = 8,` 
            `OVERFLOW_BITS = 3` 
`) (` 












