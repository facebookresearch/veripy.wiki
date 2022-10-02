VeriPy Hierarchical Build Flow is a MAKE based flow. User needs to mention the TOP MODULE name in the local makefile. The build flow goes through the hierarchy from top to all the way to leaf modules and populates the complete hierarchy and dependency files for every *.psv or *.pv. Then it auto generates makefile.inc that has the bottom-up build commands. We can link different sub-folders and setup a bottom-up build for the whole Chip or IP.

# Build Flow Framework
<img width="894" alt="Build_flow_framework" src="https://user-images.githubusercontent.com/18280417/193479142-e776deed-aa1a-4e74-873a-6247b1518a7b.png">

# When to run “make makefile.inc”
* Hierarchical change of a block
* Build Command change which is part of Auto Instantiation
* Path change for dependency files
* Any new or deleted dependency files (Package Files / `include files / #include files (Pre-Processor) / SPEC Files / Interface Spec Files / Interface Definition Files / Module Definition Files
