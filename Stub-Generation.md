VeriPy can generate stub modules that can be generated from *.psv / *.pv or *.sv / *.v. There are two ways to generate stubs.

**Command line option** 
* Generate from *.pv or *.psv
* Generate from *.v or *.sv
* Output will have just ports and drive those outputs with 0 or Z or known values.

**Stub with actual code**
* Generate from *.pv or *.psv
* Generate from *.v or *.sv

# Stubs from *.pv or *.psv

**`&StubOut   <port_name>   <value>;`**
* Override the default 0 with a known value.

**`&GenDrive0;`**
* Generates stub with all the outputs are driven 0s. 
* Use &StubOut command to drive non-zero values.

**`GenDriveZ;`**
* Generates stub with all the outputs are driven Z. 

**`&GenDrive0andZ;`**
* Generates stub with drive either 0 or Z with `ifdef switches

# Stubs from *. v or *.sv

**`//&StubOut   <port_name>   <value>;`**
* Override the default 0 with a known value.

**`//&GenDrive0;`**
* Generates stub with all the outputs are driven 0s. 
* Use &StubOut command to drive non-zero values.

**`//GenDriveZ;`**
* Generates stub with all the outputs are driven Z. 

**`//&GenDrive0andZ;`**
* Generates stub with drive either 0 or Z with `ifdef switches

# Command Line Stub Generation
We can generated stubs from *.psv or *.pv or *.sv or *.v using the command line option –stub generates stubs.

**`-output  <stubout_file>`**
* It terminates the file when it finds &GenDrive*; commands
* Generates from *.v / *.sv / *.pv / *.psv

**Run Command:**
`python veripy.py  <input_file> -stub  -output  <output_file>`

# Sample stub generation commands
`cd   veripy/demo/stubs `

`buck   build   //infra_asic_fpga/common/tools/veripy:veripy`

<br>


# Stub Template with RTL Code

<img width="600" alt="stub_with_code" src="https://user-images.githubusercontent.com/18280417/193478524-c4ad2036-a1ad-4209-826a-837ffcc8e8f1.png">

<br>

# Stub Template without RTL Code
<img width="600" alt="stub_wo_code" src="https://user-images.githubusercontent.com/18280417/193478521-847b3cca-db7a-4196-aa8f-5340c40b1563.png">


## Stub generation from *.sv or *.v
`veripy.py pyramid_gen_drive0andz.v --stub --format verilog --output pyramid_gen_stub0andz_stub.v`

`veripy.py pyramid_gen_drive0.v --stub --format verilog --output pyramid_gen_stub0_stub.v`

`veripy.py pyramid_gen_drivez.v --stub --format verilog --output pyramid_gen_stubz_stub.v`

<br>

## Stub generation from *.pv or *.psv
`veripy.py pyramid_gen_drive0andz.pv --include ./libs/  --format verilog --stub --output pyramid_gen_drive0andz_stub.v`

`veripy.py pyramid_gen_drive0.pv --include ./libs/  --format verilog --stub --output pyramid_gen_drive0_stub.v`

`veripy.py pyramid_gen_drivez.pv --include ./libs/  --format verilog --stub --output pyramid_gen_drivez_stub.v`

<br>

## Drive0 or DriveZ generation in *.pv or *.psv
`veripy.py pyramid_gen_drive0andz.pv --include ./libs/  --format verilog --output pyramid_gen_drive0andz_ifdef.v`

`veripy.py pyramid_gen_drive0.pv --include ./libs/  --format verilog --output pyramid_gen_drive0_ifdef.v`

`veripy.py pyramid_gen_drivez.pv --include ./libs/  --format verilog --output pyramid_gen_drivez_ifdef.v`


