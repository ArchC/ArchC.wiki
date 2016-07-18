The Official ArchC Language Reference Manual is [ac_lrm-v2.0.pdf](https://sourceforge.net/projects/archc/files/ac_lrm/2.0/ac_lrm-v2.0.pdf/download), found in the [ArchC Documentation page] (http://archc.lsc.ic.unicamp.br/doc.html). This wiki will complement the information found on it using an example. We'll create a model of a toy architecture called **arc1**, based on the **mips** model.
The first instruction we'll create is called ``lw``, which loads a value from memory to a register. 

## Generating the simulator

#### Coding arc1.ac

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

This file sets general model properties. The variables ``DM`` and ``RB`` will be referenced in the source code of the simulator and we will use these variables to code ``arc1_isa.cpp``.

#### Coding arc1_isa.ac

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

Now we'll explain each individual statement.

* Creating the instruction format
```bash
ac_format Type_I  = "%op:6 %rs:5 %rt:5 %imm:16:s";
```
Formats are used to communicate to ArchC how to break down instructions into meaningful data encoded into fields. Each field has a position and a size in bits. In the case of arc, the sum of all field sizes must be equal to 32 bits, which is the size of instructions in this architecture. The ``%op:6`` symbol represents the 1st group of 6 bits and is called "op", short for "opcode". The ``%rs:5`` and ``%rt:5`` symbols represent the 2nd and 3rd groups, 5 bits each, and are called "rs" and "rt", respectively. The last symbol, ``%imm:16:s``, is the last group of bits encoding a 16-bit signed number.

* Binding the **lw** instruction to **Type_I**
```bash
ac_instr<Type_I> lw;
```

* Teaching the simulator how to decode the instruction
```bash
lw.set_asm("lw %reg, %imm (%reg)", rt, imm, rs);
lw.set_decoder(op=0x23);
```

Setting the ``set_decoder`` information is an important step because it will guide the simulator on how to decode this instruction. The ``set_asm`` statement doesn't have importance to the simulator, it is only meaningful to the **ArchC Assembler Generation** tool. However, it is useful to have ``set_asm`` statements also as a way to document your model, making it clear the assembly syntax for the instruction you are modelling as well as how each operand correspond to each field. But if you are only interested in generating the simulator, there is no problem in skipping ``set_asm`` statements. 

The groups of bits (fields) defined in ``Type_I`` appear here: ``op, rs, rt, imm``. The ``%reg`` and the ``%imm`` symbols are used by the ArchC Assembler tool and we'll ignore them for now.  The ``lw.set_decoder`` statement binds fields to required values in order for this instruction to be correctly identified. Thus, a bit stream coming from memory actually is a ``lw`` instruction if, and only if, the first 6 bits (``op``) contain the value ``0x23``. Please notice other fields may appear in ``set_decoder`` as well, as long as you separate each pair name-equals-value by commas. 

But what else happens when the simulator decodes an instruction whose first 6 bits starts with ``0x23``? It will execute a code snippet called the instruction behavior, implemented in ``arc1_isa.cpp``.

#### Coding arc1_isa.cpp

A trivial ``arc1_isa.cpp`` is shown below:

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

The ``ac_behavior( instruction )`` is a generic code snippet executed for all instructions. It's a good place to put code to increment PC, for example. The ``begin`` and ``end`` behaviors are executed right at the start and the end of the simulation, respectively. The ``Type_I`` is a class behavior ran whenever a Type_I instruction is executed. Finally, the ``ac_behavior( lw )`` is the specific behavior that will only run when a load instruction needs to be executed. 

The ``ac_behavior`` is a C++ macro that expands to a function member definition with all the necessary arguments declared. 
The exact argument names were previously declared by us in this tutorial in the ``arc1_isa.ac`` file: the fields from the type. So, ``lw`` (or any ``Type_I`` instruction) arguments are ``op, rs, rt`` and ``imm``. There are no arguments to the ``begin`` and ``end`` behaviors. The arguments to the ``instruction`` behavior are whichever fields happen to be shared by all types. 

The ``lw`` behavior uses the ``rs`` field to access a position in the ``RB`` array (declared in ``arc1.ac``), adds the result to the ``imm`` field and reads a memory position from ``DM``. The result is saved in the array ``RB`` at index ``rt``. 

#### Generating the simulator

After creating these 3 basic model files, ``acsim`` is ready to generate a simulator. We didn't specify an ABI for syscall emulation in this model, which is a file showing how to set or get syscall values or how to prepare the stack prior to giving control to the executable. So, we must use the option ``-noabi`` to indicate to the simulator that an ABI for syscall emulation was not provided. 

```bash
acsim arc1.ac -noabi
```

## Common Pitfalls and Misconceptions

Since our toy model ``arc1`` is based on MIPS, we can generate a load instruction by using a MIPS cross-compiler. If we do that and use the ``objdump`` tool to disassemble its bits in order to check whether our model is correct, we can see the following:

```bash
8c440000        lw      a0,0(v0)
```

Now remember how the models says the ``lw`` instruction must have the value 0x23 in the first bits (``op=0x23``)? And here we have 0x8c. Why? Notice that ``op`` is a group of 6 bits. So, the first 6 bits must be 0x23:
```
0x23 = 100011
0x8c = 10001100
```
Therefore, it's important to pay attention to each field position and size before reading an instruction complete encoding. It's an easy mistake to assume the hexadecimal used when binding a value to a field in ArchC will be exactly what you see in the encoding of a disassembled binary.
