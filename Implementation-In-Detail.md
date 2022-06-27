[**HOME**](Home) » Intro  

# What is the ASE? Why is it useful?

The ASE device (Intel’s FPGA IP) allows to access a larger addres map than the width of the address signals allow. That is for example, if the bridge is 32-bit and the FPGA address range is 512 GB then the host can access only 4G from within the FPGA address space. However if you implement the ASE between the host and FPGA than you can dynamically map the 4 GB window to any area of the FPGA address space. In addition the large window can be broken down to sub-widowns/multiple-windows with each dynamically mapping to any area of the FPGA.

From the high level view the goal of the work is nicely described by Kris Chaplin at kris.chaplin@intel.com *We have an ARM Cortex-A53-based device that has a bridge to custom FPGA logic with a limited address span, and we are looking to address more range than this bridge has capacity for in a way that is transparent to the operating system, or more specific a set of device drivers in the OS that cannot/will not be modified.*  

# Designing the Intel extender driver  

![Inline image](/images/ase-overview.png)

The figure above shows the two sub-regions (Memory 1 and Memory 2) of Corrtex-A53 (referred to A53 on occasion) are mapped to two sub-spaces of FPGA (respective Memories on the right hand side). Virt. Addr. of A53 is mapped through the means of the Memory Management Unit (MMU) to the (fixed) Phys. Addr. of the ASE window. The window in turn is mapped to FPGA Memory via ASE.

NOTE: Generally MMU for Cortex-A53 can be disabled (such as immidiately after reset), aka is off, then identity mapping is valid, that is the VA is the same as the PA. However we don't consider such a scenario as the extender driver is running Linux kernel that always operates with the MMU on (preciesely after configuring translation tables and turnning the MMU on that happens early on).
Such a mapping as described above is Static that is must be set upfront. Typically, the windows are a scarce resource, are in a low number that doesn't allow to address the whole FPGA space. Therefore to address the whole range they must be used on-demand. The on-demand takes adavantage of MMU aborts falling to a Synchronous exception, one of the four the A53 takes. 

The A53 defines two translation regimes, el0 (el - exception level), and el1, referred to typically as user- and kernel-space translation tables. The aborts at each of the levels are taken bit differently so does the ASE work to them differently too.

## MMU aborts from el0

Unfortunately the integration of the extender fault handler for el0 is rather individual, case by case, though the principles are the same. We have here two cases the el0 fault handler has been integrated shown below. The extender driver typically registers the mmap, a handler 

### devmem

The integration of the el0 fault to devmem is based on /dev/mem device types (drivers/char/mem.c) used to access areas of physical memory. We extended that driver in which we create and register with the sysfs the extender device /dev/intel_extender. The driver first goes and registers the handler for mmap syscall calling from el0

```text
const struct file_operations __maybe_unused intel_extender_el0_fops = {
        .mmap           = mmap_intel_extender_el0,
```  

Typically the drivers map in the mmap handler the memory (statically) to el0 using `remap_pfn_range()`, but not us. We instead register a pagefault handler `intel_extender_el0_fault()` that when called will resolve the fault, map from VA to PA in the page tables of el0 and steer the window to the FPGA. For the driver to get called an el0 counterpart app must be created [link]. 

The mmap syscall calls svc (supervisor call), causing the CPU taking a Sync exception in el1 and invoking `do_mmap():mm/mmap.c` handler. It creates there a single vma (virtual memory area) after which we return. Note the chain task_struct->mm->vma, where task_struct is a structure repesenting the el0 app. There may be tens of vmas. To print all of them you can use

```text
fd = open(/dev/intel_extender,...);
mmap(NULL, length, PROT_READ | PROT_WRITE, MAP_SHARED, fd, offset);
```  
where the offset is the FPGA addr to map from, and the length the length of the mapping.

From vmf to task (struct task_struct): vmf->vma->vm_mm->owner.       
Also this is true: vmf->vma->vm_mm->owner = current                  
                                                                     
From task struct to all of the vma's of the task:                    
task->mm->mmap (struct vm_area_struct) and iteration through:        
                                                                     
Eg.                                                                  
     mm = task->mm;                                                  
     for (vma = mm->mmap; vma; vma = vma->vm_next)                   
                                                                     
The mm (vm_mm from vmf) is referred to as a memory descriptor        
(struct mm_struct) all the vma's belong to. Note vma's belong to     
mm, and mm in turn is part of the task structure (referred to        
as process descriptor).                                              
                                                                     
In reclaiming a window we need to take into account that the window  
being reclaimed may be currently in possession of another task, or that
another task exited leaving the window 'orphaned', aka it is not used
despite being allocated (being on the allocated_list).               
                                                                     
