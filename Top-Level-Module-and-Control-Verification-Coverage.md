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