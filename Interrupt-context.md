If it is required the driver supports interrupt context we would probably have to employ only non-blocking/non-sleeping locks but first think of it. Typically one registers an irq with
```
int request_threaded_irq(unsigned int irq, irq_handler_t handler,           
                        irq_handler_t thread_fn, unsigned long irqflags,   
                        const char *devname, void *dev_id)
```
handler is called ```in_irq()``` aka in hard (IRQ) context, whereas thread_fn in ```in_task()``` aka in task/processes context.

Hard irq is set in ```handle irq -> kernel/irq/irqdesc.c -> irq_enter -> preempt_count_add(HARDIRQ_OFFSET)``` and released upon ```irq_exit```.

If it is sought to access the drvier from within thread_fn then we can treat everything as if we are not ```in_irq()``` and the requirements are relaxed.

Generally I will look for but haven't seen code that drives the HW and sets the page tables in hard irq!!! It sounds like a perfectly fitted job for a differed (BH) mechanism such as thread_fn or workqueue.

Kernel threads and workqueues are perfect fit for such uses as:  
* allocating a lot of memory
* obtaining a sleep lock (mutex, or sempahore)
* perform block IO operation