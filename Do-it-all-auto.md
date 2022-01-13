[**HOME**](Home) » [**PoC phase-2**](Poc-phase-2) » Do it all auto

# Do it 'all' auto aka transparently for the user from both EL0 and EL1

How A53 HW is prepared to MMU fault? It takes an exception to VBAR + offset (offsets are dependent on the EL, stack pointer, and execution state, whether EL0 is aarch32 or aarch64), runs the handler, exception returns (ERET), and re-executes the instruction led to the fault. So it perfectly serves our purpose and there is no doubt about it.

Addressing the point of doing it 'all' auto is considered the most critical part of it all. After exercising some **I do belive we can satisfy it**. It should work as follows. EL0 will implement the same/similar scheme to the EL1 already in place. For it to work it across the both levels changes on one level will have to be followed by the changes on the other level, namely ttbr1 will follow ttrb0, and ttbr0 - ttbr1. The EL0 virt addr and the EL1 virt addr will map to the same phys addr the ASE drives the FPGA address respectively to. To satisfy that we will create a great virt area per-level (of the same size) spaning over the size of the FPGA fabric. An offset accessed off that area will steer the ASE to map the FPGA addr off the same offset. The critical part will be to sync the changes up from the two areas, so that they remain consistent.  

![Inline image](/images/ase_design_el0_and_el1.png)

Getting down to the gist... I have created a git repo https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities where I put together a couple of programs excercising some. Briefely what they do are:
1. List the vma's of a process/es https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities/-/tree/master/vma
2. EL0 and EL1 map to the same phys, however EL0 actually maps half to the phys with the other only reservering leading to the page fault when accessed, similary to the scheme already in place for EL1 https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities/-/tree/master/mmap2phys
3. Kernel tracing along with a Linux kernel defcofig enabling the tracer/s https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities/-/tree/master/tracing

All (almost all) of them are loadable LKMs along with a user-space app using them.

## App #2 from above "EL0 and EL1 map to the same phys and fault when unmapped"

Use two allocators, namely kmalloc (allocating from within the main memory), and the ioremap, allocating from IO memory. For each reserve a virt area of the two pages at both EL0, and EL1, but map only one page to EL1. Accessing the unmapped page should lead to the EL0 MMU fault in which the page missing gets mapped.  

However for the two different types of memory and the mechanisms behind them, the fault only happens for the kmalloc and main memory. It is TODO why it doesn't for IO mapping. Probably the aarch64 kernel folks haven't envisaged faulting to IO and as a result they return from the handler without handling it.  

Below is shown from DS-5 the IO mapping, the phys 0x8000_0000 that gets mapped to virt 0xffff9a9f0000 of EL0.  
```
mmu translate 0xffff9a9f0000 EL1N_S1
NP:0x0000000080000000
```
The figure below is the same but screenshot from DS-5 GUI (definitely excessive, but maybe unnecessary).

![Inline image](/images/mapping_el0.png)

### Tracing the calls for main memory and IO

Call traces for IO and RAM memory  

[Trace IO](files/trace_io.txt "Trace IO")  
[Trace MEM](files/trace_mem.txt "Trace mem")  

### Trace mem

```
[18571.547505]  mmap2phys_vma_ram_fault+0x6c/0x8c [mmap2phys]
[18571.552974]  __do_fault+0x44/0x170                        
[18571.556365]  __handle_mm_fault+0xbf4/0x10b0               
[18571.560533]  handle_mm_fault+0xc0/0x180                   
[18571.564358]  do_page_fault+0x13c/0x464                    
[18571.568095]  do_translation_fault+0x118/0x1e0             
[18571.572436]  do_mem_abort+0x54/0xb0                       
[18571.575912]  el0_da+0x1c/0x20                             
```

As seen if the MMU fault handler gets registered for the dev file it is called. It is called after the generic maps the address.