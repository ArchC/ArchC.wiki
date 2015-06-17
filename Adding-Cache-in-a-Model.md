* Using "mips" for example, put the lines into the file **mips.ac**:

```c
// Instruction Cache
ac_icache   IC("2w", 128, 32, "wb", "fifo");
// Data Cache
ac_dcache   DC("2w", 512, 32, "wt", "fifo");
```

The arguments for cache are: 
* **assossiativity:** number of blocks in a set. If associativity == 1, use "dm" (direct mapped) 
* **number of blocks**
* **block size:** size (in units of DATA) of each block 
* **write policy:** "wb" or "wt"
* **replacement policy:** "fifo", "lru", or "random". In case of a direct mapped cache, use "none" as replacment policy. 





