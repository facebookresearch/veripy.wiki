VeriPy supports embedded python code in a *.psv or *.pv input files which enables configurable code generation. Embedded Python script can be executed in two different stages.
* Pre-Processor stage
* Post Processing stage

This is useful for configurable or scalable code generation. The tool captures the standard output while executing the embedded python script and appends right after the embedded python code.


# Embedded Python – Pre Processing Stage
Pre processing stage embedded python script has to be enclosed by the following constructs.
**`&PythonBegin;`** <br> 
**`&PythonEnd;`**  <br> 
* The user can access all the #defines values in the embedded script.
* If needed, we can add loading System Verilog packages or include files etc.
* User can generate Verilog or system Verilog code or generate Instantiation commands.


# Embedded Python – Post Processing Stage
Post-processing stage embedded python script has to be enclosed by the following constructs
**`&PythonPostBegin;`** <br> 
**`&PythonPostEnd;`** <br> 

* The user can access all the `#define / `define / parameter` values in the embedded script.
* Can access Interface and Module spec as well.
* At this stage, all the design related information can be accessed by the post python script.
* User can generate assertions etc.

# Accessing Macros/Parameters
### **Accessing Pre-Processor #define inside Embedded Python Code:**

**`self.get_hash_defval(“<hash_define>”)`** <br>
* The above function inside embedded python to get the numerical value of a #define.

### **Accessing Verilog define inside Embedded Python Code:**

**`self.get_tick_defval(“<tick_define_name>”)`** <br>
* The above function inside embedded python to get the numerical value of a verilog define.
* Only in Post Processing embedded python scripts.


### **Accessing Verilog Parameter inside Embedded Python Code:**

**`self.get_paramval(“<parameter_name>”)`** <br>
* The above function inside embedded python to get the numerical value of a verilog define.
* Only in Post Processing embedded python scripts.

# Command-line loading of python code
**`--python`** command-line option for loading one or more python scripts

**Example:**

**`--python <pyscr1.py> … … <pyscrN.py>`**

These scripts can have 
* Python variables
* Dictionaries 
* Functions 

These variables can be used 
* Inside an embedded python scripts.
* Pre-processor expression checks

# Embedded Python Example
**Input:** 

<img width="400" alt="Embedded_python_input" src="https://user-images.githubusercontent.com/18280417/193203664-143453b6-6523-4d3e-82cd-2435ee9dd187.png">

<br> 

**Output:** 

<img width="400" alt="Embedded_python_output" src="https://user-images.githubusercontent.com/18280417/193203679-1ebcaca4-8350-43a8-87ec-c962af12329a.png">

# Python loading through command-line
To-be-added
