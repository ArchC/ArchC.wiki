* Using "mips" for example, put the lines into the file ``mips.ac``:

```c
AC_ARCH(mips) {
// Memory
ac_mem DM:512M;

// Instruction Cache
ac_icache   IC("2w", 128, 32, "wb", "fifo");
// Data Cache
ac_dcache   DC("2w", 512, 32, "wt", "fifo");

...

    ARCH_CTOR(mips) {
        IC.bindTo(DM);
        DC.bindTo(DM);
    }
}
```

The cache arguments are: 
* **assossiativity:** number of blocks in a set. Use "dm" when the associativity is 1.  
* **number of blocks**
* **block size:** size (in units of DATA) of each block 
* **write policy:** "wb" or "wt"
* **replacement policy:** "fifo", "lru", "random" or "none" (to direct mapped cache)

The ``bindTo`` argument is the device just above. The device types can be ``ac_tlm2_nb_port``, ``ac_tlm2_port`` and ``ac_mem``.



