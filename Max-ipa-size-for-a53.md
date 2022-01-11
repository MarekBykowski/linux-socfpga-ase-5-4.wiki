> I kindly ask you to assist me in the problem I recently encountered working with a two-stage translation on Cortex-A53.
> 
> The question is about the feasibility of having the IPA address size over 40 bits for the processor, say 44 bits IPA size.
> 
> Details:
> I have a Linux kernel with a config CONFIG_ARM64_VA_BITS=48. I also have a stand-alone hyp (Xen) that supports 40-bits IPA. The PA Cortex-A53 supports is defined as 40-bits (ID_AA64MMFR0_EL1.PARange: 0b0010, 40 bits, 1 TB).

Correct.

> I wanted to change the configuration so that I have VA (48-bits)- > IPA (44-bits) -> PA (40-bits) but I'm failing and my suspicion is it is coming from the HW limitation that I wanted to consult with you.

This is an architectural limitation, not a hardware limitation.

The maximum IPA size is constrained by the implemented PA size that is specified by
ID_AA64MMFR0_EL1.PARange. Please see sub-section 'Supported IPA size' in the latest Armv8-A Architecture Reference Manual.

  https://developer.arm.com/documentation/ddi0487/latest/

> What I have tried is tcr_el1.IPA/PA set to 0b100 44 bits, 16TB at Linux kernel and vtcr_el2.tosz to 0x14, vtcr_el2.sl0 to 0b10, start at level 1 at Xen. Then I do the two-stage mapping IPA to VA (VA=ioremap(IPA: 0x100_0000_0000, PAGE_SIZE), then PA to IPA at the Hyp level, map_regions_p2mt(IPA: 0x100_0000_0000, PAGE_SIZE, PA: 0x1000_0000, attributes). And when I try to load/store to the address (VA) the CPU hangs.
> 
> The "mmu memory-map EL1N_S1" and "mmu memory-map ELN1_S2" in the arm ds shows the mapping is successful, but reading/writing to it fails, eg. x/1 EL1N:VA. Same form the Linux kernel.
> 
> Apology for the the routines from Linux kernel and Xen that are separate to the CPU opration and you don't have to be familiar with but my goal was to be as precise as possible.
> 
> I also got to the following (from ID032515 ARM TRM) that would hypothesis my theory it is HW limitation.
> 
> "Supported IPA size
> For the Non-secure EL1&0 translation regime, the maximum IPA size is the maximum input address size for the
> second stage of translation, that must be specified by VTCR_EL2.T0SZ, see Input address size on page D4-1734.
> This value is constrained by the implemented PA size that is specified by ID_AA64MMFR0_EL1.PARange"

As you have correctly observed, the effective minimum value that can be programmed into VTCR_EL2.T0SZ on the Cortex-A53 is 24, which equates to a 40-bt IPA. 

![Inline Image](/images/ipa_size.png)  

Kind regards
Luke Dare
Arm Partner Enablement Group