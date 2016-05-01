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
export LD_LIBRARY_PATH=
# Getting the MIPS config
wget ...  -O .config
# Check the tuple of the .config file
${CROSSTOOL_DIR}/bin/ct-ng show-tuple
# Building the cross-compiler
${CROSSTOOL_DIR}/bin/ct-ng build
```

The MIPS config was created by us using the ``${CROSSTOOL_DIR}/bin/ct-ng menuconfig``. ARM, PowerPC and SPARC configurations can be found [[ here ]]. Or execute the ``menuconfig`` to explore the crosstool-ng options. 


* Set the cross-compiler tuple used in MIPS config
```bash
export MIPS_TUPLE="mips-newlib-elf"
```

* Set the cross-compiler binaries in the PATH 
```bash 
export PATH=$HOME/x-tools/$MIPS_TUPLE/bin:$PATH 
```

* Check if the cross-compiler is working
```bash
mips-newlib-elf-gcc --version
```
* Generating the ArchC Syscall Library
```bash
# go to ArchC syscall
cd ${ARCHC_SRC_DIR}/src/aclib/ac_syscall/libac_sysc
# Compile the 'libac_sysc.a' using the MIPS tuple
make TARGET=mips-newlib-elf
# Copy the syscall lib to cross-compiler
cp libac_sysc.a $HOME/x-tools/mips-newlib-elf/mips-newlib-elf/lib/
```

* To be continue...