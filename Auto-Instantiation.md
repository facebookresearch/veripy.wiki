VeriPy does automatic instantiation of sub-modules for any RTL integration tasks.

* Parses submodules and load its params/defines/packages.
* Gathers all the ports and their bit definition.
* User has control on overriding the naming at the top using `&Connect` commands.
* If the submodule param/define/package is not available at the top, then it declares in numerical value.
* If the designer maintains the naming across hierarchy, then it does not require much use of `&Connect` commands.
* User has option for parameter overriding.
