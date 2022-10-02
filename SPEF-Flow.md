VeriPy supports SPEC flow that enables RTL owner to define custom interfaces specification and definition. These interfaces can be used in a module definition to populate module input/output ports. VeriPy errors out if new ports pop up at top level that is not part of the module spec. This reduces build breaks due to unnecessary ports pop up from lower level blocks. With SPEC Flow, we can easily build the skeleton of a project and quickly enable bottom-up build flow.

There are 3 types of files needed for the SPEC Flow.
* Interface Specification File(s): details of the input and output ports with necessary arguments
* Interface Definition File(s): has the instance(s) of interface spec with interface name and arguments
* Module Definition File(s): has the list of interfaces that is part of the module to generate all the input and output ports


# Interface Specification Format
<img width="500" alt="spec_flow_interface_spec" src="https://user-images.githubusercontent.com/18280417/193467250-5ef9ff07-8bb5-47bc-9291-229a076c9714.png">

<br>
The following are the standard keywords in a spec format. 

* PREFIX 
* SUFFIX 
* INTERFACE_NAME_LC 
* INTERFACE_NAME_UC 

<br> 

The following is a spec example for a DVS (data-valid-stall) bus.

<img width="450" alt="spec_flow_if_spec" src="https://user-images.githubusercontent.com/18280417/193437769-e855d0db-46be-4a16-a241-b1ff48c99e99.png"> 

<br>

# Interface Definition Format
<img width="700" alt="spec_flow_interface_def" src="https://user-images.githubusercontent.com/18280417/193466675-e8ed4bee-b70d-4dda-91ca-5c15922e2366.png">

<br> 

The following example shows how a new interface is instanced using positional arguments passing. In this mode, the user need to pass the arguments in the order the arguments are specified in the interface specification.

<img width="200" alt="spec_flow_if_def_call" src="https://user-images.githubusercontent.com/18280417/193437768-c8e80f5c-37a6-44d7-8cb1-7eee7699c7fa.png"> 

<br> 

In the above example, 

* DVS is the interface spec. The flow looks for interface spec for DVS in all the interface.spec files.

* PREFIX or SUFFIX in the spec is replaced with the list as specified in PREFIX_ITER or SUFFIX_ITER in the module definition 

* INTERFACE_NAME_LC is replaced with lower case of sch2fil

* PACKAGE is an argument and will be replaced with [31:0]

<br>

The following example shows how a new interface is instanced using name based arguments passing. In this method, each argument value is passed with ARG_NAME and VALUE concatenated with =.

<img width="250" alt="spec_flow_mod_def_call" src="https://user-images.githubusercontent.com/18280417/193437771-3406a0f8-3b5f-41db-aa45-7aa8c16caee4.png">

In the above example for name based arguments, the flow splits each argument with = and replaces the LHS with RHS values in the DVS spec.

# Module Definition Format

<img width="500" alt="spec_flow_module_def" src="https://user-images.githubusercontent.com/18280417/193441412-9157eb9b-bbec-4c46-b6b1-a761c009cc83.png">

<br>

The follow is a module definition example in YAML format. "fil_eng" is the module name. When a user uses &ModuleDef in a *.psv file, the flow looks for the respective module definition in all the module definition files.

<img width="377" alt="spec_flow_module_def_example" src="https://user-images.githubusercontent.com/18280417/193468168-2a9bab30-3f57-4d6d-8d66-5b0a1c265462.png">

There are three components in a module definition.

**PARAM:**
* All the parameters that needs to be part of the module declaration should be listed.
* If a module does not need parameter, the user needs leave this section empty.

**IN:**
* List all the interfaces that port direction need not be reversed from the specification
* If there is no interface definition found for an item listed in this section, the flow declares it as a standalone wire or logic.
* prefix_iter or suffix_iter can be used to repeat the same interface multiple times with different prefixes or suffixes.

**OUT:**
* List all the interfaces that port directions need to be reversed.
* If there is no interface definition found for an item listed in this section, the flow declares it as a standalone wire or logic.
* prefix_iter or suffix_iter can be used to repeat the same interface multiple times with different prefixes or suffixes.

<br>

# An example for SPEC Flow

<img width="666" alt="spec_interfaces_spec" src="https://user-images.githubusercontent.com/18280417/193441923-0cd60662-1027-4c20-8af4-cfe23ad63900.png">

In the above example for an interface specification, there are two buses DVS and BLOCK_CSR. Each interface specification has three sections.

**ARGS:**
* List of arguments that is part of this bus specification
* It can be optional. If there is no arguments for a particular spec, this section can be empty.

**INPUTS:**
* This list contains all the input ports for a bus.
* This port direction will be declared in the module if this interface is used in the **IN** section of module definition.
* If an interfaces is listed as **OUT** in a module definition, all these input ports will be reversed as an output ports.

**OUTPUTS:**
* This list contains all the output ports for a bus.
* This port direction will be declared in the module if this interface is used in the **IN** section of module definition.
* If an interfaces is listed as **OUT** in a module definition, all these output ports will be reversed as an input ports.

<br>

<img width="314" alt="spec_interfaces_def" src="https://user-images.githubusercontent.com/18280417/193441955-d2bfb42f-7d35-4d6a-bffc-89e83b986444.png">

The above is an example for a interface definition file in YAML format. It has all the interfaces that are referring the interface type from the specification. The arguments can be passed either position based or name based.

<br>

<img width="377" alt="spec_flow_module_def_example" src="https://user-images.githubusercontent.com/18280417/193468176-23d7f40c-f68b-4302-945d-57267c1e93ee.png">

The above is an example for a module definition file. A module definition file can have one or more modules. For each item in either **IN** or **OUT** section, the flow looks for this interface in the interface definition. If it does not find, it declares as a standalone wire or logic based on verilog or system verilog mode. When it finds  the respective interface in the interface definition file, then it gets the interface type (for example DVS) and looks for the interface/bus specification to gather input and output ports.

<br>

<img width="199" alt="spec_module_psv" src="https://user-images.githubusercontent.com/18280417/193441974-d324f62a-768c-4e0e-8302-8ec45a741f09.png">

In a *.psv or *.pv file, the user can simply call **&ModuleDef** and the flow will look for the module definition from the file name. In this example, "fil_eng" is the module name from the file name fil_eng.psv. Then it looks for this module in the module definition files.

<br>

<img width="500" alt="spec_generated_sv" src="https://user-images.githubusercontent.com/18280417/193462908-aa0e8b99-9168-47ad-befa-d912a019d67b.png">

The above example is the auto generated module using the SPEC flow. The flow errors out if any new signal from the sub-module hierarchy pops up as an input or output port at this module top. This reduces build or simulation breaks at the module or upper level hierarchies. The RTL owner needs to fix those issues before checking in the code.

<br>

Overall, SPEC flow enables building quickly the skeleton of the Chip or IP at the beginning of a project. This also drastically reduces build breaks. 
<br>

**NOTE:**
It is not recommended to use the SPEC flow for every module in a project. It's better to use SPEC flow at a higher level hierarchies to reduce overhead.


