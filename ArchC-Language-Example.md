The Official ArchC Language Reference Manual is the [ac_lrm-v2.0.pdf](https://sourceforge.net/projects/archc/files/ac_lrm/2.0/ac_lrm-v2.0.pdf/download), found in the [ArchC Documentation page] (http://archc.lsc.ic.unicamp.br/doc.html). This wiki will complement the information found on it using an example. I'll create an instruction called **lui** that will load a value from memory using an immediate to a register. This example is based on *mips* model.

* Creating the instruction format
```bash
ac_format Type_I  = "%op:6 %rs:5 %rt:5 %imm:16:s";
```
The **%op:6** symbol represents the 1st group of 6 bits and is called "op". The **%rs:5** and **%rt:5** symbols represents the 2nd and 3th groups, 5 bits each, and are called "rs" and "rt", respectively. The last symbol **%imm:16:s** is the last group of bits and the value is "signed."

* Binding the **lui** instruction with **Type_I**
```bash
ac_instr<Type_I> lui;
```

* Setting information to simulator to decode the instruction
```bash
lui.set_decoder(op=0x0F, rs=0x00);
```

move    sp,a0


lui.set_asm("lui %reg, %exp", rt, imm);

