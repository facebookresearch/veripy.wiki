# **Introduction**
Veripy is a python based Verilog/Systemverilog automation tool. It helps RTL design engineer to automate the following mundane tasks.

* Module declaration
* wire/reg/logic declaration
* Pre-processor
* Embedded Python (Pre/Post RTL generation)
* Async/Sync reset code generation for sequential blocks
* Top Integration and Sub-Module Instantiations, Spec system for Module & Interfaces
* Memory Wrapper Generation
* Various Code Generation Plugins

# **Input Format**

VeriPy input file *.psv or *.pv can be a mix of

* Verilog/System Verilog <br>
* Embedded python scripts <br>
* Various VeriPy calls.

# **Basic Operation**
* Gather all the assigned signals and input conditions with bit definitions.
* If an assigned logic/reg/wire is not used locally, then it becomes an output port.
* If an input condition that is not locally generated, then it becomes an input port.
* All other will be declared locally as reg/wire/logic.
* User can embed Force commands to changed the default behavior.

# **VeriPy Framework**
<img width="1212" alt="Veripy_Framework" src="https://user-images.githubusercontent.com/18280417/193168929-51c0a10e-61a6-4937-8f98-b5cffce19176.png">

VeriPy performs following steps to generate a final Verilog or System Verilog file.

## **Step: 1**
* C-like Pre-processor that supports #define / #include / #ifdef / #ifndef / #elsif / #else. 
* Embedded python for code generation
* Different Plugins for code generation

## **Step: 2**
* Parse Verilog / System Verilog code.
* Gather bit definition for all the assignments or input condition variables.
* Bit definition should be used somewhere in the code for the script to grab it.
* Bit-definition can also be sparse across the code.
* Parse the submodules to gather ports and parameters. 
* Checks basic Lint

## **Step: 3**
* Checks all the gathered assigned variables and variables used in input conditions.
* Auto declares module/wire/reg/logic.
* Auto Instantiates sub-modules.
* Generates reset logic for sequential blocks.
* Executes embedded post python script.
* Generates final Verilog / System Verilog file




