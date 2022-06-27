[**HOME**](Home) » Intro  

# Designing the Intel extender driver  

As the A53 defines two translation regimes, el0 (el - exception level), and el1, referred to typically as user- and kernel-space translation tables (or page tables) the aborts at each are treated diffrently so that the ASE works with the aborts differently too. Not to mention it must fit with its operation into the Linux MMU fault system/sub-system, or better phrased, to a set of mechanisms and routines.

[MMU aborts from el0](MMU Aborts From EL0)  
[MMU aborts from el1](MMU Aborts From EL1)  