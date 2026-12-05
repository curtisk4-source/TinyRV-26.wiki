# Top-Level Module & Control Verification Coverage

`tiny_riscv_on_fpga_tb.v` simulates the final tests of our CPU. Let's look at one of the C-code programs I developed for the purpose of these tests. Shown below are the contents of `program0.c`, which is compiled to RISC-V machine code, run, and verified in `tiny_riscv_on_fpga_tb.v`:

```c
int main(void)
{
    int a = 10;
    int b = 20;
    int result = a + b;

    asm volatile(
        "mv a0, %0\n\t"
        "ebreak"
        :
        : "r"(result)
        : "a0", "memory"
    );

    for (;;) {}
}
```

The contents of the other 10 C-code files are similarly simple. The automated testbench, across 178 total execution cycles, verifies synchronous reset clearing, accurate `load_pc` start address initialization, cycle-accurate execution, and the `EBREAK` functionality described above. Together, the successful execution of these programs verifies that the entirety of our instruction set is in working order. Before deploying onto the DE1-SoC, we simulate these results using Icarus Verilog.

## Final Test Coverage

For your convenience, I've included `run_tests.sh` to quickly recompile these Verilog modules, rebuild each `.out` simulation file, and display outputs to the terminal.

> **Note:** `run_tests.sh` does not automatically recompile C test code; if changes are made to these files, they should be recompiled via `compile_programs.py`. `tiny_riscv_on_fpga_tb.v` is specific to my original C-code test programs and will break if new code is introduced.

Running `run_tests.sh` via the terminal, we see all 10 test suites pass. Our implementation clears the 630 total assertions across 10 different test suites:

```text
==================================
    GRAND TOTAL TEST RESULTS
==================================
  [PASS] ALU
  [PASS] Writeback
  [PASS] Register File
  [PASS] Program Counter
  [PASS] PC Logic
  [PASS] Immediate Generator
  [PASS] Control Unit
  [PASS] Instruction Memory
  [PASS] Data Memory
  [PASS] Tiny RISC-V (26-ISA / 10 Programs) (Programs passed : 10)
----------------------------------
  Suites Tested : 10
  Suites Passed : 10
  Suites Failed : 0
==================================
   ALL TESTBENCH SUITES PASSED!
==================================
```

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

* **Full-Datapath Integration:** Every loop iteration exercises the ALU, barrel shifter, register file, Data RAM, and PC branch/jump multiplexers together rather than testing one datapath stage at a time.
* **Dynamic Address Generation & Stall Stress:** Calculating `&arr[i]` at runtime (`s0 + (i << 2) - 44`) alongside back-to-back `SW` and `LW` instructions verifies that multi-cycle `LW` stalls (`load_wait`) synchronize cleanly with subsequent ALU and branch operations.
* **Nested Control Flow & Boundary Verification:** Combines a forward conditional branch (`BEQ` inside the loop body) with a backward unconditional jump (`JAL`), testing alternating taken and not-taken branch outcomes—including the edge case `arr[4] = 10` right on the `> 10` threshold.
* **Authentic Compiler Workload:** Compiled directly from C (`-march=rv32i -mabi=ilp32 -O0`) without hand-written assembly, confirming that the processor correctly supports standard RISC-V stack frames, register conventions, and clean `EBREAK` termination.
```
### Quartus Prime Synthesis & Timing Results

Compiling the complete system (`fpga.v` top-level wrapper and `tiny_riscv` core) in Intel Quartus Prime 23.1std.0 for the Cyclone V (`5CSEMA5F31C6`) confirms that the architectural simplifications achieved both low hardware overhead and timing closure at the board's native 50 MHz clock frequency:

| Compilation Metric | Resource Usage / Result | Architectural Takeaway |
| :--- | :--- | :--- |
| **Logic Utilization (ALMs)** | 1,592 / 32,070 (5%) | Cutting 9 TinyRV2 instructions and sub-word masking keeps core logic compact. |
| **Total Registers** | 1,409 | Reflects the 31×32-bit flip-flop register file (`x1`–`x31`), result latches, and control FSM. |
| **Total Block Memory Bits** | 81,920 / 4,065,280 (2%) | Confirms the 10 KB `data_memory` (2,560 × 32 bits = 81,920 bits) inferred M10K RAM rather than logic flip-flops. |
| **Total DSP Blocks** | 0 / 87 (0%) | Omitting the `MUL` instruction completely eliminated DSP block consumption. |
| **Total I/O Pins** | 57 / 457 (12%) | Maps directly to `CLOCK_50`, `KEY[3:0]`, `SW[9:0]`, and `HEX0`–`HEX5`. |
| **Fmax (`CLOCK_50`, Slow 1100mV 85C)** | 56.03 MHz (Restricted: 56.03 MHz) | Exceeds the 50 MHz DE1-SoC clock requirement with positive timing slack across the single-cycle critical path. |

Specifically, the 81,920 block memory bits match the exact bit capacity of the 2,560-word data memory (2,560 × 32 = 81,920 bits), verifying that the `(* ramstyle = "M10K" *)` directive prevented Quartus from synthesizing tens of thousands of flip-flops. Meanwhile, achieving a worst-case Fmax of 56.03 MHz demonstrates that the combinational datapath—from `program_counter` through `instruction_memory`, `register_file`, `alu`, and `pc_logic`—settles within the 20 ns clock period required by `CLOCK_50`.