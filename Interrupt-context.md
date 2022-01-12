As a result implement probably only non-blocking/non-sleeping locks but things are more complicated than it. Typically one register an irq handler with
```
int request_threaded_irq(unsigned int irq, irq_handler_t handler,           
                        irq_handler_t thread_fn, unsigned long irqflags,   
                        const char *devname, void *dev_id)
```
handler is called ```in_irq()``` aka in hard (IRQ) context, whereas thread_fn in ```in_task()``` aka in task/processes context.

If it is sought to run from within thread_fn then we can treat everything as if we are not ```in_irq``` and requirements are relaxed.