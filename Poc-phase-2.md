[**HOME**](Home) » PoC phase-2

## ASE PoC phase 2 work plan  

The work should scope over:                                                                                                       
1. Do it 'all' auto aka transparently from the user both at EL0 and EL1. Run the feasibility study
2. Support interrupt context in addition to process context. As a result implement probably only non-blocking/non-sleeping locks
3. Remove the smp issue
4. Re-work the ioremap() family to intercept the calls addressing ASE so that the drivers using the ASE transparently

## 1. Do it 'all' auto aka transparently from the user both at EL0 and EL1

How A53 HW is prepared to MMU fault? It takes an exception to VBAR + offset (offsets are dependent on the EL, stack pointer, and execution state, whether EL0 is aarch32 or aarch64), runs the handler, exception returns (ERTE), and re-executes the instruction led to the fault. So it perfectly serves our purpose and there is no doubt about it.

This point to address is considered the most critical part of it all. After exercising some I do belive we can satisfy it. It should work as follows. EL0 will implement the same/similar scheme to the EL1 already in place. For it to work it across the both levels changes on one level will have to be followed by the changes on the other level, namely ttbr1 will follow ttrb0, and ttbr0 - ttbr1. The idea is that the EL0 virt addr and the EL1 virt addr will map to the same phys addr the ASE drives the FPGA address respectively to. To satisfy that we will create a great virt area per-level (of the same size) spaning over the size of the FPGA fabric. An offset accessed off that area will steer the ASE to map the FPGA addr off the same offset. The critical part will be to sync the changes up from the two areas, so that they remain consistent. 

TODO place a figure

Getting down to the gist... I have created a git repo https://github.com/MarekBykowski/mmap (private, need your github acount) where I put together a couple of programs excercising some. Briefely what they do are:
1. List the vma's of a process 
2. EL0 and EL1 map to the same phys, however EL0 actually maps half to the phys with the other only reservering leading to the page fault when accessed, similary to the scheme already in place for EL1
3. Kernel tracing and so on

All (most) of them are loadable LKM plus user-space app.

Below for instance is shown the mapping of the phys 0x8000_0000 to the EL0 virt 0xffff9a9f0000 read from DS-5 as programmed from the 2. The figure down is the same but screenshot of DS-5 GUI (definitely excessive, maybe unnecessary).
```
mmu translate 0xffff9a9f0000 EL1N_S1
NP:0x0000000080000000
```

[[/images/mapping_el0.png|align=center]]  