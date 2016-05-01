ArchC can describe a bunch of Instruction-Set Architecture (ISA). If the model describes an ISA known by GCC (like ARM, MIPS, PowerPC and SPARC), then you can generate a GCC cross-compilers in the normal ways, linking the ArchC Syscall in the end of the process. But if the ArchC models describe an unknown ISA, you must use the ArchC Compiler Generator (ACCGen), not covered here. 

In this tutorial, we'll use the  [[ CrossTool-NG tools | http://crosstool-ng.org/ ]] to generate a cross-compiler for the MIPS models, which is an ISA known by the GCC.

* Clone the CrossTool-NG project using the version 1.20, compile and install it. 

```bash
git clone --branch crosstool-ng-1.20.0 git@github.com:crosstool-ng/crosstool-ng
cd crosstool-ng
./bootstrap && ./configure --prefix=${CROSSTOOL_DIR}
cd ..
``` 

* Generating the MIPS cross-compiler

```bash
# Creating the execution environment
mkdir -p ${CT_ENV} && cd ${CT_ENV}
# Getting the MIPS configuration [1]
wget ...  -O .config
# Cleaning the LD_LIBRARY_PATH
export LD_LIBRARY_PATH=
# Building the cross-compiler using the .config file
${CROSSTOOL_DIR}/bin/ct-ng build
# Set the cross-compiler in the PATH [2]
export PATH=$HOME/x-tools/mips-newlib-elf/bin:$PATH 
```

[1] The MIPS configuration was created by us using the ``${CROSSTOOL_DIR}/bin/ct-ng menuconfig``. To generate ARM, PowerPC and SPARC cross-compiler, click [[ here ]] for the configurations.

[2]  The cross-compiler will be installed in the ``$HOME/x-tools/mips-newlib-elf/``


* Check if the cross-compiler is working
```bash
mips-newlib-elf-gcc --version
```
