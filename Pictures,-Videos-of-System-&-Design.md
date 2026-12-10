# TinyRV-26 on DE1-SoC

After flashing the DE1-SoC, toggle switches `SW[3:0]` to select and run programs `0–10`. Matching every expected output on `HEX5–HEX0` confirms a complete Final Project implementation.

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
## Program 10: Conditional Array Filtering (Capstone Test)

### Purpose
Program 10 (`SW[3:0] = 4'b1010`, base PC `0x0000A000`) serves as the final end-to-end integration test for the TinyRV-26 processor. Whereas Programs 0–9 verify individual instruction families in isolation, Program 10 combines stack memory management, dynamic array indexing, bit-shifting, arithmetic, conditional branching, and loop control inside a single compiler-generated C workload.

### What the Program Does
1. **Array Initialization:** Allocates a stack frame and initializes a 6-element signed integer array in Data RAM:
   ```c
   int arr[6] = {5, 14, 8, 20, 10, 17};
   ```
2. **Conditional Filtering Loop:** Iterates through indices `i = 0` to `5`, testing whether each element is strictly greater than `10` (`arr[i] > 10`) and adding matching elements to a running `sum`:
   * `arr[0] = 5` → skipped (`5 <= 10`)
   * `arr[1] = 14` → added (`sum = 14`)
   * `arr[2] = 8` → skipped (`8 <= 10`)
   * `arr[3] = 20` → added (`sum = 34`)
   * `arr[4] = 10` → skipped (verifies the exact boundary condition `10 > 10` is false)
   * `arr[5] = 17` → added (`sum = 51`)
3. **Result & Halt:** Loads the final total (`14 + 20 + 17 = 51`) into return register `a0` (`x10`) and executes `EBREAK`, displaying **`000033`** (`51` in decimal) across `HEX5–HEX0`.

### Instructions Used

| Instruction | Category | Role in Program 10 |
| :--- | :--- | :--- |
| **`ADDI`** | I-Type Arithmetic | Allocates the 64-byte stack frame (`sp`), sets up the frame pointer (`s0`), and increments loop counter `i`. |
| **`SW`** | S-Type Store | Writes the 6 array elements, loop index `i`, and running `sum` to Data RAM. |
| **`LW`** | I-Type Load | Reads `i`, `arr[i]`, and `sum` from Data RAM, exercising the CPU's `load_wait` memory-stall logic. |
| **`SLLI`** | I-Type Shift | Multiplies loop index `i` by 4 (`i << 2`) to compute 32-bit word byte offsets. |
| **`ADD`** | R-Type Arithmetic | Computes dynamic element addresses (`s0 + (i << 2)`) and accumulates `sum = sum + arr[i]`. |
| **`SLTI`** | I-Type Compare | Evaluates both the filter condition (`arr[i] < 11`, equivalent to `arr[i] <= 10`) and the loop bound (`i < 6`). |
| **`BEQ`** | B-Type Branch | Skips accumulation when `arr[i] <= 10` and exits the loop once `i == 6`. |
| **`JAL`** | J-Type Jump | Jumps to the loop-condition check on entry and loops back at the end of each iteration. |
| **`EBREAK`** | System | Halts execution cleanly with the final result (`0x00000033`) latched in `a0`. |

---

## Hardware Demonstration

<div align="center">
  <a href="https://www.youtube.com/watch?v=YMRSECeOMlo" target="_blank">
    <img src="https://img.youtube.com/vi/YMRSECeOMlo/maxresdefault.jpg" alt="ECE287 | Final Project | Demonstration" width="640" />
  </a>
  <br />
  <sub>
    <b>Click to watch on YouTube:</b>
    <a href="https://www.youtube.com/watch?v=YMRSECeOMlo">ECE287 | Final Project | Demonstration</a>
  </sub>
</div>