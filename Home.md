# TinyRV-26

## Problem Description & Project Background

Implementing a functional central processing unit (CPU) on a Field-Programmable Gate Array (FPGA) requires balancing architectural completeness against hardware complexity, timing constraints, and finite on-chip memory resources. While a full commercial processor supports dozens of instructions, privileged execution modes, and external DRAM controllers, translating all of those features directly into Verilog for an undergraduate hardware platform introduces significant routing congestion, multi-cycle memory bottlenecks, and verification overhead.

The goal of this project is to design, verify, and synthesize TinyRV-26—a self-contained, 32-bit RISC-V processor core deployed on the Terasic DE1-SoC FPGA development board. Specifically, the system solves three core design challenges:

* Stripping down the standard RISC-V integer instruction set to an essential 26-instruction subset that eliminates costly hardware blocks (such as hardware multipliers, sub-word byte-lane masking, and multi-comparator branch units) while preserving full Turing-completeness and the ability to execute compiled C code.
* Bridging the timing mismatch between a single-cycle datapath and the Cyclone V’s synchronous M10K embedded block RAM—which requires a clock edge to latch read data—without stalling the entire pipeline unnecessarily.
* Enabling users to load, execute, and inspect multiple bare-metal C programs directly on the DE1-SoC using physical slide switches (`SW[3:0]`), debounced pushbuttons (`KEY[1:0]`), and seven-segment hexadecimal displays (`HEX5–HEX0`), without relying on a host computer, JTAG debugger, or operating system during runtime.

---

## CPU Instruction Pipeline

We will orient our discussion around a high-level overview of the algorithm a CPU executes. A CPU instruction pipeline classically follows five stages throughout the datapath:

1. Fetch (IF – Instruction Fetch)
2. Decode (ID – Instruction Decode)
3. Execute (EX)
4. Memory (MEM)
5. Writeback (WB)

These stages and the execution of their various functionalities rely on several core internal components we will define and implement later. The top-level module brings these components together to form a functional single-cycle CPU core.

---

## System Overview and Architecture

<!-- Upload the FPGA Top-Level wrapper block diagram to images/fpga_top.png -->
![FPGA Top-Level wrapper module "fpga" DE1-SoC board](images/fpga_top.png)

A summary of the signal flow is as follows:

* `SW[3:0]` selects from one of 10 predefined program slots. These slots contain preloaded compiled C-code tests of the CPU’s functionality and are discussed in more detail later. `KEY[1]` is debounced to trigger the FPGA FSM, which sets `start_pc = {16'b0, SW[3:0], 12'b0}` and starts `tiny_riscv`.
* `pc` fetches from the 256-word `instruction_memory` ROM, `control_unit` decodes the instruction, and `alu`/`data_memory` execute and write back to `register_file`.
* When `EBREAK` (defined as `0x00100073`) is reached, `done` asserts and the FSM latches `a0` into `results[program_number]`. This result is displayed on `HEX5–HEX0` via `seven_seg_decoder`.

---

## Conclusion

This document presented the design, verification, and hardware deployment of TinyRV-26, a custom 32-bit RISC-V processor core implemented in Verilog on the Terasic DE1-SoC FPGA. By tailoring Christopher Batten’s TinyRV2 specification down to an essential 26-instruction subset of RV32I, the architecture eliminated high-overhead hardware structures – including multipliers, sub-word byte-lane masking, multi-flag branch comparators, and FIFO-backed CSRs – without sacrificing the ability to compile and run bare-metal C programs.

Across each stage of the processor datapath – Fetch, Decode, Execute, Memory, and Writeback – key engineering trade-offs were made to harmonize single-cycle execution with Cyclone V hardware constraints. Notable architectural solutions included virtual-to-physical compact ROM translation to pack 10 programs into 256 words of combinational instruction memory, a unified zero-flag ALU path, and a two-cycle synchronous load stall (`load_wait`) in `tiny_riscv.v` to accommodate registered M10K block RAM reads during `LW` instructions. Wrapped inside the top-level `fpga.v` four-state FSM controller, the processor operates completely standalone on the DE1-SoC, allowing users to select, launch, and display the hexadecimal return values of 10 preloaded C programs using only `SW[3:0]`, `KEY[1:0]`, and `HEX5–HEX0`.

Both simulation and physical synthesis confirmed the reliability and efficiency of the implementation:

* **Functional Verification:** All 10 modular and system-level testbenches passed in Icarus Verilog, clearing 630 out of 630 assertions and executing 178 end-to-end simulation cycles across all 10 C test programs.
* **Hardware Synthesis & Timing:** Quartus Prime compilation used just 1,592 ALMs (5% logic utilization), 0 DSP blocks, and 81,920 block memory bits, achieving a worst-case Fmax of 56.03 MHz—comfortably exceeding the DE1-SoC's 50 MHz clock requirement.
* **On-Board Execution:** Flashing the bitstream onto the DE1-SoC verified all 10 programs on physical hardware, matching every expected hexadecimal output on the seven-segment displays.

For future iterations, TinyRV-26 provides a clean foundation that can be extended to support full RV32I instruction coverage (such as `JALR` and sub-word `LB`/`SB` byte-enable masking), expanded to a 5-stage pipelined datapath with hazard forwarding to push Fmax higher, or interfaced with VGA/UART peripherals for richer on-board I/O.