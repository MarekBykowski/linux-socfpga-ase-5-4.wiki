To run the simultaneous memory test example, at a shell of the target, run the following command:

```
echo 0000 > /dev/extender_memtest_device
     ^^^^
     |||\------ CPU3
     ||\------- CPU2
     |\-------- CPU1
     \--------- CPU0
```

replace a 0 with a 1 for each of the entries to run a memtest on that core - for example, to run just one memtest:

```
# echo 1000 > /dev/extender_memtest_device
[ 8399.897630] Write: 1 0 0 0
[ 8399.900377] Memtest - Processor 0 Base ffff800040000000 Offset 2000000000 Len 1000
[ 8401.249441] Processor 0 - 0 errors
```

to run two:
```
# echo 1100 > /dev/extender_memtest_device
[ 8417.003328] Write: 1 1 0 0
[ 8417.006099] Memtest - Processor 1 Base ffff800040000000 Offset 4000000000 Len 1000
[ 8417.006103] Memtest - Processor 0 Base ffff800040000000 Offset 2000000000 Len 1000
[ 8418.376221] Processor 0 - 1011712 errors
[ 8418.389781] Processor 1 - 1012091 errors
```

and 3 etc:
```
\# echo 1110 > /dev/extender_memtest_device
[ 8433.442817] Write: 1 1 1 0
[ 8433.445558] Memtest - Processor 1 Base ffff800040000000 Offset 4000000000 Len 1000
[ 8433.445563] Memtest - Processor 0 Base ffff800040000000 Offset 2000000000 Len 1000
[ 8433.445567] Memtest - Processor 2 Base ffff800040000000 Offset 6000000000 Len 1000
[ 8434.837225] Processor 0 - 1005897 errors
[ 8434.843817] Processor 1 - 1017078 errors
# [ 8434.861273] Processor 2 - 994581 errors
```

The device tree entry for the extender memory test software is placed under the extender node, such that it is exposed to the great virtual pointer area for functionality.  The ram_address_space indicates the extended address for each of the memories, along with their sizes:
```
                extender: extender@2080000000 {
                        compatible = "intel,extender";
                        reg = <0x00000020 0x80000000 0x00000000 0x200000>,  /*Address span extender CSR*/
                              <0x00000020 0x00000000 0x00000000 0x04000000>; /*Address span extender windowed slave*/
                        reg-names = "control", "windowed_slave";
                        fpga_address_space = <0x0000000 0x000000000 0x00004000 0x00000000>;

                        extendermemtest0: extendermemtest0 {
                                compatible = "intel,extender-memtest";
                                ram_address_space = <0x00000020 0x00000000 0x00000000 0x1000>,
                                <0x00000040 0x00000000 0x00000000 0x1000>,
                                <0x00000060 0x00000000 0x00000000 0x1000>,
                                <0x00000080 0x00000000 0x00000000 0x1000>;
                                interrupt-parent = <&intc>;
                                interrupts = <0 40 4>;
                        };
                };

```

The memory tests are setup in a way to assist with signal tap debug.  Each CPU is "bonded" to an on-chip memory, and the write transactions have the CPU ID set into the MSBs of the data bus.  In this way, triggers can be setup in signal TAP to capture illegal events, where - for example, a transaction that should be aimed at one RAM is actually steered to the wrong one.

```
                write_value = (processor_id) << 28;
                base += extender_memtest->ramtest_base_address[processor_id];

                for(lp2=0;lp2<1000;lp2++){
                        for (lp=0 ; lp < 0x1000;lp+=4)
                                writel(write_value+lp, base+lp);

                        for (lp=0 ; lp < 0x1000;lp+=4){
                                if (readl(base+lp) != write_value+lp) read_error++;
                                writel(0, base+lp);
                        }
                }
                pr_info("Processor %d - %d errors\n",processor_id, read_error);
```

| CPU  | Bonded RAM | Data Write MSB |
|------|------------|----------------|
| 0    | Low Ram    | 0xxx_xxxx      |
| 1    | Mid Ram    | 1xxx_xxxx      |
| 2    | High Ram   | 2xxx_xxxx      |
| 3    | Top Ram    | 3xxx_xxxx      |

So in the case of CPU 2 writing in CPU3's ram, this can be seen by triggering a write data of 0x2XXX_XXXX onto the top RAM:

[[/images/sigtap_trigger_error.jpg|align=center]]
