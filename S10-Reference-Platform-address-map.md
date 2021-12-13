# Processor Address map



## ASE-Mapped slaves with default HPS addresses
The u-boot reference gives a default 1:1 mapping such that the ASE Slave window maps directly to the extended address space for the lowest 31 address bits.

|     Slave Name    | Relative BaseAddr | Relative HighAddr | Default HPS BaseAddr | Default HPS HighAddr |
|-------------------|-------------------|-------------------|----------------------|----------------------|
| PCIe OCM          | 0x0000_0000_0000  | 0x0000_0003_FFFF  | 0x8000_0000          | 0x8003_FFFF          |
| PCIe CRA          | 0x0000_0008_0000  | 0x0000_0008_7FFF  | 0x8008_0000          | 0x8008_7FFF          |
| PCIe MSI Vector   | 0x0000_0008_8000  | 0x0000_0008_807F  | 0x8008_8000          | 0x8008_807F          |
| PCIe MSI CSR      | 0x0000_0008_8080  | 0x0000_0008_808F  | 0x8008_8080          | 0x8008_808F          |
| PCIe Perf Counter | 0x0000_0008_80A0  | 0x0000_0008_80BF  | 0x8008_80A0          | 0x8008_80A0          |
| PCIe TXS          | 0x0000_1000_0000  | 0x0000_1FFF_FFFF  | 0x9000_0000          | 0x9FFF_FFFF          |
| PCIe Reconfig     | 0x0000_2000_0000  | 0x0000_201F_FFFF  | 0xA000_0000          | 0xA01F_FFFF          |
| Low RAM           | 0x0020_0000_0000  | 0x0020_0000_0FFF  | Inaccessible         | Inaccessible         |
| Mid RAM           | 0x0040_0000_0000  | 0x0040_0000_0FFF  | Inaccessible         | Inaccessible         |
| High RAM          | 0x0060_0000_0000  | 0x0060_0000_0FFF  | Inaccessible         | Inaccessible         |
| Top RAM           | 0x0080_0000_0000  | 0x0080_0000_0FFF  | Inaccessible         | Inaccessible         |

## LwH2F Bridge peripherals

|     Slave Name     | Bridge BaseAddr | Bridge HighAddr | HPS BaseAddr | HPS HighAddr |
|--------------------|-----------------|-----------------|--------------|--------------|
| System ID          | 0x0000_0000     | 0x0000_0007     | 0xF900_0000  | 0xF900_0007  |
| PCIe Link Stat PIO | 0x0000_0200     | 0x0000_020F     | 0xF900_0200  | 0xF900_020F  |
| ACP CSR            | 0x0000_0210     | 0x0000_0217     | 0xF900_0210  | 0xF900_0217  |
| Button PIO         | 0x0000_1060     | 0x0000_106F     | 0xF900_1060  | 0xF900_106F  |
| Dip Switch PIO     | 0x0000_1070     | 0x0000_107F     | 0xF900_1070  | 0xF900_107F  |
| LED PIO            | 0x0000_1080     | 0x0000_108F     | 0xF900_1080  | 0xF900_108F  |
| Int Latency CTR    | 0x0000_1100     | 0x0000_11FF     | 0xF900_1100  | 0xF900_11FF  |
| Timer              | 0x0000_2000     | 0x0000_201F     | 0xF900_2000  | 0xF900_201F  |

## Address Span Extender CSRs (not through ASE Bridge)

|        Slave Name        |  HPS BaseAddr  |  HPS HighAddr  |
|--------------------------|----------------|----------------|
| ASE Bridge Slave Window  | 0x20_0000_0000 | 0x20_7FFF_FFFF |
| ASE Window 0 Offset Reg  | 0x20_8000_0000 | 0x20_8000_0007 |
| ASE Window 1 Offset Reg  | 0x20_8000_0008 | 0x20_8000_000F |
| ASE Window 2 Offset Reg  | 0x20_8000_0010 | 0x20_8000_0017 |
| ASE Window 3 Offset Reg  | 0x20_8000_0018 | 0x20_8000_001F |
| ASE Window 4 Offset Reg  | 0x20_8000_0020 | 0x20_8000_0027 |
| ASE Window 5 Offset Reg  | 0x20_8000_0028 | 0x20_8000_002F |
| ASE Window 6 Offset Reg  | 0x20_8000_0030 | 0x20_8000_0037 |
| ASE Window 7 Offset Reg  | 0x20_8000_0038 | 0x20_8000_003F |
| ASE Window 8 Offset Reg  | 0x20_8000_0040 | 0x20_8000_0047 |
| ASE Window 9 Offset Reg  | 0x20_8000_0048 | 0x20_8000_004F |
| ASE Window 10 Offset Reg | 0x20_8000_0050 | 0x20_8000_0057 |
| ASE Window 11 Offset Reg | 0x20_8000_0058 | 0x20_8000_005F |
| ASE Window 12 Offset Reg | 0x20_8000_0060 | 0x20_8000_0067 |
| ASE Window 13 Offset Reg | 0x20_8000_0068 | 0x20_8000_006F |
| ASE Window 14 Offset Reg | 0x20_8000_0070 | 0x20_8000_0077 |
| ASE Window 15 Offset Reg | 0x20_8000_0078 | 0x20_8000_007F |
| ASE Window 16 Offset Reg | 0x20_8000_0080 | 0x20_8000_0087 |
| ASE Window 17 Offset Reg | 0x20_8000_0088 | 0x20_8000_008F |
| ASE Window 18 Offset Reg | 0x20_8000_0090 | 0x20_8000_0097 |
| ASE Window 19 Offset Reg | 0x20_8000_0098 | 0x20_8000_009F |
| ASE Window 20 Offset Reg | 0x20_8000_00A0 | 0x20_8000_00A7 |
| ASE Window 21 Offset Reg | 0x20_8000_00A8 | 0x20_8000_00AF |
| ASE Window 22 Offset Reg | 0x20_8000_00B0 | 0x20_8000_00B7 |
| ASE Window 23 Offset Reg | 0x20_8000_00B8 | 0x20_8000_00BF |
| ASE Window 24 Offset Reg | 0x20_8000_00C0 | 0x20_8000_00C7 |
| ASE Window 25 Offset Reg | 0x20_8000_00C8 | 0x20_8000_00CF |
| ASE Window 26 Offset Reg | 0x20_8000_00D0 | 0x20_8000_00D7 |
| ASE Window 27 Offset Reg | 0x20_8000_00D8 | 0x20_8000_00DF |
| ASE Window 28 Offset Reg | 0x20_8000_00E0 | 0x20_8000_00E7 |
| ASE Window 29 Offset Reg | 0x20_8000_00E8 | 0x20_8000_00EF |
| ASE Window 30 Offset Reg | 0x20_8000_00F0 | 0x20_8000_00F7 |
| ASE Window 31 Offset Reg | 0x20_8000_00F8 | 0x20_8000_00FF |


