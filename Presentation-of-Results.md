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

The contents of the other 9 C-code files are similarly simple. The automated testbench, across 178 total execution cycles, verifies synchronous reset clearing, accurate `load_pc` start address initialization, cycle-accurate execution, and the `EBREAK` functionality described above. Together, the successful execution of these programs verifies that the entirety of our instruction set is in working order. Before deploying onto the DE1-SoC, we simulate these results using Icarus Verilog.

---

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

A beautiful sight… but that's not quite good enough—let's put it on the DE1-SoC and verify all 10 preloaded programs on hardware.
---

# Quartus Prime Synthesis & Timing Results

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