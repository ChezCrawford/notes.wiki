# Memory

* Every process has its own memory space ("Virtual Memory")
* Each process stores mappings of virtual addresses to physical addresses ("Page Table")
    * Page tables can map to physical memory addresses or an OS specific identifier
    * This OS specific identifier can act as an indicator that the memory is actually stored on disk (swap)

* When you switch processes, the kernel updates the page table used by the CPU
* Processes can share memory using a technique called "copy on write"

## The `top` Command
* `VIRT` - Virtual address space of the program.  Not that useful for physical memory usage.
* `RSS` (Resident Set Size) - amount of physical ram used by the process
* `SHR` - Amount of physical ram shared with other programs
* `%MEM` - RSS / Total Physical Memory

References
* https://jvns.ca/blog/2016/12/03/how-much-memory-is-my-process-using-/