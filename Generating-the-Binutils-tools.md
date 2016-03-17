* Download the Binutils 2.24 source code and uncompress it. 

```bash
http://ftp.gnu.org/gnu/binutils/
```

* Build and Install the ArchC setting the Binutils path dir:

```bash
$ cd $ARCHC_SRC_DIR
$ ./configure --prefix=$ARCHC_DIR --with-systemc=$SYSTEMC_DIR --with-binutils=$BINUTILS_SRC_DIR
$ make
$ make install 
$ . env.sh
```

* Patch the Binutils source code to ''mips'' model, as an example. To avoid the conflicts with the existence of ''mips'' name inside Binutils source code, we changed it to ''mips_1'' with the flag "-a".

```bash
$ cd $MIPS_MODEL_DIR
$ acbingen.sh -a mips_1 -f mips.ac 
```

* Build and Install the Binutils patched:

```bash
$ cd $MIPS_MODEL_DIR
$ mkdir build-binutils
$ cd build-binutils
$ CFLAGS="-w -g -O2" $BINUTILS_SRC_DIR/configure --target=mips_1-elf --prefix=$MIPS_MODEL_DIR/binutils
$ make 
$ make install
```

* Now, the Binutils tools to "mips" models will be in:

```bash
$ ls $MIPS_MODEL_DIR/binutils/bin
```


