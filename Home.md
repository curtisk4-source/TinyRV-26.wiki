# TinyRV-26

The goal of this project is to design, verify, and synthesize TinyRV-26—a self-contained, 32-bit RISC-V processor core deployed on the Terasic DE1-SoC FPGA development board. Specifically, the system solves three core design challenges:

* Stripping down the standard RISC-V integer instruction set to an essential 26-instruction subset that eliminates costly hardware blocks (such as hardware multipliers, sub-word byte-lane masking, and multi-comparator branch units) while preserving full Turing-completeness and the ability to execute compiled C code.
* Bridging the timing mismatch between a single-cycle datapath and the Cyclone V’s synchronous M10K embedded block RAM—which requires a clock edge to latch read data—without stalling the entire pipeline unnecessarily.
* Enabling users to load, execute, and inspect multiple bare-metal C programs directly on the DE1-SoC using physical slide switches (`SW[3:0]`), debounced pushbuttons (`KEY[1:0]`), and seven-segment hexadecimal displays (`HEX5`–`HEX0`), without relying on a host computer, JTAG debugger, or operating system during runtime.

---

## Quartus Prime Synthesis & Timing Results

Compiling the complete system (`fpga.v` top-level wrapper and `tiny_riscv` core) in Intel Quartus Prime 23.1std.0 for the Cyclone V (`5CSEMA5F31C6`) confirms that the architectural simplifications achieved both low hardware overhead and timing closure at the board's native 50 MHz clock frequency:

| Compilation Metric | Resource Usage / Result | Architectural Takeaway |
| :--- | :--- | :--- |
| Logic Utilization (ALMs) | 1,592 / 32,070 (5%) | Cutting 9 TinyRV2 instructions and sub-word masking keeps core logic compact. |
| Total Registers | 1,409 | Reflects the 31×32-bit flip-flop register file (`x1`–`x31`), result latches, and control FSM. |
| Total Block Memory Bits | 81,920 / 4,065,280 (2%) | Confirms the 10 KB `data_memory` (`2,560 × 32` bits = 81,920 bits) inferred M10K RAM rather than logic flip-flops. |
| Total DSP Blocks | 0 / 87 (0%) | Omitting the `MUL` instruction completely eliminated DSP block consumption. |
| Total I/O Pins | 57 / 457 (12%) | Maps directly to `CLOCK_50`, `KEY[3:0]`, `SW[9:0]`, and `HEX0`–`HEX5`. |
| Fmax (`CLOCK_50`, Slow 1100mV 85C) | 56.03 MHz (Restricted: 56.03 MHz) | Exceeds the 50 MHz DE1-SoC clock requirement with positive timing slack across the single-cycle critical path. |

---

## Wiki Contents

* [[Problem Description and Project Background]]
* [[Introduction to ISAs and the TinyRV-26 Instruction Set]]
* [[System Overview and Architecture]]
* [[Fetch (IF)]]
* [[Decode (ID)]]
* [[Execute (EX)]]
* [[Memory (MEM)]]
* [[Writeback (WB) and Next-PC Logic]]
* [[Top-Level CPU Core (tiny_riscv.v)]]
* [[Control via the DE1-SoC (fpga.v)]]
* [[Compiling Bare-Metal C Code into RISC-V Machine Code]]
* [[Top-Level Module and Control Verification Coverage]]
* [[TinyRV-26 on DE1-SOC]]
* [[Quartus Prime Synthesis and Timing Results]]
* [[Extending TinyRV-26: Developer and Classmate Guide]]
* [[Code Attributions and References]]