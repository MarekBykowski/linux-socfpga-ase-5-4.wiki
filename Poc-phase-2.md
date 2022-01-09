[**HOME**](Home) » PoC phase-2

## ASE PoC phase 2 work plan  

The work should scope over:                                                                                                       
1. Do it 'all' auto aka transparently from the user both at EL0 and EL1. Run the feasibility study
2. Support interrupt context in addition to process context. As a result implement probably only non-blocking/non-sleeping locks
3. Remove the smp issue
4. Re-work the ioremap() family to intercept the calls addressing ASE so that the drivers using the ASE transparently

## 1. Do it 'all' auto aka transparently from the user both at EL0 and EL1

This is considered the most critical part of it all. After exercising some I do belive we can satisfy it. It should work as follows. EL0 will implement the same/similar scheme to the EL1 already in place. For it to work on the both levels changes on one level will be followed by the changes on the other level, namely ttbr1 will follow ttrb0, and ttbr0 - ttbr1. The idea is that the EL0 virt addr and the EL1 virt addr will map to the same phys addr the ASE drives the FPGA address respectively to. To satisfy that there will be a great virt area created per-level spaning over the size of the FPGA fabric. An offset off that area will be an indicator what offset off the FPGA fabric the ASE is to steer. The critical part will be to sync/imply the changes made to one area to the other. 

TODO place a figure

Getting down to the gist... I have created a git branch within this repo (TODO give name and link of the branch) where I put together a couple of programs excercising some.