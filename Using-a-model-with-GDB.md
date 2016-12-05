Before starting, look the '[Getting Started](https://github.com/ArchC/ArchC/wiki/Getting-Started)' page and make sure that the simulator was generated correctly. Here, we'll use the 'MIPS' model and run the benchmark '[SHA](http://archc.lsc.ic.unicamp.br/downloads/Bench/MipsMibench.tar.bz2)' as an example.

*  Generating a new MIPS simulator from ArchC MIPS model but with -gdb flag:

```bash
cd $MIPS_MODEL_DIR
make distclean             # To clean all previous simulator files
acsim mips.ac -abi -gdb    # Enable the GDB port to connect
make
```

* Running the simulator with the SHA binary. The simulator will stop and wait for the GDB connection:

```bash
./mips.x -- $SHA_DIR/sha $SHA_DIR/input_small.asc
```

* Running the  "gdb-multiarch." The SHA binary set the symbols inside GDB.:

```bash
gdb-multiarch --args $SHA_DIR/sha
```

In this case, the ``gdb-multiarch`` can be used because the simulator uses the MIPS Instruction Set, that is known by the GDB. In the case of novel models, with unknown Instruction Set, you must generate the debugger using the ArchC tool called ``acbingen.sh``. Remember to set the flag ``--with-gdb=$GDB_SRC_DIR`` in ArchC configure in this case.

* Connecting the GDB with ArchC:

```bash
(gdb) target remote localhost:5000
```

After this point, you can use the GDB commands to guide your execution and debugging applications. If the symbols were not read, it's because the binary lacks debugging information. In this case, recompile the binary with the '-g' cross-compiler flag. 


