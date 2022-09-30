This section describes how the automatic wire / reg / logic declaration functions work in Veripy with various hacks to modify the default behavior to achieve your desired declarations. There are two ways a module declaration can be generated.

The user can have manual declarations in their code and VeriPy declares only the new ones in the generated *.sv or *.v file. This enables seamless migration of existing code to *.psv or *.pv

## ***Automated Wires Declaration (Verilog Mode)***  

`&Wires;` <br> 

* Generates wire declarations automatically by parsing the signal usage.
* User can have manual or Force wire declarations for overriding.

 
## ***Automated Regs Declaration (Verilog Mode)***  

`&Regs; ` <br>
* Generates reg declarations automatically by parsing the signal usage.
* User can have manual or Force reg declarations for overriding.

## ***Automated Logics Declaration (SystemVerilog Mode)***  
 
`&Logics; ` <br>
* All the signals will be declared as logic.
* User can have manual or Force logic declarations for overriding.

# ***Limitation on Multi-Dimensional Declarations***

VeriPy has the limitation in automatically declaring multi-dimensional wires, regs and logic. It's hard for the tool to figure out the multi dimensional usage. For the multi dimensional or packed arrays, the RTL engineer needs to specify the width and depth manually using force commands or manual declarations. By manual/force declaration, the tool ignores gathering bit definition for these signals. Veripy propagates manually declared multi dimensional arrays from submodule to top.

