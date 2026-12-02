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