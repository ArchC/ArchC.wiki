* Using "mips" for example, put the lines into the file **mips.ac**:

```c
// Instruction Cache
ac_icache   IC("2w", 128, 32, "wb", "fifo");
// Data Cache
ac_dcache   DC("2w", 512, 32, "wt", "fifo");
```

The arguments for cache are: 
* **assossiativity:** number of blocks in a set. Use "dm" when the associativity is 1.  
* **number of blocks**
* **block size:** size (in units of DATA) of each block 
* **write policy:** "wb" or "wt"
* **replacement policy:** "fifo", "lru", "random" or "none" (to direct mapped cache)

In the same file, inside of **ARCH_CTOR(mips)** block, add the binds:

```c
    IC.bindTo(DM);
    DC.bindTo(DM);
```

The argument to **bindTo** is the Memory Unit.



