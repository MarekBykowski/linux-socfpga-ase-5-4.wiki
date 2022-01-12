[**HOME**](Home) » PoC phase-2

## Requirements

PoC phase-2 work plan should scope over:  
                                                                                                 
[Do it 'all' auto aka transparently for the user from both EL0 and EL1](Do-it-all-auto)  
[Support interrupt context in addition to process context](Interrupt-context)  
[Remove the smp issue](Remove-concurrency-issue)  
[Re-work the ioremap()](Re-work-ioremap)

## Agreed plan

1. Remove the cuncurrent error
2. Support hard (IRQ) context
3. Implement ASE around the EL0 space  
3.1. Dedicate separate ASE windows to EL1 and EL0 and implement  
4. Merge EL1 that already inplace ith EL0