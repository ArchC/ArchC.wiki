* Using "mips" for example, put the lines into the file **mips.ac**:

```bash
// Instruction Cache
ac_icache   IC("2w", 128, 32, "wb", "fifo");
// Data Cache
ac_dcache   DC("2w", 512, 32, "wt", "fifo");
```

The arguments for cache are: 
* assossiativity
* number of blocks
* size of blocks
* writing policy
* replacement policies 





