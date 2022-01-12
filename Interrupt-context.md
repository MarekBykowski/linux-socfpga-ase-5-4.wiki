If it is required the driver supports interrupt context we would probably have to employ only non-blocking/non-sleeping locks but first see it. Typically one registers an irq with
```
int request_threaded_irq(unsigned int irq, irq_handler_t handler,           
                        irq_handler_t thread_fn, unsigned long irqflags,   
                        const char *devname, void *dev_id)
```
handler is called ```in_irq()``` aka in hard (IRQ) context, whereas thread_fn in ```in_task()``` aka in task/processes context.

Hard context is set in ```handle irq -> kernel/irq/irqdesc.c -> irq_enter -> preempt_count_add(HARDIRQ_OFFSET)``` and released upon ```irq_exit```.

If it is sought to access FPGA memory from within thread_fn then we can treat everything as if we were not ```in_irq()``` and the requirements are relaxed.

Generally I will be inclined into not doing any 'regular' operations outside of hard context, namely access memory all the more it may lead into setting the page tables and steering the ASE. Differed work, such as thread_fn, but also other mechanisms, eg. work queue, are usually fitted for it. The do well with:  
* allocating a lot of memory
* obtaining a sleep lock (mutex, or sempahore)
* perform block IO operation