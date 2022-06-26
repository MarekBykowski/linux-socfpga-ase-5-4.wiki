[**HOME**](Home) » Intro  

[Build Intructions](Build Instructions)

# Overview

This repository contains the port of Linux kernel to Agilex. The main feature of this port is a windowed controller Address Span Extender, in short ASE or sometime referred to as extender.

What the ASE is?

The ASE device (Intel’s FPGA IP) allows to access a larger addres map than the width of the address signals allow. That is for example, if the bridge is 32-bit and the FPGA address range is 512 GB then the host can access only 4G from within the FPGA address space. However if you implement the ASE between the host and FPGA than you can dynamically map the 4 GB window to any area of the FPGA address space. In addition the large window can be broken down to sub-widowns/multiple-windows with each dynamically mapping to any area of the FPGA.

From the high level view the goal of the work is nicely described by Kris Chaplin at kris.chaplin@intel.com *We have an ARM Cortex-A53-based device that has a bridge to custom FPGA logic with a limited address span, and we are looking to address more range than this bridge has capacity for in a way that is transparent to the operating system, or more specific a set of device drivers in the OS that cannot/will not be modified.*  

![Inline image](/images/ase-overview.png)

As seen from the figure above the two sub-regions (Memory 1 and Memory 2) of A53 are mapped to two sub-spaces of FPGA (respective Memories on the right hand side). Virt. Addr. of A53 is mapped through the means of the Memory Management Unit (MMU) to the (fixed) Phys. Addr. of the ASE window. The window in turn is mapped to FPGA Memory via ASE.

NOTE: Generally MMU for Cortex-A53 can be disabled (such as immidiately after reset), aka is off, then identity mapping is valid, that is the VA is the same as the PA. However we don't consider such a scenario as the extender driver is running Linux kernel that always operates with the MMU on (preciesely after configuring translation tables and turnning the MMU on that happens early on).

## Algorithm design  

Such a mapping as described above is Static that is must be set upfront. Typically, the windows are a scarce resource, are in a low number that doesn't allow to address the whole FPGA space. Therefore to address the whole range they must be used on-demand. The on-demand takes adavantage of MMU aborts falling to a Synchronous exception, one of the four the A53 takes. 

As the A53 defines two translation regimes, el0 (el - exception level), and el1, referred to typically as user- and kernel-space translation tables the aborts at each are taken differently does the ASE works differently with them.

The common part though is window management. The windows are placed on either of the two lists, free or allocated. At start the driver populates the free list with the windows described from within the device-tree. When a mapping request comes in a window is poped from the free list and pushed onto the allocated list. If the free list gets exhausted a window is re-claimed from the allocated list by FIFO order. Such an alogorithm must be reckoned the most simplistic one. For anything beyond the Proof Of Concept a more sophisticated one shall be sought.

### MMU aborts from el0

### MMU aborts from el1

Take the extender trace call, `extender_trace_call():include/linux/intel_extender.h`, printing the trace call and stab it in the extender fault handler `intel_extender_el1_fault():drivers/misc/intel_extender.c`. Invoke then a memtest, a facility writing and reading the four FPGA RAMs available with `echo 1000 > /dev/extender_memtest_device` and you should end up with the trace call like that:

```text
1: intel_extender_el1_fault+0xa4/0x41c     
2: do_translation_fault+0x64/0x100         
3: do_mem_abort+0x54/0xb0                  
4: el1_da+0x1c/0x90                        
5: intel_extender_do_memtest+0x90/0x100    
```

What is happening is `intel_extender_do_memtest` loads (and stores) at some RAM address that isn't mapped resuling in the CPU is taking in the fault exception `el1_da` (el1 - exception level 1, da - data abort). Throughout the fault handler `intel_extender_el1_fault` we:
- test whether the faulting address is ours and if so we carry on, if not we return
- take a window
- resolve the fault by mapping from the faulting addr to the PA of the window taken
- steer the window to the FPGA address sought

## How do we know what FPGA to map at?

We reserve the virtual area of the size of the FPGA address space. The offset of the faulting address from the extender map area is the same offset as from the fpga memory. First we map from the faulting addr to the PA of the window selected, then from the window address to the FPGA address being the same offset from the FPGA memory start. As simple as that. Have a look at the address translation shown below.

![Inline image](/images/el1_algorithm.png)

To be able to walk through potentially a large address space of the FPGA first we must reserve a great virtual address space for the extender map area from within the available one. Let us have a look at the memory layout for aarch64 Linux.

```text
from Documentation/arm64/memory.rst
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

The candidate area the part of which to be taken away and assign to the extender was VMALLOC occupying ~93TB of space. We took out 64TB out of leaving yet to VMALLOC ~29TB. See the details of the reservation in `arch/arm64/include/asm/intel_extender_map.h`.

From different angle, the available system space, under the assumptions of above, is 512 * PGDs (Page Global Directories). Each PGD entry spans over a 512G range. We take out 128 PGDs that is 64TB. (TODO: check what is the typical occupancy of the VMALLOC area and if the VMALLOC is going to be affected by the change. Answering from experimenting to date for a few months - the system shouldn't be affected.)

                                                         

![Inline image](/images/el1_extender_map_area.png)

Every FPGA region to be accessed through the extender must be provided in the device-tree. Take the aforementioned memtest app's device-tree node:

```text
extendermemtest0: extendermemtest@802000000000 {                
                        compatible = "intel,extender-memtest";                  
                        reg = <0x00008020 0x00000000 0x00000000 0x1000>,        
                              <0x00008040 0x00000000 0x00000000 0x1000>,        
                              <0x00008060 0x00000000 0x00000000 0x1000>,        
                              <0x00008080 0x00000000 0x00000000 0x1000>;        
                };                                                              
```                                                                                                                                           

It accesses the four FPGA RAMs, each per 'reg' field entry. First RAM spans from 0x0000_8020_0000_0000, sized 0x1000, second from 0x0000_8040_0000_0000, sized 0x1000, etc. but not really. Note 0xxxx_8xxx_xxxx_xxxx, we refer to it as the upper nibble, it is virtual in that that it serves us to signal to the extender that we don't want the real mapping to take place but we want instead the mapping to return early with a virtual address from the extender map area. The mapping proper is done then in the fault handler. The virtual address the extender returns with is calculated as the offset from the FPGA area, eg. if a RAM is from 0x0000_8020_0000_0000, sized 0x1000, the the offset is 0x20_0000_0000. so that the address returned will be the extender area start address EXTENDER_START + that offset. EXETNDER_START through EXTENDER_END are calculated at run time so does the VMALLOC, as being the large chunk of the space taken off the VMALLOC. However, typically they remain the same from system run to run.

                                               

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
