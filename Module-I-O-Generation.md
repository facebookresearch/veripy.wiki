This section describes how the automatic module declaration function works in Veripy with various hacks to modify the default behavior to achieve your desired IO declarations.

There are two ways a module declaration can be generated.


# ***Automated Module Declaration*** 

**`&Module;`**

* Generates module declaration automatically
 

# ***Spec Flow Based Module Declaration*** 

**`&ModuleDef; `**

* Generates module declaration from the Spec Flow
* Checks with the module specification and reports error for missing port or any additional port generated
* This avoids compile errors at higher level blocks due to missing ports or new ports.

# ***Module Declaration with Params*** 
 
**`&Module(<PARAMS>);`**
* <PARAMS> option allows user to add parameters as part of module definition.
* Supports multi-line param declaration in the &Module.

**Example:** 

**`&Module(parameter MATRIX_SIZE=16, N_BITS=8, OVERFLOW_BITS=3);`**

**Output:** 

`module cannon_array # ( ` <br>
  `parameter MATRIX_SIZE = 16,` <br>
            `N_BITS = 8,` <br>
            `OVERFLOW_BITS = 3` <br>
`) (`  <br> <br>


# ***Incremental IO Generation***  
VeriPy is capable of generating input and output ports incrementally when there are manually declared ports in the input *.psv or *.pv file.

**`&Ports;`**
* Generates ports incrementally in module with the manual module declaration.
* It declares ports incrementally.

**Example:**  
` module pe #(parameter N_BITS=8, OVERFLOW_BITS=3)` <br>
  `(` <br>
     `&Ports;` <br>
     `input [N_BITS-1:0] in0,` <br>
     `output logic [N_BITS-1:0] out0,` <br>
     `output logic [2*N_BITS+OVERFLOW_BITS-1:0] mac` <br>
   `);` <br> <br>

 