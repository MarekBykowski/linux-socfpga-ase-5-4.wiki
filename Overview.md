[**HOME**](Home) » Overview

The ASE device (Intel’s FPGA IP) allows to access a larger address map than the width of the address signals allow. For example, if the bridge is 32-bit and the FPGA address range is 512GB then the host can access only 4G from within the FPGA address space. However if you implement the ASE between the host and FPGA than you can dynamically map the 4GB window to any area of the FPGA address space. In addition the rather large 4GB window can be broken down to sub-windows/multiple-windows with each dynamically mapping to any area of the FPGA.

The goal of the driver's operation is nicely described by Kris Chaplin at kris.chaplin@intel.com *We have an ARM Cortex-A53-based device that has a bridge to custom FPGA logic with a limited address span, and we are looking to address more range than this bridge has capacity for in a way that is transparent to the operating system, or more specific a set of device drivers in the OS that cannot/will not be modified.*  

![Inline image](/images/ase-overview.png)

The figure above shows the two sub-regions (Memory 1 and Memory 2) of Corrtex-A53 (referred to as A53 on occasion) are mapped to the two sub-spaces of FPGA (respective Memories on the right hand side). Virt. Addr. (VA) of A53 is mapped through the means of the Memory Management Unit (MMU) to the (fixed) Phys. Addr. (PA) of the ASE window. The ASE window in turn is mapped (steered) to the FPGA Memory via ASE.

Such a mapping as described above is Static that is must be set upfront. Typically, the windows are a scarce resource, are in a low number that doesn't allow to address the whole FPGA space. To overcome the limitation the windows must be used on-demand. The on-demand takes advantage of MMU aborts falling to a Synchronous exception, one of the four on the A53 ARMv8-A architecture, and resolving them in an exception handler associated with the aborts.

NOTE: Generally MMU for Cortex-A53 can be disabled (such as immediately after reset), then it takes identity mapping, that is the VA is the same as the PA. However we don't consider such a scenario as the extender driver is running Linux kernel that always runs with the MMU on (precisely early on after configuring translation tables and turning the MMU on).