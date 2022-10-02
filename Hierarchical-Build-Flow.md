VeriPy Hierarchical Build Flow is a MAKE based flow. User needs to mention the TOP MODULE name in the local makefile. The build flow goes through the hierarchy from top to all the way to leaf modules and populates the complete hierarchy and dependency files for every *.psv or *.pv. Then it auto generates 
* makefile.inc
* TARGETS for Buck Build Flow

We can link different sub-folders and setup a bottom-up build for the whole Chip or IP.

