The Official ArchC Language Reference Manual is the [ac_lrm-v2.0.pdf](https://sourceforge.net/projects/archc/files/ac_lrm/2.0/ac_lrm-v2.0.pdf/download), found in the [ArchC Documentation page] (http://archc.lsc.ic.unicamp.br/doc.html). This wiki will complement the information found on it using an example. I'll create an instruction called ``lw`` that will load a value from memory to a register. This example will generate a model to a toy architecture called **arc1**, based on **mips** model.

## Generating a simulator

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
   }
}
```

Now I'll explain the individual statement.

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

Setting the ``set_decoder`` information is an important step because it'll guide the simulator how to decode the instruction. The ``set_asm`` doesn't have importance to the simulator, but it has to the **ArchC Assembler** tool. So, if your interest is to generate only the simulator, the ``set_asm`` may be ignored. However, the asm information is a good documentation to understand the instruction.

The groups defined in the ``Type_I`` appears here: ``op, rs, rt, imm``. The ``%reg`` and the ``%imm`` symbols are used by the ArchC Assembler tool and I'll ignore them for now.  The call to ``lw.set_decoder`` method states that a bit stream coming from memory actually is a ``lw`` instruction if, and only if, the first 6 bits (``op``) contain the value ``0x23``. Other groups may appear in the "set_decoder." 

But what happens when the simulators take an instruction that its first 6 bits starts with ``0x23``? It will execute the instruction behavior, implemented in c++ in the file ``arch1_isa.cpp``.

#### Coding the arc1_isa.cpp
i
Until now, only the ``op`` group was used to generate the simulator (remember that ``set_asm`` is not used for this propose). In the behavior implementation file (``arch1_isa.cpp``), the groups ``rs, rt, imm`` are very important because enable to access resources from simulators. See below the ``lw`` behavior:

```bash
void ac_behavior( lw )
{
  RB[rt] = DM.read(RB[rs]+ imm);
}
```




```bash
8c440000        lw      a0,0(v0)
```

