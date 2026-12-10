# TinyRV-26 on DE1-SoC

> **Verification Goal:** After flashing the DE1-SoC, toggle switches `SW[3:0]` to select and run programs `0–10`. Matching every expected output on `HEX5–HEX0` confirms a complete Final Project implementation.

---

## Program Verification Table

| Program | `SW[3:0]` | Switches Up | `HEX5–HEX0` | Decimal | Instructions Verified |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **0** | `0000` | *None* | `00001E` | 30 | `ADD`, `ADDI`, `SW`, `LW`, `EBREAK` |
| **1** | `0001` | `SW0` | `000023` | 35 | `SUB` |
| **2** | `0010` | `SW1` | `00002B` | 43 | `SLL`, `SRL`, `SRA`, `SLLI`, `SRLI`, `SRAI` |
| **3** | `0011` | `SW1`, `SW0` | `000064` | 100 | Data RAM `SW`/`LW` round-trip & stall |
| **4** | `0100` | `SW2` | `000001` | 1 | Conditional branch taken (`BEQ`) |
| **5** | `0101` | `SW2`, `SW0` | `000037` | 55 | Loop sum (`1..10`), `BEQ`, backward `JAL` |
| **6** | `0110` | `SW2`, `SW1` | `0008E6` | 2278 | Bitwise `AND`, `OR`, `XOR` |
| **7** | `0111` | `SW2`, `SW1`, `SW0` | `0000A5` | 165 | Immediate bitwise `ANDI`, `ORI`, `XORI` |
| **8** | `1000` | `SW3` | `002FF8` | 12280 | `LUI`, `AUIPC`, forward `JAL` |
| **9** | `1001` | `SW3`, `SW0` | `000004` | 4 | Signed/unsigned `SLT`, `SLTU`, `SLTI`, `SLTIU` |
| **10** | `1010` | `SW3`, `SW1` | `000033` | 51 | *See previous sections* |

---

## Hardware Demonstration

<div align="center">
  <a href="https://www.youtube.com/watch?v=YMRSECeOMlo" target="_blank">
    <img src="https://img.youtube.com/vi/YMRSECeOMlo/maxresdefault.jpg" alt="ECE287 | Final Project | Demonstration" width="640" />
  </a>
  <br />
  <sub>
    <b>▶ Click to watch on YouTube:</b>
    <a href="https://www.youtube.com/watch?v=YMRSECeOMlo">ECE287 | Final Project | Demonstration</a>
  </sub>
</div>