What we do to address the above is: we store the mm vma allocating   
a window belongs to (vmf->vma->vm_mm). Later when reclaiming         
a window we find the vma holding the address based on mm and         
'zap' the page entries. By it the vma remains but the mapping        
for it is torn down. Then if a task with the window reclaimed        
accesses it faults again and goes again the steps up to it was       
before, namely resolves the fault, allocates and steers for          
the window.                                                          
                                                                     


### rdma

## MMU aborts from el1

Take the extender trace call, `extender_trace_call():include/linux/intel_extender.h`, printing the trace call and stab it in the extender fault handler `intel_extender_el1_fault():drivers/misc/intel_extender.c`. Invoke a memtest then [link], a facility writing and reading the four FPGA RAMs available, `echo 1000 > /dev/extender_memtest_device`. You should be presented then with a trace call like this:

```text
1: intel_extender_el1_fault+0xa4/0x41c     
2: do_translation_fault+0x64/0x100         
3: do_mem_abort+0x54/0xb0                  
4: el1_da+0x1c/0x90                        
5: intel_extender_do_memtest+0x90/0x100    
```

What is happening there is `intel_extender_do_memtest` writes (and reads) at some RAM addresses that aren't mappep. That results the CPU taking the fault exception in el1 `el1_da` (el1 - exception level 1, da - data abort) and after some the fault handler `intel_extender_el1_fault` takes in. Throughout it we:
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

So far so good but here is a thing that comes - we are required to take the MMU abort exception (and do the mapping) from within the hard irq context, that is in plain English when the irq handler runs. Since the MMU the Linux kernel hasn't had such a requirement and as such isn't designed to do so. The hard irq context the extender to map the pages from mandates that all the sleeping locks throughout the mapping along must be replaced with the non-sleeping one, that is any mutex, and semaphore with the spin lock. That in fact led into creation of the dedicated mapper and unmapper for the extender. Please see the details of it in `arch/arm64/mm/intel_extender.c`.

## Window Management

Despite the differences at the levels the common part is window management. The windows are placed on either of the two lists, free or allocated. At start the driver populates the free list with the windows described from within the device-tree. When a mapping request comes in a window is poped from the free list and pushed onto the allocated list. If the free list gets exhausted a window is re-claimed from the allocated list by FIFO order. Such an alogorithm must be reckoned the most simplistic and for anything beyond the Proof Of Concept a more sophisticated shall be sought. A good examples might be found in the page management part of the Linux kernel.

The above is not utterly true unfortunately. The lists manipulation is common but the windows are devided into the el0 and el1 and have no linkage whatsever, that is a window from any of the lists at el0 cannot be migrated to any of the lists at el1 and vice versa. The reason for it is the mapping from el1 supports hard irq context wheras the mapping from el0 does not, the locks then are different. As the locks protect the lists manipulation the windows are on they cannot be used interchangably by simply moving a window from a free list of el0 to the allocated list from el1. Note though there is no reason such a machanism cannot be implemented but it would have to take account of the lock characteristics. Again, the good examples of which can be found in the page management part of the Linux kernel [5].

Currently the widnows taken from the device-tree is devided qually to el1 and el0. Code parts managing it is in `drivers/misc/intel_extender.c`:
```text
if (curr_window < num_of_windows / 2) {                    
        dev_dbg(extender->dev, "add win%d to el1\n",       
                win->win_num);                             
        list_add(&win->list, &extender->el1.free_list);    
} else {                                                   
        dev_dbg(extender->dev, "add win%d to el0\n",       
                win->win_num);                             
        list_add(&win->list, &extender->el0.free_list);    
}
```

## Print the windows on each of the lists

The driver maintains two lists for each level (el), the allocated and free, giving the four lists all together. To see what windows are on what lists you can run:

```text
d=`find /sys/devices/platform -name "*extender"`; cd $d; ar=(el*)
for list in ${ar[@]}; do echo "$list > $(cat $list)"; done
```
A sample output can be:

```text
el0_allocated > 
el0_free > 16:2010000000 17:2011000000 18:2012000000 19:2013000000 20:2014000000 21:2015000000 22:2016000000 23:2017000000 24:2018000000 25:2019000000 26:201a000000 27:201b000000 28:201c000000 29:201d000000 30:201e000000 31:201f000000 
el1_allocated > 0:2000000000 1:2001000000 2:2002000000 3:2003000000 
el1_free > 4:2004000000 5:2005000000 6:2006000000 7:2007000000 8:2008000000 9:2009000000 10:200a000000 11:200b000000 12:200c000000 13:200d000000 14:200e000000 15:200f000000 
```
The windows are printed by its number (each window get a unique number at population time) and the address they are at, namely xx:yy_yyyy_yyyy.