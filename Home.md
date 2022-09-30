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

VeriPy framework has the following steps to generate a final Verilog or System Verilog file.

**Step: 1**
* C-like Pre-processor that supports #define / #include / #ifdef / #ifndef / #elsif / #else. 
* Embedded python for code generation
* Different Plugins for code generation

**Step: 2**
* Parse Verilog / System Verilog code.
* Gather bit definition for all the assignments or input condition variables.
* Bit definition should be used somewhere in the code for the script to grab it.
* Bit-definition can also be sparse across the code.
* Parse the submodules to gather ports and parameters. 
* Checks basic Lint

**Step: 3**
* Checks all the gathered assigned variables and variables used in input conditions.
* Auto declares module/wire/reg/logic.
* Auto Instantiates sub-modules.
* Generates reset logic for sequential blocks.
* Executes embedded post python script.
* Generates final Verilog / System Verilog file

# **Why we need automation?**
In general, RTL designer spends more than 30% time on mundane tasks like declarations and integration of submodules. Automations like this reduces resource needs for Integration and reduces manual errors during declaration and integration that that reduces debug time.

in the following example, during the debug RTL owner identifies a need for generating a signal cond_a from a deep sub-block on the left side and use it on the right side module under different hierarchy. When we use automation, the RTL engineer simply needs to add an assign statement to generate the signal on the left side module and use that signal on the right side module. When we build RTL using the bottom-up build flow, the signal cond_a automatically populated on the left side hierarchies as an output. The same signal is populated as an input on the right hierarchies. At the top level module, these connections are automatically made.

<img width="1070" alt="why_automation" src="https://user-images.githubusercontent.com/18280417/193172098-cfc87192-a48f-4350-9515-89ce39bab312.png">

# **Templates & Examples**

**A System Verilog Input File Template**

<img width="350" alt="Example_PSV" src="https://user-images.githubusercontent.com/18280417/193186501-74269fe3-f4c9-40aa-91a3-2ce0d5000b78.png">
 <br> 
 <br>

**A System Verilog Input File Template**

<img width="350" alt="Example_PV" src="https://user-images.githubusercontent.com/18280417/193186511-20a5264e-c658-4160-8f1f-e4d626f003b5.png">
 <br> 
 <br>

**An Example System Verilog Input**

<img width="350" alt="Sample_PSV" src="https://user-images.githubusercontent.com/18280417/193186523-d9099349-2bfe-4987-bd31-fc7d592d7f20.png">

In the above example, an RTL owner writes only the logic with at least in one place, they have used the signal width which VeriPy will capture it for the declaration. The RTL owner does not declare IOs and Logic declarations. Instead, we have to use the VeriPy calls &Module (to generate module declaration) and &Logic for logic declarations.

 <br> 
 <br>

**A Generated System Verilog File by VeriPy**

<img width="350" alt="Sample sv" src="https://user-images.githubusercontent.com/18280417/193186530-735b9750-2023-4d01-add7-f1f32dd2b2f2.png">
  
In the generated *.sv file, the tool automatically populated the module declaration and logic declarations. It grabs the width of these signals from the logical code.

