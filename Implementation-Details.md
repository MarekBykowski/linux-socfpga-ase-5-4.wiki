[**HOME**](Home) » Intro  

# Designing the Intel extender driver  

As the Cortex-A53 defines two translation regimes, el0 (el - exception level), and el1, referred to typically as user- and kernel-space translation tables (or page tables) the aborts at each of the levels are treated diffrently so that the ASE works differently with them. Not to mention the extender with its implementation must fit into the Linux MMU fault system/sub-system, or better phrased, to a set of mechanisms and routines the Linux defines for them, which also holds differences across the levels.

[MMU aborts from el0](MMU Aborts From EL0)  
[MMU aborts from el1](MMU Aborts From EL1)  

Nonetheless, there the common parts and the Window Management is one of them. Read on...

# Window Management

Despite the differences at the levels the common part is window management. The windows are placed on either of the two lists, free or allocated. At start the driver populates the free list with the windows described from within the device-tree. When a mapping request comes in a window is poped from the free list and pushed onto the allocated list. If the free list gets exhausted a window is re-claimed from the allocated list by FIFO order. Such an algorithm must be reckoned the most simplistic and for anything beyond the Proof Of Concept a more sophisticated shall be sought. A good examples of which might be found in the page management part of the Linux kernel.

The above is not utterly true unfortunately. The lists manipulation is common but the windows are divided into the el0 and el1 and have no linkage whatsoever between, that is a window from any of the lists at el0 cannot be migrated to any of the lists at el1 and vice versa. The reason for it is the mapping from el1 supports hard irq context whereas the mapping from el0 does not, the locks then are different. As the locks protect the lists manipulation the windows are on they cannot be used interchangeably by simply moving a window from a free list of el0 to the allocated list from el1. Note though there is no reason such a mechanism cannot be implemented but it would have to take account of the lock characteristics. Again, the good examples of which can be found in the page management part of the Linux kernel (pageout daemon, zone watermarks, etc.) [5].

As of the present state of the implementation the windows taken from the device-tree is divided qually to el1 and el0. Code parts managing it is in `drivers/misc/intel_extender.c`:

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

The extender has been equipped with a facility to inspect what lists the windows are, wethear there are on the free or allocated list at el0 or el1. See https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/linux-socfpga-ase-5-4/-/wikis/User-manual#print-the-windows-on-each-of-the-lists