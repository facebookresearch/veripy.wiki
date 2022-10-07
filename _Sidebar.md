# Table of Contents

## [Home](https://github.com/facebookresearch/veripy/wiki)
* [Introduction](https://github.com/facebookresearch/veripy/wiki#introduction)
* [Input Format](https://github.com/facebookresearch/veripy/wiki#input-format)
* [Basic Operation](https://github.com/facebookresearch/veripy/wiki#basic-operation)
* [VeriPy Framework](https://github.com/facebookresearch/veripy/wiki#veripy-framework)
* [Why we need automation?](https://github.com/facebookresearch/veripy/wiki#why-we-need-automation)
* [Templates & Examples](https://github.com/facebookresearch/veripy/wiki#templates--examples)

## [Module I O Generation](https://github.com/facebookresearch/veripy/wiki/Module-I-O-Generation) 
* [Auto Module Declaration](https://github.com/facebookresearch/veripy/wiki/Module-I-O-Generation#automated-module-declaration)
* [Spec Flow Based Module Declaration](https://github.com/facebookresearch/veripy/wiki/Module-I-O-Generation#spec-flow-based-module-declaration)
* [Module Declaration with Params](https://github.com/facebookresearch/veripy/wiki/Module-I-O-Generation#module-declaration-with-params)
* [Incremental IO Generation](https://github.com/facebookresearch/veripy/wiki/Module-I-O-Generation#incremental-io-generation)

## [Wires \ Regs \ Logics Generation](https://github.com/facebookresearch/veripy/wiki/Wires-%5C--Regs-%5C--Logics-Generation) 
* [Auto Wires Declaration](https://github.com/facebookresearch/veripy/wiki/Wires-%5C--Regs-%5C--Logics-Generation#automated-wires-declaration-verilog-mode)
* [Auto Regs Declaration](https://github.com/facebookresearch/veripy/wiki/Wires-%5C--Regs-%5C--Logics-Generation#automated-regs-declaration-verilog-mode)
* [Auto Logics Declaration](https://github.com/facebookresearch/veripy/wiki/Wires-%5C--Regs-%5C--Logics-Generation#automated-logics-declaration-systemverilog-mode)
* [Limitation on Multi-Dimensional Declarations](https://github.com/facebookresearch/veripy/wiki/Wires-%5C--Regs-%5C--Logics-Generation#limitation-on-multi-dimensional-declarations)

## [Pre Processor](https://github.com/facebookresearch/veripy/wiki/Pre-Processor)
* [Pre-Processor Macro Definition](https://github.com/facebookresearch/veripy/wiki/Pre-Processor#pre-processor-macro-definition)
* [Un-Define a Pre-Processor Macro](https://github.com/facebookresearch/veripy/wiki/Pre-Processor#un-define-a-pre-processor-macro)
* [#ifdef / #ifndef / #elif / #else / #endif](https://github.com/facebookresearch/veripy/wiki/Pre-Processor#ifdef--ifndef--elif--else--endif)
* [Pre-Processor Examples](https://github.com/facebookresearch/veripy/wiki/Pre-Processor#pre-processor-examples)
* [Embedding #define in SystemVerilog code](https://github.com/facebookresearch/veripy/wiki/Pre-Processor#embedding-define-in-systemverilog-code)

## [Submodule Instantiation](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation)
* [Various Commands for Auto Instantiation](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#various-commands-for-auto-instantiation)
* [&BeginInstance](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#begininstance)
* [&BuildCommand](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#buildcommand)
* [&Param](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#param)
* [&Connect](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#connect)
* [&EndInstance;](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#endinstance)
* [Example](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#example)
* [Build Command](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#build-command)
* [Manual Instantiations](https://github.com/facebookresearch/veripy/wiki/Sub-Module-Instantiation#manual-instantiations)

## [Embedded Python](https://github.com/facebookresearch/veripy/wiki/Embedded-Python)
* [Embedded Python – Pre Processing Stage](https://github.com/facebookresearch/veripy/wiki/Embedded-Python#embedded-python--pre-processing-stage)
* [Embedded Python – Post Processing Stage](https://github.com/facebookresearch/veripy/wiki/Embedded-Python#embedded-python--post-processing-stage)
* [Accessing Macros/Parameters](https://github.com/facebookresearch/veripy/wiki/Embedded-Python#accessing-macrosparameters)
* [Command-line loading of python code](https://github.com/facebookresearch/veripy/wiki/Embedded-Python#command-line-loading-of-python-code)
* [Embedded Python Example](https://github.com/facebookresearch/veripy/wiki/Embedded-Python#embedded-python-example)

## [Force Commands](https://github.com/facebookresearch/veripy/wiki/Force-Commands)
* [&Force width](https://github.com/facebookresearch/veripy/wiki/Force-Commands#force-width)
* [&Force depth](https://github.com/facebookresearch/veripy/wiki/Force-Commands#force-depth)
* [&Force internal](https://github.com/facebookresearch/veripy/wiki/Force-Commands#force--internal)
* [&Force bind](https://github.com/facebookresearch/veripy/wiki/Force-Commands#force--bind)
* [&Force wire/reg/logic/output/input](https://github.com/facebookresearch/veripy/wiki/Force-Commands#force-wirereglogicoutputinput)

## [Reset Code Generation](https://github.com/facebookresearch/veripy/wiki/Reset-Code-Generation)
* [Handling Design with Multiple Clocks/Resets](https://github.com/facebookresearch/veripy/wiki/Auto-Reset-Code-Generation#handling-design-with-multiple-clocksresets)
* [&Clock](https://github.com/facebookresearch/veripy/wiki/Auto-Reset-Code-Generation#clock)
* [&AsyncReset](https://github.com/facebookresearch/veripy/wiki/Auto-Reset-Code-Generation#asyncreset)
* [&SyncReset](https://github.com/facebookresearch/veripy/wiki/Auto-Reset-Code-Generation#syncreset)
* [Async Reset Example](https://github.com/facebookresearch/veripy/wiki/Auto-Reset-Code-Generation#async-reset-example)
* [Sync Reset Example](https://github.com/facebookresearch/veripy/wiki/Auto-Reset-Code-Generation#sync-reset-example)

## [SPEF Flow](https://github.com/facebookresearch/veripy/wiki/SPEF-Flow)
* [Interface Specification Format](https://github.com/facebookresearch/veripy/wiki/SPEF-Flow#interface-specification-format)
* [Interface Definition Format](https://github.com/facebookresearch/veripy/wiki/SPEF-Flow#interface-definition-format)
* [Module Definition Format](https://github.com/facebookresearch/veripy/wiki/SPEF-Flow#module-definition-format)
* [An example for SPEC Flow](https://github.com/facebookresearch/veripy/wiki/SPEF-Flow#an-example-for-spec-flow)

## [Stub Generation](https://github.com/facebookresearch/veripy/wiki/Stub-Generation)
* [Stubs from *.pv or *.psv](https://github.com/facebookresearch/veripy/wiki/Stub-Generation#stubs-from-pv-or-psv)
* [Stubs from *. v or *.sv](https://github.com/facebookresearch/veripy/wiki/Stub-Generation#stubs-from--v-or-sv)
* [Command Line Stub Generation](https://github.com/facebookresearch/veripy/wiki/Stub-Generation#command-line-stub-generation)
* [Sample stub generation commands](https://github.com/facebookresearch/veripy/wiki/Stub-Generation#sample-stub-generation-commands)

## [Plugins](https://github.com/facebookresearch/veripy/wiki/Plugins)
* [&pipe](https://github.com/facebookresearch/veripy/wiki/Plugins#pipe)
* [&fsm](https://github.com/facebookresearch/veripy/wiki/Plugins#fsm)
* [&Pkg2Assign](https://github.com/facebookresearch/veripy/wiki/Plugins#pkg2assign)
* [&Assign2Pkg](https://github.com/facebookresearch/veripy/wiki/Plugins#assign2pkg)
* [&fb_enflop](https://github.com/facebookresearch/veripy/wiki/Plugins#fb_enflop)
* [&fb_enflop_rst(clk, rst, rstval, en, d, q);](https://github.com/facebookresearch/veripy/wiki/Plugins#fb_enflop_rstclk-rst-rstval-en-d-q)
* [&fb_enflop_rs(clk, rst, en, d, q);](https://github.com/facebookresearch/veripy/wiki/Plugins#fb_enflop_rsclk-rst-en-d-q)

## [Memory Wrapper Generation](https://github.com/facebookresearch/veripy/wiki/Memory-Wrapper-Generation)

## [Generate Blocks](https://github.com/facebookresearch/veripy/wiki/Generate-Blocks)

## [Misc. Commands](https://github.com/facebookresearch/veripy/wiki/Misc.-Commands)

## [Supported Unsupported Constructs](https://github.com/facebookresearch/veripy/wiki/Supported---Unsupported-Constructs)

## [Command line Options](https://github.com/facebookresearch/veripy/wiki/Command-line-Options)

## [Getting Started](https://github.com/facebookresearch/veripy/wiki/Getting-Started)

# [Hierarchical Build Flow](https://github.com/facebookresearch/veripy/wiki/Hierarchical-Build-Flow)
* [Build Flow Framework](https://github.com/facebookresearch/veripy/wiki/Hierarchical-Build-Flow#build-flow-framework)
* [When to run “make makefile.inc”](https://github.com/facebookresearch/veripy/wiki/Hierarchical-Build-Flow#when-to-run-make-makefileinc)

