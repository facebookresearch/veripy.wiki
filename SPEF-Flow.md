VeriPy supports SPEC flow that enables RTL owner to define custom interfaces specification and definition. These interfaces can be used in a module definition to populate module input/output ports. VeriPy errors out if new ports pop up at top level that is not part of the module spec. This reduces build breaks due to unnecessary ports pop up from lower level blocks. With SPEC Flow, we can easily build the skeleton of a project and quickly enable bottom-up build flow.

# Interface Specification Format

* YAML format
* Interface Type name
* Port direction is for IN direction

**ARGS:** <br>
* List of arguments to be passed from interface definition file. 

**INPUTS:** <br>
* Input ports list 

**OUTPUTS:** <br>
* Output ports list

The following is an spec example for a DVS (data-valid-stall) bus.

<img width="598" alt="spec_flow_if_spec" src="https://user-images.githubusercontent.com/18280417/193437769-e855d0db-46be-4a16-a241-b1ff48c99e99.png"> 

 
The following is an example on how a new interface is instanced using name based arguments passing. In this method, each argument value is passed with ARG_NAME and VALUE concatenated with =.

<img width="397" alt="spec_flow_mod_def_call" src="https://user-images.githubusercontent.com/18280417/193437771-3406a0f8-3b5f-41db-aa45-7aa8c16caee4.png">
 

The following is an example on how a new interface is instanced using positional arguments passing. In this mode, the user need to pass the arguments in the order the arguments are specified in the interface specification.

<img width="259" alt="spec_flow_if_def_call" src="https://user-images.githubusercontent.com/18280417/193437768-c8e80f5c-37a6-44d7-8cb1-7eee7699c7fa.png"> 





