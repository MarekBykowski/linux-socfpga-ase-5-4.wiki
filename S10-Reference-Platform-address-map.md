# H2F interface

|        Slave Name        | HPS BaseAddr  | HPS HighAddr |
|--------------------------|---------------|--------------|
| ASE Window 0 Offset Reg  |0x020_8000_0000| 
| ASE Window 1 Offset Reg  |0x020_8000_0008| 
| ASE Window 2 Offset Reg  |0x020_8000_0010| 
| ASE Window 3 Offset Reg  |0x020_8000_0018| 
| ASE Window 4 Offset Reg  |0x020_8000_0020| 
| ASE Window 5 Offset Reg  |0x020_8000_0028| 
| ASE Window 6 Offset Reg  |0x020_8000_0030| 
| ASE Window 7 Offset Reg  |0x020_8000_0038| 
| ASE Window 8 Offset Reg  |0x020_8000_0040| 
| ASE Window 9 Offset Reg  |0x020_8000_0048| 
| ASE Window 10 Offset Reg |0x020_8000_0050| 
| ASE Window 11 Offset Reg |0x020_8000_0058| 
| ASE Window 12 Offset Reg |0x020_8000_0060| 
| ASE Window 13 Offset Reg |0x020_8000_0068| 
| ASE Window 14 Offset Reg |0x020_8000_0070| 
| ASE Window 15 Offset Reg |0x020_8000_0078| 
| ASE Window 16 Offset Reg |0x020_8000_0080| 
| ASE Window 17 Offset Reg |0x020_8000_0088| 
| ASE Window 18 Offset Reg |0x020_8000_0090| 
| ASE Window 19 Offset Reg |0x020_8000_0098| 
| ASE Window 20 Offset Reg |0x020_8000_00a0| 
| ASE Window 21 Offset Reg |0x020_8000_00a8| 
| ASE Window 22 Offset Reg |0x020_8000_00b0| 
| ASE Window 23 Offset Reg |0x020_8000_00b8| 
| ASE Window 24 Offset Reg |0x020_8000_00c0| 
| ASE Window 25 Offset Reg |0x020_8000_00c8| 
| ASE Window 26 Offset Reg |0x020_8000_00d0| 
| ASE Window 27 Offset Reg |0x020_8000_00d8| 
| ASE Window 28 Offset Reg |0x020_8000_00e0| 
| ASE Window 29 Offset Reg |0x020_8000_00e8| 
| ASE Window 30 Offset Reg |0x020_8000_00f0| 
| ASE Window 31 Offset Reg |0x020_8000_00f8| 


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

