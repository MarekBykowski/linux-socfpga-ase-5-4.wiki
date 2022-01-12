## Accessing PFPGA mem from hard (IRQ) or task context

If it is required the driver supports interrupt context we would probably have to employ only non-blocking/non-sleeping locks but first see it. Typically one registers an irq with
```
int request_threaded_irq(unsigned int irq, irq_handler_t handler,           
                        irq_handler_t thread_fn, unsigned long irqflags,   
                        const char *devname, void *dev_id)
```
handler is called ```in_irq()``` aka in hard (IRQ) context, whereas thread_fn in ```in_task()``` aka in task/processes context.

Hard context is set in ```handle irq -> kernel/irq/irqdesc.c -> irq_enter -> preempt_count_add(HARDIRQ_OFFSET)``` and released upon ```irq_exit```.

If it is sought to access FPGA memory from within thread_fn then we can treat everything as if we were not ```in_irq()``` and the requirements are relaxed.

Generally I will be inclined into doing any 'regular' operations outside of hard context, namely access memory all the more it may lead into setting the page tables and steering the ASE. Differed work, such as thread_fn, but also other mechanisms, eg. work queue, are usually fitted for it.  

## If MMU fault from hard (IRQ) context

Scnario #1: OS runs at EL1, MMU faults and IRQ takes in
1. Kernel faults for MMU
2. While in fault it does ```inherit_daif``` aka enables irq as the context interrupted was != irq 
3. ASE handler runs, eg. doing the mapping
4. IRQ comes in and MMU faults and we have a race

The only way to work around is to disable the local irq and it must be done in arch/arm64/kernel/entry.S - will have to be careful and assess the benefits over risks.