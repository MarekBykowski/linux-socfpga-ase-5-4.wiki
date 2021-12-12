# Introduction
The PCI Express reference design has a number of features used to test and debug the Address Span Extender hardware and software solution.

# Hardware
The hardware design is based around a Stratix 10 SoC development kit.  This kit was chosen as it has a working reference PCI Express design, which dramatically reduces the amount of time needed to get the reference up and running.  Otherwise an Agilex development board would have been used.

The design has the following major components:
* Quad Core Cortex A53 base design with normal expected peripherals and DDR memory
* Debug access via JTAG for connection with ARM DS debugger
* AXI address span extender with 32 windows connected to H2F bridge interface 

Behind the AXI address span extender, the following components are connected:
* PCI Express Root port, and associated logic, including MSI interface, and On-chip RAM
* Four on-chip RAM interfaces to allow testing of multi CPU cores independently accessing 4 separate addressable areas

On the lightweight bus, the following additional IP are available
* Timer with IRQ connection to HPS


# Software
In order for the system to boot up successfully, a default address map is needed for devices on the other side of the address span extender.  To allow the system to work without ASE steering, an application in u-boot is used to configure the address span extender as a passthrough on each window.