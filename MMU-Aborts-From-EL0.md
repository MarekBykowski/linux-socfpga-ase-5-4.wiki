[**HOME**](Home) » [**Implementation In Detail**](Implementation-In-Detail) » MMU aborts from el0

Unfortunately the integration of the extender fault handler for el0 is rather individual, case by case, though the principles are the same. We have here two cases the el0 fault handler has been integrated shown below. The extender driver typically registers the mmap, a handler 

# devmem

The extender has been integrated into /dev/mem device types (drivers/char/mem.c) used to access areas of physical memory. The extender device /dev/intel_extender has been created and the mmap handler registered

```text
const struct file_operations __maybe_unused intel_extender_el0_fops = {
        .mmap           = mmap_intel_extender_el0,
```  

Typically the drivers map (statically) the memory to el0 using `remap_pfn_range()` (or families), but not with us. We instead only register a pagefault handler `intel_extender_el0_fault()` in the mmap handler that will map and steer the window on the pagefault occurance.

The mmap syscall calls svc (supervisor call) causes the CPU to take an abort exception in el1 and invoke `do_mmap():mm/mmap.c` handler. While there it creates a single vma (virtual memory area) and calls the mmap handler. As we (as mentioned before) don't map the memory there we end up only with the virtual area reserved the pagefault handler will map the physical address to when the fault arises.

Out if interest, it is easy to iterate over all the vmas of the task with:

```text
struct task_struct *task = current;                                                 
struct vm_area_struct *vma;                                                         
struct mm_struct *mm;                                                               
int count = 0;                                                                      
                                                                                    
mm = task->mm;                                                                      
for (vma = mm->mmap; vma; vma = vma->vm_next)                                       
        dev_dbg(extender->dev, "vma number %d: start at %016lx ends at %016lx\n",   
                ++count, vma->vm_start, vma->vm_end);                               

```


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
                                                                     


# rdma
