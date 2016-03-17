Before starting, look the '[Getting Started](http://archc.lsc.ic.unicamp.br/doc.quickstart.html)' page and make sure that the simulator was generated correctly. Here, we'll use the 'MIPS' model and run the benchmark '[SHA](http://archc.lsc.ic.unicamp.br/downloads/Bench/MipsMibench.tar.bz2)' as an example.

*  Generating a new MIPS simulator from ArchC MIPS model but with -gdb flag:

```bash
$ cd $MIPS_MODEL_DIR
$ make distclean             # To clean all previous simulator files
$ acsim mips.ac -abi -gdb    # Enable the GDB port to connect
$ make
```

* Running the simulator with the SHA binary. The simulator will stop and wait the GDB connection:

```bash
./mips.x -- $SHA_DIR/sha
```

* Running the  "gdb-multiarch." The SHA binary is an input to set the symbols inside GDB. 

```bash




