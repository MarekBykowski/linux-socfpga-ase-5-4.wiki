[**HOME**](Home) » [**Implementation Details**](Implementation-Details) » MMU aborts from el0

Unfortunately the integration of the extender fault handler for el0 is rather individual, case by case, though the same principles are behind, namely we reserve the virtual space the physical address will be mapped to, we don't map anything upfront and install a pagefault handler. The page fault is thrown, catched, and resolved by the pagefault handler by means of mapping from the PA of the window to VA reserved and then the ASE controls steer the window to the appropriate FPGA address. We have here two cases, devmem and rdma, the extender integration around them is described below in detail.

# devmem

The extender has been integrated into /dev/mem device types (drivers/char/mem.c) used to access areas of physical memory. As the /dev/mem allows to access the whole physical memory the system has, the /dev/intel_extender device (as we named the device after the extender) allows to access the whole FPGA address space.

To use the /dev/intel_extender we have created a user-space app https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities/-/blob/master/extender_el0/devmem.c. that opens the device file and creates a new mapping in the virtual address space of the devemem app.

```text
fd = open(/dev/intel_extender,...);
addr = mmap(NULL, 0x1000 /*length*/, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0x20_0000_0000 /*offset*/);
```  

The mmap() syscall invokes svc (supervisor call) causing the CPU to take an svc (Supervisor Call) exception in el1 and calls then to the respective handler `do_mmap():mm/mmap.c`. `do_mmap()` creates a single vma (virtual address space) and calls the mmap handler:

```text
const struct file_operations __maybe_unused intel_extender_el0_fops = {
        .mmap           = mmap_intel_extender_el0,
```  

Typically, the drivers in the handler map from PA to VA using `remap_pfn_range()`, however not us. We instead only register a pagefault handler `intel_extender_el0_fault()` in the handler `mmap_intel_extender_el0()` 

```text
const struct vm_operations_struct intel_extender_el0_ops = {  
        /* pagefault handler */                               
        .fault = intel_extender_el0_fault,                    
};     
```                                                       
                                                             
When the fault arises the pagefault handler `intel_extender_el0_fault()` will be invoked resolving the fault.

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

Also note, becase with the /dev/intel_extender device we target to access the whole FPGA area there is no device-tree required and used by the driver.

For knowing anything beyond the above please read the code and comments in `intel_extender_el0_fault():drivers/misc/intel_extender.c`

# rdma

Integration of the extender driver around rdma took literaly a few lines:

```text
diff --git a/drivers/infiniband/core/uverbs_main.c b/drivers/infiniband/core/uverbs_main.c
index adb08c3fc085..da5f9596d6cc 100644
--- a/drivers/infiniband/core/uverbs_main.c
+++ b/drivers/infiniband/core/uverbs_main.c
@@ -57,6 +57,8 @@
 #include "core_priv.h"
 #include "rdma_core.h"
 
+#include <linux/intel_extender.h>
+
 MODULE_AUTHOR("Roland Dreier");
 MODULE_DESCRIPTION("InfiniBand userspace verbs access");
 MODULE_LICENSE("Dual BSD/GPL");
@@ -926,7 +928,11 @@ static vm_fault_t rdma_umap_fault(struct vm_fault *vmf)
 static const struct vm_operations_struct rdma_umap_ops = {
        .open = rdma_umap_open,
        .close = rdma_umap_close,
+#if IS_ENABLED(CONFIG_INTEL_EXTENDER)
+       .fault = intel_extender_el0_fault,
+#else
        .fault = rdma_umap_fault,
+#endif
 };
 
 /*
@@ -957,14 +963,22 @@ int rdma_user_mmap_io(struct ib_ucontext *ucontext, struct vm_area_struct *vma,
                return -ENOMEM;
 
        vma->vm_page_prot = prot;
+
        if (io_remap_pfn_range(vma, vma->vm_start, pfn, size, prot)) {
                kfree(priv);
                return -EAGAIN;
        }
 
+       /*
+        * Where (to hell) am I to store the pfn I map the VA to in the
+        * pagefault handler? It seems a good place.
+        */
+       vma->vm_pgoff = pfn;
        rdma_umap_priv_init(priv, vma);
+
        return 0;
 }
+
 EXPORT_SYMBOL(rdma_user_mmap_io);
 
 void uverbs_user_mmap_disassociate(struct ib_uverbs_file *ufile)
```

What is happening above we simply replaced a pagfault handler from the original the RDMA had to ours. Note, the original handler served a situation in which the PCIe memory is zapped when the device gets hot unplugged. Read on a comment from the source file:

*"When the device is hot-unplugged we 'zap' the mmaps in user space to point to the zero page and allow the hot unplug to proceed. This is necessary for cases like PCI physical hot unplug as the actual BAR 
memory may vanish after this and access to it from userspace could MCE."*

By swapping the handlers to ours we literally discarded the feature above.

It also takes advantage of the upper nibble signalization (https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/linux-socfpga-ase-5-4/-/wikis/MMU-Aborts-From-EL1#signalization-of-the-fpga-area-to-the-extender). 

```text
diff --git a/mm/memory.c b/mm/memory.c
index c432e7c76445..74990fec3f9e 100644
--- a/mm/memory.c
+++ b/mm/memory.c
@@ -80,6 +80,8 @@
 #include <asm/tlbflush.h>
 #include <asm/pgtable.h>
 
+#include <linux/intel_extender.h>
+
 #include "internal.h"
 
 #if defined(LAST_CPUPID_NOT_IN_PAGE_FLAGS) && !defined(CONFIG_COMPILE_TEST)
@@ -1913,8 +1915,17 @@ int remap_pfn_range(struct vm_area_struct *vma, unsigned long addr,
        unsigned long end = addr + PAGE_ALIGN(size);
        struct mm_struct *mm = vma->vm_mm;
        unsigned long remap_pfn = pfn;
+       phys_addr_t phys_addr = pfn << PAGE_SHIFT;
        int err;
 
+       if (phys_addr & EXTENDER_PHYS_FLAG_RAISE) {
+               pr_debug("(el0) %s() calling to extender. Intercept!",
+                        __func__);
+               extender_trace_call(3, "vma %px addr %lx pfn %lx size %zx prot %llx\n",
+                                   vma, addr, pfn, size, pgprot_val(prot));
+               return 0;
+       }
+
        /*
         * Physically remapped pages are special. Tell the
         * rest of the world about it:
```
