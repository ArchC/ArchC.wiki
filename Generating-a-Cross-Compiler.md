ArchC can describe a bunch of Instruction-Set Architecture (ISA). If the model describes an ISA known by GCC (like ARM, MIPS, PowerPC and SPARC), then you can generate a GCC cross-compilers in the normal ways, linking the ArchC Syscall in the end of the process. But if the ArchC models describe an unknown ISA, you must use the ArchC Compiler Generator (ACCGen), not covered here. 

In this tutorial, we'll use the  [[ CrossTool-NG tools | http://crosstool-ng.org/ ]] to generate a cross-compiler for the MIPS models, which is an ISA known by the GCC. 

* Clone the CrossTool-NG project using the version 1.22, compile and install it. 

```bash
git clone --branch crosstool-ng-1.22.0 git@github.com:crosstool-ng/crosstool-ng
cd crosstool-ng
./bootstrap && ./configure --prefix=${CROSSTOOL_DIR}
make
make install
cd -
``` 

* Generating the MIPS cross-compiler

```bash
# Creating the execution environment
mkdir -p ${CROSSTOOL_ENV} && cd ${CROSSTOOL_ENV}
export LD_LIBRARY_PATH=
# Getting the MIPS config for crosstool-ng-1.22.0
wget ...  -O .config
# Building the cross-compiler
${CROSSTOOL_DIR}/bin/ct-ng build
```

The MIPS config was created by us using the ``${CROSSTOOL_DIR}/bin/ct-ng menuconfig`` and it'll generate GCC 5.2.0. ARM, PowerPC and SPARC configurations can be found [[ here ]]. Or execute the ``menuconfig`` to explore the ***crosstool-ng*** options.

The ArchC uses 'newlib' insted of 'uglibc' in the cross-compilers. So, the MIPS config set 'newlib' in 'Library C' section. To use 'uglibc', the ArchC simulator must implement some linux behaviors and we are working to make it possible (see the ARM System model). 


* Set the cross-compiler tuple used in MIPS config
```bash
export CROSS_TUPLE=$( ${CROSSTOOL_DIR}/bin/ct-ng show-tuple )
echo $CROSS_TUPLE
```

* Set the cross-compiler binaries in the PATH 
```bash 
export PATH=~/x-tools/${CROSS_TUPLE}/bin:$PATH 
```

* Check if the cross-compiler is working
```bash
mips-newlib-elf-gcc -v
```
* Generating the ArchC Syscall Library
```bash
# go to ArchC syscall
export ARCHC_SYSC_DIR=${ARCHC_SRC_DIR}/src/aclib/ac_syscall/libac_sysc/
cd $ARCHC_SYSC_DIR
# Compile the 'libac_sysc.a' using the tuple as TARGET
make TARGET=$CROSS_TUPLE
cd -
```

* Specializing the GCC cross-compiler to ArchC simulators
```bash
# Copy the ArchC syscall lib to cross-compiler
cp ${ARCHC_SYSC_DIR}/libac_sysc.a ~/x-tools/${CROSS_TUPLE}/${CROSS_TUPLE}/lib/
# Defining the section addresses using a 'spec' file and a startup object
wget http://archc.lsc.ic.unicamp.br/downloads/Tools/ac_specs.tar.bz2
tar -xvf ac_specs.tar.bz2 
cd ac_specs/mips
mips-newlib-elf-gcc ac_start.s -c
cp ac_start.o archc ~/x-tools/${CROSS_TUPLE}/${CROSS_TUPLE}/lib/
cd -
```

* Testing the GCC cross-compiler
```bash
mips-newlib-elf-gcc -specs=archc hello.c -o prog
${ARCHC_MIPS_SIM_DIR}/mips.x -- prog
```
