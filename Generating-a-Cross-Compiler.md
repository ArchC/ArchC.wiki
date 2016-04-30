ArchC can describe a bunch of Instruction-Set Architecture (ISA). If the model describes an ISA known by GCC (like ARM, MIPS, PowerPC and SPARC), then you can generate a GCC cross-compilers in normal ways, linking the ArchC Syscall in the end of the process. But if the ArchC models describe an unknown ISA, you must use the ArchC Compiler Generator (ACCGen), not covered here. 

In this tutorial, we'll use the  [[ CrossTool-NG tools | http://crosstool-ng.org/ ]] to generate a cross-compiler for the MIPS models, which is an ISA known by the GCC.

* Clone the CrossTool-NG project using the version 1.22, compile and install it. 

```bash
git clone --branch crosstool-ng-1.22.0 git@github.com:crosstool-ng/crosstool-ng
cd crosstool-ng
./configure --prefix=${CROSSTOOL_PREFIX_DIR}
``` 