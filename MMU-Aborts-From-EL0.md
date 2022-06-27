[**HOME**](Home) » [**Implementation In Detail**](Implementation-In-Detail) » MMU aborts from el0

Unfortunately the integration of the extender fault handler for el0 is rather individual, case by case, though the principles are the same. We have here two cases the el0 fault handler has been integrated shown below. The extender driver typically registers the mmap, a handler 

# devmem

The extender has been integrated into /dev/mem device types (drivers/char/mem.c) used to access areas of physical memory. As the /dev/mem allows to access the whole physical memory the system has, the /dev/intel_extender device (as we named it after the extender) allows to access the whole FPGA adress space.

To use the /dev/intel_extender we have created a user-space app https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities/-/blob/master/extender_el0/devmem.c. that opens the device file and creates a new mapping in the virtual address space of itself.

```text
fd = open(/dev/intel_extender,...);
mmap(NULL, 0x1000 /*length*/, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0x20_0000_0000 /*offset*/);
```  

However let me recall it doesn't map anything yet, it only creates the vma space the phuscial address of the FPGA will be mapped to. For that we have registered the mmap handler 

```text
const struct file_operations __maybe_unused intel_extender_el0_fops = {
        .mmap           = mmap_intel_extender_el0,
```  

in which we have installed a pagefault handler `intel_extender_el0_fault()`

```text
const struct vm_operations_struct intel_extender_el0_ops = {  
        /* pagefault handler */                               
        .fault = intel_extender_el0_fault,                    
};     
```                                                       
                                                              
The `intel_extender_el0_fault()` will be invoked when the MMU abort comes in.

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
