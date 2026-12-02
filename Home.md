# TinyRV-26: 32-Bit RISC-V CPU on DE1-SoC

**TinyRV-26** is a self-contained, single-cycle 32-bit RISC-V processor core written in Verilog and deployed on the Terasic DE1-SoC (Intel Cyclone V) FPGA[cite: 1]. Adapted from Christopher Batten’s TinyRV2 specification, the architecture trims the base RV32I instruction set down to an essential **26-instruction subset**—eliminating hardware multipliers, sub-word byte-lane masking, and multi-comparator branch units while retaining full Turing-completeness and the ability to execute compiled bare-metal C code[cite: 1].

---

## Key Architectural Highlights

* **26-Instruction RV32I Subset:** Supports 10 R-type, 9 I-type ALU, `LUI`, `AUIPC`, word-aligned `LW`/`SW`, `BEQ`, `JAL`, and `EBREAK`[cite: 1].
* **Compact Virtual-to-Physical ROM Translation:** Packs 10 precompiled C demo programs (159 instructions total) into a 256-word combinational instruction ROM, mapping 4 KB virtual slots (`0x0000`–`0x9000`) to contiguous physical memory[cite: 1].
* **2-Cycle Synchronous Load Stall (`load_wait`):** Bridges the timing mismatch between a single-cycle datapath and Cyclone V M10K embedded block RAM—which requires a clock edge to latch read data—without stalling unrelated instructions[cite: 1].
* **Unified Zero-Flag Branching:** Taps the ALU's 1-bit `zero` flag after the operation mux, allowing `BEQ` to resolve equality and enabling software-synthesized inequalities via `SLT`/`SLTU`[cite: 1].
* **Standalone DE1-SoC Hardware Interface:** Uses physical slide switches (`SW[3:0]`), debounced pushbuttons (`KEY[1:0]`), and six 7-segment hexadecimal displays (`HEX5`–`HEX0`) to select, run, and inspect bare-metal C programs with zero host or JTAG dependency at runtime[cite: 1].

---

## Hardware & Verification Snapshot

| Metric / Benchmark | Result | Notes |
| :--- | :--- | :--- |
| **Target FPGA** | Cyclone V (`5CSEMA5F31C6`) | Synthesized in Intel Quartus Prime 23.1std.0[cite: 1] |
| **Logic Utilization (ALMs)** | 1,592 / 32,070 (5%) | Compact footprint achieved by cutting 9 TinyRV2 instructions[cite: 1] |
| **Total Registers** | 1,409 | 31×32-bit flip-flop register file (`x1`–`x31`), result latches, and FSM[cite: 1] |
| **Block Memory Bits** | 81,920 / 4,065,280 (2%) | Exact match for 10 KB `data_memory` (`2,560 × 32` bits) in M10K RAM[cite: 1] |
| **DSP Blocks** | 0 / 87 (0%) | Omitting `MUL` completely eliminated DSP block usage[cite: 1] |
| **Worst-Case $F_{\text{max}}$** | **56.03 MHz** | Exceeds the DE1-SoC's 50 MHz `CLOCK_50` timing requirement[cite: 1] |
| **Icarus Verilog Simulation** | **630 / 630 Assertions Passed** | 10 modular and full-system testbenches (178 end-to-end cycles)[cite: 1] |

---

## Wiki Navigation

* **Architecture & ISA:** Explore the [[Instruction Set Architecture]] trade-offs, the [[CPU Core Datapath]] (`tiny_riscv.v`), and the [[DE1-SoC Hardware Wrapper]] (`fpga.v`)[cite: 1].
* **Datapath Modules:** Dive into the RTL implementation and port maps for [[Fetch Stage Modules]], [[Decode Stage Modules]], [[Execute and Memory Modules]], and [[Writeback and PC Logic]][cite: 1].
* **Software, Testing & Synthesis:** Learn how to compile bare-metal C in [[C Compilation Toolchain]], run the board in [[DE1-SoC User Guide]], review [[Verification and Synthesis]], or extend the core using the [[Developer Extension Guide]][cite: 1].