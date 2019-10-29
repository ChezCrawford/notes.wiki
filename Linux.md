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

## Resource Limits
### ulimit
* refers to the per-user limitations for various resources.
* “soft” ulimit is the limit that is actually enforced for a session or process, but any process can increase it up to “hard” ulimit maximum.
* Not always reliable in modern systems.  May only affect processes started from a shell.

### Per-Process Limits
* `prlimit --pid=<pid>` OR `cat /proc/<pid>/limits`

* Show top 25 file descriptor using processes: `lsof -n 2>/dev/null | awk '{print $1,$2}' | sort | uniq -c | sort -nr | head -25 | while read nr name pid ; do printf "%10d / %-10d %-15s (PID %5s)\n" $nr $(cat /proc/$pid/limits | grep 'open files' | awk '{print $5}') $name $pid; done`

References
* https://jvns.ca/blog/2016/12/03/how-much-memory-is-my-process-using-/