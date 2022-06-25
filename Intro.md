[**HOME**](Home) » Intro  

[Build Intructions](Build Instructions)

# Overview

This repository contains the port of Linux kernel to Agilex. The main feature of this port is a windowed controller Address Span Extender, in short ASE or sometime referred to as extender.

What the ASE is?

The ASE device (Intel’s FPGA IP) allows to access a larger addres map than the width of the address signals allow. That is for example, if the bridge is 32-bit and the FPGA address range is 512 GB then the host can access only 4G from within the FPGA address space. However if you implement the ASE between the host and FPGA than you can dynamically map the 4 GB window to any area of the FPGA address space. In addition the large window can be broken down to sub-widowns/multiple-windows with each dynamically mapping to any area of the FPGA.

From the high level view the goal of the work is nicely described by Kris Chaplin at kris.chaplin@intel.com *We have an ARM Cortex-A53-based device that has a bridge to custom FPGA logic with a limited address span, and we are looking to address more range than this bridge has capacity for in a way that is transparent to the operating system, or more specific a set of device drivers in the OS that cannot/will not be modified.*  

![Inline image](/images/ase-overview.png)

As seen from the figure above the two sub-regions of A53 are mapped to two sub-spaces of FPGA. Virt. Addr. of Memory 1 is mapped by means of MMU (Memory Management Unit) to the fixed Phys. Addr. of the window 1. The ASE in turn, doing the similar job to MMU in some, maps the window 1 to the FPGA Memory 1. Mapping the Virt. Addr. of Memory 2 from CPU to FPGA follows the same path along.

NOTE: Generally MMU for Cortex-A53 can be disabled (such as immidiately after reset), then the memory takes the default type, that is all data accesses are Device Type Memory, all instruction fetches are treated as cacheable, all addresses have read/write access and are executable. However we don't consider such a scenario as the extender driver is running Linux kernel and Linux kernel always operates with the MMU on (not at the start but after configuring translation tables and turnning the MMU on).

## Algorithm design  

Such a mapping as described above is Static that is must be set upfront. Typically the windows are a scarce resource. that is are in a number that doesn't allow to address the whole FPGA space. Therefore to address the whole range they must be used on-demand, that is used when needed and released when not needed or even when in use but with the mapping request coming. And this is briefly what the extender driver do:
- it maps the windows on demand. To address that it uses a feature of the MMU, namely MMU aborts exception, a Synchronous one, one of the four the A53 has,
- it manages the windows by placing them on the two list, free and allocated and by moving the windows around. This must be reckoned the most simlistic algorithm. For anything beyond the Proof Of Concept a more sophisticated will be sought. A good reference for such algorithms could the page management from within Linux kernel.

As the A53 defines two translation regimes, el0 (el - exception level), referred to typically as user-space page tabes and el1 referred to as kernel-space translation tables, and imposes different requirements on each, el0 and el1 MMU aborts are handled differently, as the faults with the extender.

### MMU aborts from el0

### MMU aborts from el1

## Maximum range of VA 

If EL1 is in aarch64 execution state (address translation system used then is VMSAv8-64), 48 bit VA size, translation granule size of 4KB, then we have ~93TB space available for extender in the VMALLOC area shared with other system uses (TODO: check what is the typical occupancy of the VMALLOC area).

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
                                                                                          
## How to find the extender great area

Reserving the great virt. area for the extender (get_vm_area() below) may return a varying VA start addr from VMALLOC_START  through VMALLOC_END from one to another system use. It does it by searching the Red-black Trees (rbtree) satisfying contiguity in the area and a size requested.

```text
/**                                                                
 * get_vm_area - reserve a contiguous kernel virtual area          
 * @size:        size of the area                                  
 * @flags:       %VM_IOREMAP for I/O mappings or VM_ALLOC          
 *                                                                 
 * Search an area of @size in the kernel virtual mapping area,     
 * and reserved it for out purposes.  Returns the area descriptor  
 * on success or %NULL on failure.                                 
 *                                                                 
 * Return: the area descriptor on success or %NULL on failure.     
 */    
```

If the great virt. area start addr returned is to be fixed, so that it is system determined (Kconfig entry, preprocessor Macro), modifications to Linux kernel code are necessary.  

If the varying is accepted an option exercised here is to populate the client device with the great virt. area in the platform_data variable.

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

Other options are available as well. Pass it throught the global static variable, examples of which may also be found across the Linux kernel.  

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
