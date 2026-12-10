# TinyRV-26 on DE1-SoC

After flashing the DE1-SoC, the following encoding can be used to run programs 0–10. If the outputs on the hexadecimal display matches our expected results, we have completed our Final Project.

| Program | `SW[3:0]` (`SW3 SW2 SW1 SW0`) | Expected `HEX5–HEX0` Display | Decimal Equivalent | Instructions Verified |
| :---: | :--- | :---: | :---: | :--- |
| **0** | `0000` (all down) | `00001E` | 30 | `ADD`, `ADDI`, `SW`, `LW`, `EBREAK` |
| **1** | `0001` (`SW0` up) | `000023` | 35 | `SUB` |
| **2** | `0010` (`SW1` up) | `00002B` | 43 | `SLL`, `SRL`, `SRA`, `SLLI`, `SRLI`, `SRAI` |
| **3** | `0011` (`SW1:0` up) | `000064` | 100 | Data RAM `SW`/`LW` round-trip & stall |
| **4** | `0100` (`SW2` up) | `000001` | 1 | Conditional branch taken (`BEQ`) |
| **5** | `0101` (`SW2`, `SW0` up) | `000037` | 55 | Loop sum (`1..10`), `BEQ`, backward `JAL` |
| **6** | `0110` (`SW2:1` up) | `0008E6` | 2278 | Bitwise `AND`, `OR`, `XOR` |
| **7** | `0111` (`SW2:0` up) | `0000A5` | 165 | Immediate bitwise `ANDI`, `ORI`, `XORI` |
| **8** | `1000` (`SW3` up) | `002FF8` | 12280 | `LUI`, `AUIPC`, forward `JAL` |
| **9** | `1001` (`SW3`, `SW0` up) | `000004` | 4 | Signed/unsigned `SLT`, `SLTU`, `SLTI`, `SLTIU` |
| **10** | `1010` (`SW3`, `SW1` up) | `000033` | 51 | *see previous sections* |

[![ECE287 | Final Project | Demonstration](https://img.youtube.com/vi/StTqXEQ2l-Y/0.jpg)](https://www.youtube.com/watch?v=YMRSECeOMlo "ECE287 | Final Project | Demonstration")