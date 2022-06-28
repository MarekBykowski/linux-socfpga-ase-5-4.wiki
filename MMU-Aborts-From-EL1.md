[**HOME**](Home) » [**Implementation Details**](Implementation-Details) » MMU aborts from el1

Take the extender trace call, `extender_trace_call():include/linux/intel_extender.h`, printing the trace call and stab it in the extender fault handler `intel_extender_el1_fault():drivers/misc/intel_extender.c`. Invoke a memtest then [link], a facility writing and reading the four FPGA RAMs available, `echo 1000 > /dev/extender_memtest_device`. You should be presented then with a trace call like this:

```text
1: intel_extender_el1_fault+0xa4/0x41c     
2: do_translation_fault+0x64/0x100         
3: do_mem_abort+0x54/0xb0                  
4: el1_da+0x1c/0x90                        
5: intel_extender_do_memtest+0x90/0x100    
```

What is happening there is `intel_extender_do_memtest` writes (and reads) at some RAM addresses that aren't mapped. That results with the CPU taking the fault exception in el1 `el1_da` (el1 - exception level 1, da - data abort) and after some the fault handler `intel_extender_el1_fault` takes in. Throughout the handler we:
- check if the faulting address is ours, that is if falls into the extender map area and if so we continue, if not we exit (and don't care) as the fault isn't ours
- take a window
- resolve the fault by mapping from the faulting addr to the PA of the window taken
- and steering the window to the FPGA address sought by the means of the ASE

There is one main principle commanding the mapping, the offset within the VA is the same as the offset within the FPGA, that is `Virt. Add. Offset = FPGA Offset` (figure below). 

![Inline image](/images/el1_algorithm.png)

Now let's elaborate onto realization. To be able to address that we must find and reserve a potentially a great virtual address space dedicated to the extender. Its size must be the size of the FPGA memory space. Let us have a look at the memory layout for aarch64 Linux (taken from the `Documentation/arm64/memory.rst`):

```text
AArch64 Linux memory layout with 4KB pages + 4 levels (48-bit):                               
                                                                                               
  Start                 End                     Size            Use                            
  -----------------------------------------------------------------------                      
  0000000000000000      0000ffffffffffff         256TB          user                           
  ffff000000000000      ffff7fffffffffff         128TB          kernel logical memory map      
  ffff800000000000      ffff9fffffffffff          32TB          kasan shadow region            
  ffffa00000000000      ffffa00007ffffff         128MB          bpf jit region                 
  ffffa00008000000      ffffa0000fffffff         128MB          modules                        
  ffffa00010000000      fffffdffbffeffff         ~93TB          vmalloc                        
  fffffdffbfff0000      fffffdfffe5f8fff        ~998MB          [guard region]                 
  fffffdfffe5f9000      fffffdfffe9fffff        4124KB          fixed mappings                 
  fffffdfffea00000      fffffdfffebfffff           2MB          [guard region]                 
  fffffdfffec00000      fffffdffffbfffff          16MB          PCI I/O space                  
  fffffdffffc00000      fffffdffffdfffff           2MB          [guard region]                 
  fffffdffffe00000      ffffffffffdfffff           2TB          vmemmap                        
  ffffffffffe00000      ffffffffffffffff           2MB          [guard region]   
```

We decided the most promising candidate we can take off the great chunk memory is the VMALLOC area,  for the large space it has (~93TB) and the similar machanisms/routines used around it (it is where ioremap goes to, our mapper is based on that). We take 64TB out of it leaving ~29TB to the VMALLOC. Please find the details of the reservation in `arch/arm64/include/asm/intel_extender_map.h`.

From a different angle, the available system space, under the assumptions of above, is 512 * PGDs (Page Global Directories). Each PGD entry spans over a 512G range giving all together 256TB. We take out 128 PGDs, that is 64TB. So we take one third of it - quite a lot :smile:. TODO: check what is the typical occupancy of the VMALLOC area and if the VMALLOC is going to be affected by the change. Answering from experimenting to date for a few months - the system should not be affected.

![Inline image](/images/el1_extender_map_area.png)

## Signalization of the FPGA area to the extender

Every FPGA region to be accessed through the extender must be provided in the device-tree. Take the aforementioned memtest's device-tree node:

```text
extendermemtest0: extendermemtest@802000000000 {                
                        compatible = "intel,extender-memtest";                  
                        reg = <0x00008020 0x00000000 0x00000000 0x1000>,        
                              <0x00008040 0x00000000 0x00000000 0x1000>,        
                              <0x00008060 0x00000000 0x00000000 0x1000>,        
                              <0x00008080 0x00000000 0x00000000 0x1000>;        
                };                                                              
```                                                                                                                                           

It accesses the four FPGA RAMs, one per 'reg' field entry. First RAM isfrom 0x0000_8020_0000_0000, sized 0x1000, second from 0x0000_8040_0000_0000, sized 0x1000, etc. but not really. Note 0xxxx_8xxx_xxxx_xxxx, we refer to it as the upper nibble, it is virtual in that that it serves us to signal to the extender that we don't want the real mapping (typically ioremap()) but we want instead to return early with a virtual address from within the extender map area. The mapping proper will be done later on in the fault handler.

The virtual address the extender returns with is calculated as the offset from the FPGA area, eg. if a RAM is from 0x0000_8020_0000_0000, sized 0x1000, the the offset is 0x20_0000_0000, so that the address returned will be the extender area start address, EXTENDER_START, plus that offset.

EXETNDER_START through EXTENDER_END are calculated at run time so does the VMALLOC - for the extender map area being taken off the VMALLOC. However, typically they remain the same from run to run.

You can inspect the extender memory map to the FPGA from /proc/iomem. 0xxxx_8xxx_xxxx_xxxx (or 8xxxxxxxxxxx below) indicates the mapping request has been intercepted by the extender and is going through the extender driver.

```text
800000080000-800000087fff : 800020000000.pcie Cra                                                 
800000088000-80000008807f : 800000088080.msi vector_slave                                         
800000088080-80000008808f : 800000088080.msi csr                                                  
800010000000-80001fffffff : pcie@200000000                                                        
  800010000000-800013ffffff : PCI Bus 0000:01                                                     
    800010000000-800011ffffff : 0000:01:00.0                                                      
      800010000000-800011ffffff : mlx5_core                                                       
    800012000000-800013ffffff : 0000:01:00.1                                                      
      800012000000-800013ffffff : mlx5_core                                                       
  800014000000-8000141fffff : PCI Bus 0000:01                                                     
    800014000000-8000140fffff : 0000:01:00.0                                                      
    800014100000-8000141fffff : 0000:01:00.1                                                      
800020000000-8000201fffff : 800020000000.pcie Hip                                                 
802000000000-802000000fff : 802000000000.extendermemtest extendermemtest@802000000000             
804000000000-804000000fff : 802000000000.extendermemtest extendermemtest@802000000000             
806000000000-806000000fff : 802000000000.extendermemtest extendermemtest@802000000000             
808000000000-808000000fff : 802000000000.extendermemtest extendermemtest@802000000000             
```

## A requirement for mapping from hard irq context

So far so good but here is a thing that comes - we are required to take the MMU abort exception (and do the mapping) from within the hard irq context, that is in plain English when the irq handler runs. Since the MMU the Linux kernel hasn't had such a requirement and as such isn't designed to do so. The hard irq context the extender to map the pages from within mandates that all the sleeping locks throughout the mapping process along must be replaced with the non-sleeping one, that is any mutex, and semaphore with the spin lock. That in fact led into creation of the dedicated mapper and unmapper for the extender. Please see the details of it in `arch/arm64/mm/intel_extender.c`.