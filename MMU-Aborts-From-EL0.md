[**HOME**](Home) » [**Implementation In Detail**](Implementation-In-Detail) » MMU aborts from el0

Unfortunately the integration of the extender fault handler for el0 is rather individual, case by case, though the principles are the same. We have here two cases the el0 fault handler has been integrated shown below. The extender driver typically registers the mmap, a handler 

# devmem

The extender has been integrated into /dev/mem device types (drivers/char/mem.c) used to access areas of physical memory. As the /dev/mem allows to access the whole physical memory the system has, the /dev/intel_extender device (as we named it after the extender) allows to access the whole FPGA adress space.

To use the /dev/intel_extender we have created a user-space app https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities/-/blob/master/extender_el0/devmem.c. that opens the device file and creates a new mapping in the virtual address space of the devemem app.

```text
fd = open(/dev/intel_extender,...);
addr = mmap(NULL, 0x1000 /*length*/, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0x20_0000_0000 /*offset*/);
```  

The mmap() syscall invokes svc (supervisor call) causing the CPU to take an svc exception in el1 calling then to `do_mmap():mm/mmap.c`. `do_mmap()` creates a single vma (virtual address space) and calls the mmap handler:

```text
const struct file_operations __maybe_unused intel_extender_el0_fops = {
        .mmap           = mmap_intel_extender_el0,
```  

However, in the handler `mmap_intel_extender_el0()` we don't map anything, we only register a pagefault handler `intel_extender_el0_fault()`

```text
const struct vm_operations_struct intel_extender_el0_ops = {  
        /* pagefault handler */                               
        .fault = intel_extender_el0_fault,                    
};     
```                                                       
                                                             
The pagefault handler `intel_extender_el0_fault()` will be invoked on MMU abort occurance. In there we do the standard, namely map from PA to the vma reserved before, and steer the window to the aporpriate address within the FPGA.

Out if interest, we can iterate over all the vmas of the task with:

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

For knowing anything beyond the above please read the code and comments in `intel_extender_el0_fault():drivers/misc/intel_extender.c`

# rdma
