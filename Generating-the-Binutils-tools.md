Before starting, look the [Getting Started](https://github.com/ArchC/ArchC/wiki/Getting-Started) page and make sure that the simulator was generated correctly. Here, we'll use the 'MIPS' model as an example.

* Download the Binutils 2.24 source code and uncompress it. 

```bash
https://ftp.gnu.org/gnu/binutils/binutils-2.24.tar.bz2
```

* Build and Install the ArchC setting the Binutils source code path:

```bash
cd $ARCHC_SRC_DIR
make distclean        # To clean all previous compilation
./configure --prefix=$ARCHC_DIR --with-systemc=$SYSTEMC_DIR    \
                                --with-binutils=$BINUTILS_SRC_DIR
make
make install 
. env.sh
```

* Patch the Binutils source code using the ArchC MIPS model. To avoid the conflicts with the real MIPS name inside Binutils, we changed it to ``mips_1`` with the flag ``-a``.

```bash
cd $MIPS_MODEL_DIR
acbingen.sh -a mips_1 -f mips.ac 
```

The ``acbingen.sh`` tool will modify the original source code informed in ``--with-binutils``. Be warned. 


* Build and Install the Binutils patched:

```bash
cd $MIPS_MODEL_DIR
mkdir build-binutils
cd build-binutils
CFLAGS="-w -g -O2" $BINUTILS_SRC_DIR/configure --target=mips_1-elf   \
                                             --prefix=$MIPS_MODEL_DIR/binutils
make 
make install
```

* Now, the Binutils tools for the ArchC MIPS model will be in:

```bash
ls $MIPS_MODEL_DIR/binutils/bin
```
