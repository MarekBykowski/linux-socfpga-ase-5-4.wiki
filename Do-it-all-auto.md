[**HOME**](Home) » [**PoC phase-2**](Poc-phase-2) » Do it all auto

## Do it 'all' auto aka transparently from the user both at EL0 and EL1

How A53 HW is prepared to MMU fault? It takes an exception to VBAR + offset (offsets are dependent on the EL, stack pointer, and execution state, whether EL0 is aarch32 or aarch64), runs the handler, exception returns (ERTE), and re-executes the instruction led to the fault. So it perfectly serves our purpose and there is no doubt about it.

This point to address is considered the most critical part of it all. After exercising some I **do belive we can satisfy it**. It should work as follows. EL0 will implement the same/similar scheme to the EL1 already in place. For it to work it across the both levels changes on one level will have to be followed by the changes on the other level, namely ttbr1 will follow ttrb0, and ttbr0 - ttbr1. The idea is that the EL0 virt addr and the EL1 virt addr will map to the same phys addr the ASE drives the FPGA address respectively to. To satisfy that we will create a great virt area per-level (of the same size) spaning over the size of the FPGA fabric. An offset accessed off that area will steer the ASE to map the FPGA addr off the same offset. The critical part will be to sync the changes up from the two areas, so that they remain consistent.  

[[/images/ase_design_el0_and_el1.png|align=center]]  

Getting down to the gist... I have created a git repo https://github.com/MarekBykowski/mmap (private, need your github acount) where I put together a couple of programs excercising some. Briefely what they do are:
1. List the vma's of a process/es https://github.com/MarekBykowski/mmap/tree/master/vma
2. EL0 and EL1 map to the same phys, however EL0 actually maps half to the phys with the other only reservering leading to the page fault when accessed, similary to the scheme already in place for EL1 https://github.com/MarekBykowski/mmap/tree/master/mmap2phys
3. Kernel tracing along with a Linux kernel defcofig enabling the tracer/s https://github.com/MarekBykowski/mmap/tree/master/tracing

All (almost all) of them are the loadable LKMs along with a user-space app using the module/s.

## 2. EL0 and EL1 map to the same phys and fault when unmapped

Below for instance is shown the mapping of the phys 0x8000_0000 to the EL0 virt 0xffff9a9f0000 read from DS-5 as programmed from the 2. The figure down is the same but screenshot of DS-5 GUI (definitely excessive, maybe unnecessary).
```
mmu translate 0xffff9a9f0000 EL1N_S1
NP:0x0000000080000000
```

[[/images/mapping_el0.png|align=center]]  

Call traces for IO and RAM memory  

[Trace IO](files/trace_io.txt "Trace IO")  
[Trace MEM](files/trace_mem.txt "Trace IO")  

Use two allocators, kmalloc (allocating within the main memory), and the ioremap, allocating from IO memory. For each reserve a virt area of
the two pages at both EL0, and EL1, but map only one page to EL1. Accessing the unmapped page should lead to the EL0 MMU fault in which the page missing gets mapped.  

However for the two different types of memory and the mechanisms behind them, the fault only happens for the kmalloc and main memory. It is TODO why it
doesn't for IO mappings. Probably the kernel folks haven't envisaged faulting to IO and as a result they return from handler early.  