VeriPy supports SPEC flow that enables RTL owner to define custom interfaces specification and definition. These interfaces can be used in a module definition to populate module input/output ports. VeriPy errors out if new ports pop up at top level that is not part of the module spec. This reduces build breaks due to unnecessary ports pop up from lower level blocks. With SPEC Flow, we can easily build the skeleton of a project and quickly enable bottom-up build flow.

There are 3 types of files needed for the SPEC Flow.
* Interface Specification File(s): details of the input and output ports with necessary arguments
* Interface Definition File(s): has the instance(s) of interface spec with interface name and arguements
* Module Definition File(s): has the list of interfaces that is part of the module to generate all the input and output ports


# Interface Specification Format

* YAML format
* Interface Type name
* The default port direction is IN direction
* If the interface is used as an OUT in the module def, the port direction will be reversed in the generated module.

**ARGS:** <br>
* List of arguments to be passed from interface definition file. 

**INPUTS:** <br>
* Input ports list 

**OUTPUTS:** <br>
* Output ports list

# Interface Definition Format

<img width="550" alt="spec_flow_interface_def_example" src="https://user-images.githubusercontent.com/18280417/193439774-986c62d8-1b5b-491a-ba92-87de5d80e88d.png">
 
 <br> 


<img width="600" alt="spec_flow_interface_def2" src="https://user-images.githubusercontent.com/18280417/193440817-0f33fb2c-155c-4576-9ca4-c848b9bc36c8.png">


The following is a spec example for a DVS (data-valid-stall) bus.

<img width="450" alt="spec_flow_if_spec" src="https://user-images.githubusercontent.com/18280417/193437769-e855d0db-46be-4a16-a241-b1ff48c99e99.png"> 

<br> 


The following example shows how a new interface is instanced using name based arguments passing. In this method, each argument value is passed with ARG_NAME and VALUE concatenated with =.

<img width="350" alt="spec_flow_mod_def_call" src="https://user-images.githubusercontent.com/18280417/193437771-3406a0f8-3b5f-41db-aa45-7aa8c16caee4.png">
 
<br> 
In the above example, 
* DVS is the interface spec. The flow looks for interface spec for DVS in all the interface.spec files.
* <PREFIX> in the spec is replaced with sch2fil_
* <INTERFACE_NAME_LC> is replaced with lower case of sch2fil
* <PACKAGE> is an argument and will be replaced with [31:0]
 
The following example shows how a new interface is instanced using positional arguments passing. In this mode, the user need to pass the arguments in the order the arguments are specified in the interface specification.

<img width="259" alt="spec_flow_if_def_call" src="https://user-images.githubusercontent.com/18280417/193437768-c8e80f5c-37a6-44d7-8cb1-7eee7699c7fa.png"> 
 

In the above example, 
* DVS is the interface spec. The flow looks for interface spec for DVS in all the interface.spec files.
* <PREFIX> in the spec is replaced with sch2fil_
* <INTERFACE_NAME_LC> is replaced with lower case of sch2fil
* <PACKAGE> is an argument and will be replaced with [127:0]

# Module Definition Format

<img width="500" alt="spec_flow_module_def" src="https://user-images.githubusercontent.com/18280417/193441412-9157eb9b-bbec-4c46-b6b1-a761c009cc83.png">

<br> <br>

<img width="230" alt="spec_flow_module_def_example" src="https://user-images.githubusercontent.com/18280417/193441786-16ec50b8-913e-4373-9b96-98d84d44a0b3.png">

<br> <br>

# PREFIX_ITER for multiple instances of an interface with prefixes



# SPEC Flow Example

<img width="666" alt="spec_interfaces_spec" src="https://user-images.githubusercontent.com/18280417/193441923-0cd60662-1027-4c20-8af4-cfe23ad63900.png">


<br> <br>

<img width="314" alt="spec_interfaces_def" src="https://user-images.githubusercontent.com/18280417/193441955-d2bfb42f-7d35-4d6a-bffc-89e83b986444.png">


<br> <br>

<img width="407" alt="spec_module_def" src="https://user-images.githubusercontent.com/18280417/193441964-77a4aa69-b3c9-47bf-b839-6720ba4e6019.png">


<br> <br>

<img width="199" alt="spec_module_psv" src="https://user-images.githubusercontent.com/18280417/193441974-d324f62a-768c-4e0e-8302-8ec45a741f09.png">


<br> <br>

<img width="450" alt="spec_generated_sv" src="https://user-images.githubusercontent.com/18280417/193441980-937ac44a-b979-41dc-b115-d2eb4b526c95.png">





