[**HOME**](Home) » Overview

# Overview

This repository contains the port of Linux kernel to Agilex. The main feature of this port is a windowed controller “address span extender”. 

As stated by Kris Chaplin at kris.chaplin@intel.com *We have an ARM Cortex-A53-based device that has a bridge to custom FPGA logic with a limited address span, and we are looking to address more range than this bridge has capacity for in a way that is transparent to the operating system, or more specific a set of device drivers in the OS that cannot/will not be modified.*  

## Algorithm design  

Let us assume we have three sets of addresses to manage: virt and phys addresses (ttbr_el1, note we ignore the user space for now, ttbr_el0) denoted as VA and PA, and the phys address of the FPGA fabric denoted as FPGA in the ASCII diagramming below respectively.  

Assume further we reserve a great area of VA (VA full range) being the size of the FPGA full range. At all times Linux kernel uses a subrange of V from that area. We have then:

#### Case #1:  
If VA used falls into V0-V1 mapped to P0-P1, windowed to F0-F1, F0-F1 from FPGA can be accessed.

```text
|--V0-V1-------| VA full range, but only subrange of V0-V1 mapped to P0-P1  
|---P0-P1------| PA windowed slave, fixed  
|--F0-F1-------| FPGA full range, moving F0-F1 exposed from FPGA  
```

#### Case #2:  
If EL1 uses the VA from V2-V3 not mapped to the PA then an MMU aborts. In the exception of it we map V2-V3 to P0-P1 while releasing V0-V1. The extender window at the same time is steered/moved so that it exposes F2-F3 to P0-P1 moving away from F0-F1.

```text
|--V0-V1--V2-V3-| VA full range, but only subrange of V0-V1 mapped to P0-P1  
|---P0-P1-------| PA windowed slave, fixed  
|--F0-F1--F2-F3-| PA FPGA full range, moving exposure of F0-F1 to F2-F3  
```

Note the identity - VA offset is always the same offset to the PA of the FPGA, as being steered so as needed while the PA of the windowed slave remains unchanged. 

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
                                                                                               
## VMALLOC area
Applying to arm32 not arm64  

<s>

```text
from ./Documentation/arm/memory.rst
MALLOC_START   VMALLOC_END-1   vmalloc() / ioremap() space.                 
                               Memory returned by vmalloc/ioremap will      
                               be dynamically placed in this region.        
                               Machine specific static mappings are also    
                               located here through iotable_init().         
                               VMALLOC_START is based upon the value        
                               of the high_memory variable, and VMALLOC_END 
                               is equal to 0xff800000.                      
```

</s>

## The start address of the great virt. area reserved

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
for d in $(find /sys/devices/ -name "*extender"); do  
echo "mapped > $(cat $d/mapped)"  
echo "unmapped > $(cat $d/unmapped)"  
done  
```
may result in  
```text
mapped > ffff808040000000  
unmapped > ffff800040000000 ffff804040000000  
```
