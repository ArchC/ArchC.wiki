The Official ArchC Language Reference Manual is the [ac_lrm-v2.0.pdf](https://sourceforge.net/projects/archc/files/ac_lrm/2.0/ac_lrm-v2.0.pdf/download), found in the [ArchC Documentation page] (http://archc.lsc.ic.unicamp.br/doc.html). This wiki will complement the information found on it using an example. We'll create a model to a toy architecture called **arc1**, based on **mips** model.
The first instruction we'll create is the ``lw`` that loads a value from memory to a register. 

## Generating the simulator

#### Coding the arc1.ac

A simple ``arc1.ac`` is shown below:

```bash
AC_ARCH(arc1){
   ac_mem   DM:512M;
   ac_regbank RB:32;
   ac_wordsize 32;

   ARCH_CTOR(arc1) { 
     ac_isa("arc1_isa.ac");
     set_endian("big");
   };
};
```

This file set the simulator parameters. The variables ``DM`` and ``RB`` will be referenced in the source code of the simulator and we will use these variables to coding the ``arc1_isa.cpp``.

#### Coding the arc1_isa.ac

A simple ``arc1_isa.ac`` is shown below:

```bash
AC_ISA(arc1) {
   ac_format Type_I  = "%op:6 %rs:5 %rt:5 %imm:16:s";
   ac_instr<Type_I> lw;

   ISA_CTOR(arc1) {
      lw.set_asm("lw %reg, %imm (%reg)", rt, imm, rs);
      lw.set_decoder(op=0x23);
   };
};
```

Now we'll explain the individual statement.

* Creating the instruction format
```bash
ac_format Type_I  = "%op:6 %rs:5 %rt:5 %imm:16:s";
```
The ``%op:6`` symbol represents the 1st group of 6 bits and is called "op". The ``%rs:5`` and ``%rt:5`` symbols represents the 2nd and 3th groups, 5 bits each, and are called "rs" and "rt", respectively. The last symbol ``%imm:16:s`` is the last group of bits and the value is "signed."

* Binding the **lw** instruction with **Type_I**
```bash
ac_instr<Type_I> lw;
```

* Setting information to simulator to decode the instruction
```bash
lw.set_asm("lw %reg, %imm (%reg)", rt, imm, rs);
lw.set_decoder(op=0x23);
```

Setting the ``set_decoder`` information is an important step because it will guide the simulator to decode the instruction. The ``set_asm`` doesn't have importance to the simulator, but it has to the **ArchC Assembler** tool. So, if your interest is to generate only the simulator, the ``set_asm`` may be ignored. However, the asm information is a good documentation to understand the instruction.

The groups defined in the ``Type_I`` appears here: ``op, rs, rt, imm``. The ``%reg`` and the ``%imm`` symbols are used by the ArchC Assembler tool and we'll ignore them for now.  The call to ``lw.set_decoder`` method states that a bit stream coming from memory actually is a ``lw`` instruction if, and only if, the first 6 bits (``op``) contain the value ``0x23``. Other groups may appear in the "set_decoder." 

But what happens when the simulators take an instruction that its first 6 bits starts with ``0x23``? It will execute the instruction behavior, implemented in c++ in the file ``arch1_isa.cpp``.

#### Coding the arc1_isa.cpp

A simple ``arc1_isa.cpp`` is shown below:

```c++
#include  "arc1_isa.H"
#include  "arc1_isa_init.cpp"
#include  "arc1_bhv_macros.H"

void ac_behavior( instruction ) { }
void ac_behavior( begin ) { }
void ac_behavior( end   ) { }
void ac_behavior( Type_I ) { }

void ac_behavior( lw )
{
   RB[rt] = DM.read(RB[rs]+ imm);
}
```

The ``ac_behavior( instruction )`` is a generic behavior for all instruction. The ``begin`` and ``end`` behavior is executed in the begin and the end of the simulation, respectively. The ``Type_I`` is a generic behavior for all Type_I instructions. And the ``ac_behavior( lw )`` is the specific behavior of load instruction. 

The ``ac_behavior`` is a Macro and the symbol between the parentheses will be replaced by the correct arguments. 
These arguments were declared by us in the ``arc1_isa.ac``: the bits groups from the type. So, the ``lw`` and ``Type_I`` arguments are ``op, rs, rt, imm``. The ``begin`` and ``end`` arguments is always void. The ``instruction`` arguments are the common bits groups from all types. 

The ``lw`` behavior uses the ``rs`` group to access a position in the ``RB`` variable (declared in the ``arc1.ac``), sums the result with the ``imm`` group, and reads a memory position from ``DM``. The result is saved in the variable ``RB`` at ``rt`` position. 

#### Generating the simulator

With these 3 files, the ``acsim`` can generate a simulator. We didn't write in this model an ABI for syscall emulation, e.g. how to set or get syscall value or how to load an executable in the stack. So, we must use the option ``-noabi`` to indicate to the simulator that an ABI for the syscall emulation was not provided. 

```bash
acsim arc1.ac -noabi
```

## Common Questions

We say that the ``arc1`` is based on mips. So, we generated a load instruction and we compiled using a MIPS cross-compiler. Using the ``objdump`` tool, we can see this:

```bash
8c440000        lw      a0,0(v0)
```

But, we said that the ``lw`` instruction must have the value 0x23 in the first positions (``op=0x23``) and here we have 0x8c. Why? Remember that ``op`` is a group of 6 bits. So, the first 6 bits must be 0x23:
```
0x23 = 100011
0x8c = 10001100
```

