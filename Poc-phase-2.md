[**HOME**](Home) » PoC phase-2

## Requirements
                                                                                                 
[Do it 'all' auto aka transparently for the user from both EL0 and EL1](Do-it-all-auto)  
[Support interrupt context in addition to process context](Interrupt-context)  
[Remove the smp issue](Remove-concurrency-issue)  
[Re-work the ioremap()](Re-work-ioremap)

## Agreed plan

1. Fix the concurrent error  
2. Support hard (IRQ) context  
4. Re-write ioremap() so that it intercepts the calls to ASE and leaves out all the remaining for having them differently handled  
4. Implement ASE around the EL0 space  
4.1. Dedicate separate ASE windows to EL1 and EL0 and implement  
5. Merge/sync EL1 that already in place with EL0  

Somewhwere along we will have implement the management of the multiple windows.