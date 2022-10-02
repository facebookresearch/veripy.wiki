We have few commands that are useful to disable several VeriPy function dynamically in a *.psv. These commands are useful to bypass VeriPy for any issues in the tool or if the RTL owner wants to avoid parsed by VeriPy.

<br>

**`&BeginSkipifdef;` **

**`&EndSkipifdef;`**
* Skips Verilog ifdef parsing. 
* Useful in expanding multiple instantiation configurations with `ifdef. 

<br>

**`&BeginSkip;` **

**`&EndSkip;`**
* Skips Code Generation and Verilog Parsing.

<br>

**`&ParserOff;`**

**`&ParserOn;`**
* Skips only Verilog Parsing.

<br>

**`&Depend <external_target>;`**
* User can embed external target as a dependency in *.psv / *.pv.
* This will be added as a buck/make dependency in the generated TARGETS/makefile.inc file.


