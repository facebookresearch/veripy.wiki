**`&Force `**commands are useful to override the default behavior of VeriPy. 
* Force an internal signal to be an output port.
* Force an output port to be an internal wire/reg/logic.
* If the tool generates the declaration width wrongly
* Declare multi-dimensional or packed arrays

# &Force width
**`&Force width   /<regular_expression>/   <NUMBER/PATAMETER/TICK_DEFINE>;`**
* Force the width of any port/wire/reg/logic that matches the regular expression to WIDTH. 
* The width can be a parameter or define or expression or a constant. 
* The tool will declare with bit definition as [WIDTH-1:0].

**`&Force width   <wire/reg/input/output>  <NUMBER/PATAMETER/TICK_DEFINE>;`**
* Force the width of a particular port/wire/reg/logic to WIDTH. 
* This can be a parameter or define or expression or a constant. 
* The tool will declare with bit definition as [WIDTH-1:0].

# &Force depth
**`&Force  depth   /<regular_expression>/  <CONST/PARAM/TICK_DEFINE>;`**
* Force the depth of any port/wire/reg/logic that matches the regular expression to DEPTH. 
* The width can be a parameter or define or expression or a constant. 
* The tool will declare with bit definition as [0:DEPTH-1].

**`&Force  depth   <wire/reg/input/output>  <CONST/PARAM/TICK_DEFINE>;`**
* Force the width of a particular port/wire/reg/logic to DEPTH. 
* This can be a parameter or define or expression or a constant. 
* The tool will declare with bit definition as [0:DEPTH-1].

# &Force  internal
**`&Force  internal   /<regular_expression>/;`**
* Force all the output ports that are matching the regular expression to be internal. 

**`&Force  internal   <output_port>;`**
* Force the a particular output port to be internal. 

# &Force  bind
**`&Force bind  <typedef>  <variable>;`**
* Every typedef binding has to be declared manually or using &Force command.
* Useful for binding a variable with a typedef from a package.
* User can also declare a typedef binding manually.
* By using the &Force command, all the bindings are generated in a nicely indented format.

# &Force wire/reg/logic/output/input
**`&Force  wire  [signed]   [BITDEF]   <wire_name>    [DEPTHDEF];`**

**`&Force  reg  [signed]   [BITDEF]   <reg_name>    [DEPTHDEF];`**

**`&Force  logic  [signed]   [BITDEF]   <logic_name>    [DEPTHDEF];`**

**`&Force  output  [wire|reg|logic]  [signed]  [BITDEF]  <port_name> [DEPTHDEF]; `**

**`&Force  input  [signed]  [BITDEF]  <port_name>  [DEPTHDEF];`**

