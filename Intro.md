[**HOME**](Home) » Intro  

[Build Intructions](Build Instructions)  
[Implementation in files](Implemenatation in files)  

# Overview

This repository contains the port of Linux kernel to Agilex. The main feature of this port is a windowed controller Address Span Extender, in short the ASE or the extender.

What the ASE is?

The ASE device (Intel’s FPGA IP) allows to access a larger addres map than the width of the address signals allow. That is for example, if the bridge is 32-bit and the FPGA address range is 512 GB then the host can access only 4G from within the FPGA address space. However if you implement the ASE between the host and FPGA than you can dynamically map the 4 GB window to any area of the FPGA address space. In addition the large window can be broken down to sub-widowns/multiple-windows with each dynamically mapping to any area of the FPGA.

From the high level view the goal of the work is nicely described by Kris Chaplin at kris.chaplin@intel.com *We have an ARM Cortex-A53-based device that has a bridge to custom FPGA logic with a limited address span, and we are looking to address more range than this bridge has capacity for in a way that is transparent to the operating system, or more specific a set of device drivers in the OS that cannot/will not be modified.*  

# Algorithm design  

![Inline image](/images/ase-overview.png)

As seen from the figure above the two sub-regions (Memory 1 and Memory 2) of A53 are mapped to two sub-spaces of FPGA (respective Memories on the right hand side). Virt. Addr. of A53 is mapped through the means of the Memory Management Unit (MMU) to the (fixed) Phys. Addr. of the ASE window. The window in turn is mapped to FPGA Memory via ASE.

NOTE: Generally MMU for Cortex-A53 can be disabled (such as immidiately after reset), aka is off, then identity mapping is valid, that is the VA is the same as the PA. However we don't consider such a scenario as the extender driver is running Linux kernel that always operates with the MMU on (preciesely after configuring translation tables and turnning the MMU on that happens early on).
Such a mapping as described above is Static that is must be set upfront. Typically, the windows are a scarce resource, are in a low number that doesn't allow to address the whole FPGA space. Therefore to address the whole range they must be used on-demand. The on-demand takes adavantage of MMU aborts falling to a Synchronous exception, one of the four the A53 takes. 

The A53 defines two translation regimes, el0 (el - exception level), and el1, referred to typically as user- and kernel-space translation tables. The aborts at each are taken differently hence the ASE works differently at each.

## Window Management

Despite the differences at the levels the common part is window management. The windows are placed on either of the two lists, free or allocated. At start the driver populates the free list with the windows described from within the device-tree. When a mapping request comes in a window is poped from the free list and pushed onto the allocated list. If the free list gets exhausted a window is re-claimed from the allocated list by FIFO order. Such an alogorithm must be reckoned the most simplistic and for anything beyond the Proof Of Concept a more sophisticated shall be sought. A good examples might be found in the page management part of the Linux kernel.

## MMU aborts from el0

## MMU aborts from el1

Take the extender trace call, `extender_trace_call():include/linux/intel_extender.h`, printing the trace call and stab it in the extender fault handler `intel_extender_el1_fault():drivers/misc/intel_extender.c`. Invoke a memtest then [link], a facility writing and reading the four FPGA RAMs available, `echo 1000 > /dev/extender_memtest_device`. You should be presented then with a trace call like this:

```text
1: intel_extender_el1_fault+0xa4/0x41c     
2: do_translation_fault+0x64/0x100         
3: do_mem_abort+0x54/0xb0                  
4: el1_da+0x1c/0x90                        
5: intel_extender_do_memtest+0x90/0x100    
```

What is happening there is `intel_extender_do_memtest` writes (and reads) at some RAM addresses that aren't mappep. That results in the CPU taking the fault exception `el1_da` in (el1 - exception level 1, da - data abort) and after some the fault handler `intel_extender_el1_fault` takes in. Throughout it we:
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

We decided the most promesing candidate we can take off the great chunk memory is the VMALLOC area,  for the large space it has (~93TB) and the similar machanisms/routines used around it (it is where ioremap goes to, our mapper is based on that). We take 64TB out of it leaving ~29TB to the VMALLOC. Please find the details of the reservation in `arch/arm64/include/asm/intel_extender_map.h`.

From a different angle, the available system space, under the assumptions of above, is 512 * PGDs (Page Global Directories). Each PGD entry spans over a 512G range giving all together 256TB. We take out 128 PGDs, that is 64TB. So we take one third of it - quite a lot :smile:. TODO: check what is the typical occupancy of the VMALLOC area and if the VMALLOC is going to be affected by the change. Answering from experimenting to date for a few months - the system should not be affected.

![Inline image](/images/el1_extender_map_area.png)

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

So far so good but here is a thing that comes - we are required to take the MMU abort exception in (and do the mapping) from within the hard irq context. Since the MMU the Linux kernel hasn't had such a requirement and as such isn't designed to do so. The hard irq context the extender to map the pages from within consequences that all the sleeping locks throughout the mapping path must be replaced with non-sleeping one, that is any mutex, semaphore with the spin lock. This in fact led into creatiuon of the dedicated mapper and unmapper. Please see the details in 

```text
/* Pass on extra data to the child/ren */                                  
static const struct of_dev_auxdata intel_extender_auxdata[] = {            
        OF_DEV_AUXDATA("intel,extender-client", 0, NULL, &great_virt_area),
        /* put here all the extender clients */                            
        { /* sentinel */ },                                                
};  
ret = of_platform_populate(extender->dev->of_node, NULL,          
                           intel_extender_auxdata, extender->dev);
```

Then a client driver receives the area from
```text
void __iomem *base = *(void __iomem **)(&pdev->dev)->platform_data;                   
```
## Checking what area is mapped and were mapped before

The driver maintains two lists, "mapped" and "unmapped", one with the area currently mapped and the other with the areas mapped before respectively. The lists always show the start address/es of the area/s.

```text
d=`find /sys/devices/platform -name "*extender"`; cd $d; ar=(el*)
for list in ${ar[@]}; do echo "$list > $(cat $list)"; done
```
may result in  
```text
mapped > ffff808040000000  
unmapped > ffff800040000000 ffff804040000000  
```


References:  
[1] ARM® Architecture Reference Manual ARMv8, for ARMv8-A architecture profile
[2] 
