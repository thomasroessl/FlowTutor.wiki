# Python support

Currently, FlowTutor creates C source code and uses GCC to compile an executable, which can then be debugged using GDB.

In the future it is desirable, to also be able to make programs using other programming languages.

The following steps are necessary, to implement Python support:

- Currently, the flowchart nodes apply to C syntax and features. There are two ways to reconcile this with Python syntax:
    - Add different classes to the program, that correspond to Python constructs, which get displayed if FlowTutor is in "Python mode".
    - Adapt the application, so that the nodes are user configurable. This would be an extension to the template system, which is already implemented, for simple custom nodes.
    There would be template files for all constructs (assignments, declarations, conditionals, loops, etc.). Adding support for Python would only be a matter of adding corresponding template files.
    This alternative would also make it easier to add support for more programming languages in the future.
- The debugger in FlowTutor uses GDB and its machine interface. There are multiple options to enable debugging for Python programs:
    - Installing Python debugging extensions for GDB.
    - Implementing a custom debugging session class that uses PDB (Python debugger). Since its inputs and outputs differ from GDB it is necessary to implement a custom interface to it.
    - Decoupling debugging for the actual generated source code. This would make the application more extensible in the future, but would be a considerable amount of effort because there would need to be a language-independent execution environment in place, that supports the output of the nodes. Furthermore, custom code snippets would be hard to deal with.