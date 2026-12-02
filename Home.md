# TinyRV-26: 32-Bit RISC-V Processor on the Terasic DE1-SoC FPGA

## Table of Contents
1. [Problem Description & Project Background](#problem-description--project-background)
2. [Introduction to ISAs and the TinyRV-26 Instruction Set](#introduction-to-isas-and-the-tinyrv-26-instruction-set)
3. [CPU Instruction Pipeline](#cpu-instruction-pipeline)
4. [System Overview and Architecture](#system-overview-and-architecture)
5. [Internal Component Implementation & Verification Coverage](#internal-component-implementation--verification-coverage-with-icarus-verilog)
   * [Fetch (IF)](#fetch-if)
   * [Decode (ID)](#decode-id)
   * [Execute (EX)](#execute-ex)
   * [Memory (MEM)](#memory-mem)
   * [Writeback (WB) & Next-PC Logic](#writeback-wb--next-pc-logic)
   * [Top-Level CPU Core (`tiny_riscv.v`)](#top-level-cpu-core-tiny_riscvv)
6. [Control via the DE1-SoC (`fpga.v`)](#control-via-the-de1-soc-fpgav)
7. [Compiling Bare-Metal C Code into RISC-V Machine Code](#compiling-bare-metal-c-code-into-risc-v-machine-code)
8. [Top-Level Module & Control Verification Coverage](#top-level-module--control-verification-coverage)
9. [TinyRV-26 on DE1-SoC & Hardware Demo](#tinyrv-26-on-de1-soc)
10. [Quartus Prime Synthesis & Timing Results](#quartus-prime-synthesis--timing-results)
11. [Extending TinyRV-26: Developer & Classmate Guide](#extending-tinyrv-26-developer--classmate-guide)
12. [Conclusion](#conclusion)
13. [Code Attributions](#code-attributions)
14. [References](#references)

---

## Problem Description & Project Background

Implementing a functional central processing unit (CPU) on a Field-Programmable Gate Array (FPGA) requires balancing architectural completeness against hardware complexity, timing constraints, and finite on-chip memory resources. While a full commercial processor supports dozens of instructions, privileged execution modes, and external DRAM controllers, translating all of those features directly into Verilog for an undergraduate hardware platform introduces significant routing congestion, multi-cycle memory bottlenecks, and verification overhead.

The goal of this project is to design, verify, and synthesize **TinyRV-26**—a self-contained, 32-bit RISC-V processor core deployed on the Terasic DE1-SoC FPGA development board. Specifically, the system solves three core design challenges:

* **ISA Right-Sizing:** Stripping down the standard RISC-V integer instruction set to an essential 26-instruction subset that eliminates costly hardware blocks (such as hardware multipliers, sub-word byte-lane masking, and multi-comparator branch units) while preserving full Turing-completeness and the ability to execute compiled C code.
* **Synchronous Block RAM Timing:** Bridging the timing mismatch between a single-cycle datapath and the Cyclone V’s synchronous M10K embedded block RAM—which requires a clock edge to latch read data—without stalling the entire pipeline unnecessarily.
* **Standalone Hardware Control & Observation:** Enabling users to load, execute, and inspect multiple bare-metal C programs directly on the DE1-SoC using physical slide switches (`SW[3:0]`), debounced pushbuttons (`KEY[1:0]`), and seven-segment hexadecimal displays (`HEX5–HEX0`), without relying on a host computer, JTAG debugger, or operating system during runtime.

---

## Introduction to ISAs and the TinyRV-26 Instruction Set

Modern processor design relies on an Instruction Set Architecture (ISA) to define the boundary between compiled software and physical digital logic. To establish this boundary cleanly, this project builds upon the open-standard RISC-V architecture and adapts it for the Intel Cyclone V FPGA used in ECE 287.

A CPU’s ISA (Instruction Set Architecture) specifies the instructions a CPU can execute, data types and sizes, registers and their purposes, and memory addressing modes/virtual memory rules.

This implementation was inspired by a previous ECE 287 project completed by Gabe Littiken and Nat Wagner in the 2025–2026 Academic Year. Gabe and Nat successfully developed an RV32I Verilog CPU utilizing the RISC-V ISA. RISC (Reduced Instruction Set Computing) is an open-standard, simple, and efficient ISA that provides a great first step into the world of CPU design.

It is also important that we understand the compact code naming scheme **“RV32I”**:
* **“RV”** stands for “RISC-V,” the ISA.
* **“32”** indicates the word length of the architecture—the width in bits of general-purpose registers and of the address space.
* **“I”** stands for “integer,” meaning this is the base set of integer-only instructions and does not support floating-point (`F`), vector (`V`), or other extensions.

A full RV32I base integer instruction set supports 40 unique instructions (as of Version 2.1). Following Dr. Jamieson’s recommendation, I scaled back my implementation to a smaller instruction set. Dr. Jamieson pointed me in the direction of “Tiny RISC-V,” which led me to the Cornell Tiny RISC-V specification developed by Christopher Batten in 2016 [4].

In Batten’s implementation, the Tiny RISC-V ISA is divided into two versions:
* **TinyRV1** – Which includes just 8 instructions.
* **TinyRV2** – Includes 34 instructions and is suitable for running simple C programs.

My original project proposal outlined demonstrating functionality with compiled C programs, so I oriented my design around the TinyRV2 version. My final implementation settled somewhere between this implementation and full RV32I.

Upon completion, my CPU supports a subset of 26 instructions from the base RV32I instruction set. These instructions are specified in the table below:

| Category | Supported Instruction | Count |
| :--- | :--- | :---: |
| **R-Type (Register ALU)** | `ADD`, `SUB`, `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA`, `SLT`, `SLTU` | 10 |
| **I-Type (Immediate ALU)** | `ADDI`, `ANDI`, `ORI`, `XORI`, `SLTI`, `SLTIU`, `SLLI`, `SRLI`, `SRAI` | 9 |
| **U-Type (Upper Immediate)** | `LUI`, `AUIPC` | 2 |
| **Memory** | `LW`, `SW` | 2 |
| **Branch** | `BEQ` | 1 |
| **Jump** | `JAL` | 1 |
| **System / Halt** | `EBREAK` | 1 |
| **Total** | **–** | **26** |

Compared to the Batten TinyRV2 set, our ISA omits 9 instructions: `MUL`, `JALR`, `CSRR`, `CSRW`, `BNE`, `BLT`, `BGE`, `BLTU`, and `BGEU`. We have also added the `EBREAK` instruction as part of our method to interface with the CPU via the DE1-SoC.

I’ve dubbed my implementation **“TinyRV-26”**. This 26-instruction subset achieves the reduction in hardware complexity Dr. Jamieson advised. I used Claude [11] to identify particularly challenging hardware implementations required by certain instructions and recommend instructions to be cut as follows:
* **Single-flag branching (`BEQ` only)** – The ALU only needs to output a `zero` flag. This avoids building a separate branch comparator unit for `<`, `>=`, and unsigned comparisons without the loss of expressive power. Any branch (`BNE`, `BLT`, `BGE`) can still be synthesized in software by pairing `SLT` / `SLTU` with `BEQ` against `x0`.
* **Word-aligned memory (`LW` / `SW` only)** – Dropping `LB`, `LH`, `SB`, and `SH` eliminates byte-lane masking, read-modify-write logic, and sub-word sign-extension hardware in data memory.
* **Skipping `MUL` and `JALR`** – Skipping `MUL` avoids consuming FPGA DSP blocks or long combinational multiply paths. Skipping `JALR` simplifies the `next_pc` mux by removing additional paths.
* **Replacing TinyRV2’s FIFO-backed CSRs with `EBREAK` + direct `a0` readout** – Removes an entire CSR register file and stall controller, making the CPU self-contained on the FPGA.

---

## CPU Instruction Pipeline

We will orient our discussion around a high-level overview of the algorithm a CPU executes. A CPU instruction pipeline classically follows five stages throughout the datapath:
1. **Fetch (`IF` – Instruction Fetch)**
2. **Decode (`ID` – Instruction Decode)**
3. **Execute (`EX`)**
4. **Memory (`MEM`)**
5. **Writeback (`WB`)**

These stages and the execution of their various functionalities rely on several core internal components we will define and implement later. The top-level module brings these components together to form a functional single-cycle CPU core.

---

## System Overview and Architecture

A block diagram of the completed CPU core, including FPGA top-level control, is shown below:

![FPGA Top-Level Wrapper and Tiny RISC-V CPU Core Block Diagram](REPLACE_WITH_FPGA_TOP_LEVEL_IMAGE_URL)

A summary of the signal flow is as follows:
* **Control & Setup** – `SW[3:0]` selects from one of 10 predefined program slots. These slots contain preloaded compiled C-code tests of the CPU’s functionality and are discussed in more detail later. `KEY[1]` is debounced to trigger the FPGA FSM, which sets `start_pc = {16'b0, SW[3:0], 12'b0}` and starts `tiny_riscv`.
* **Datapath** – `pc` fetches from the 256-word `instruction_memory` ROM, `control_unit` decodes the instruction, and `alu`/`data_memory` execute and write back to `register_file`.
* **Output** – When `EBREAK` (defined as `0x00100073`) is reached, `done` asserts and the FSM latches `a0` into `results[program_number]`. This result is displayed on `HEX5–HEX0` via `seven_seg_decoder`.

A more detailed, datapath-only diagram of the `tiny_riscv` module is presented in the [Top-Level CPU Core (`tiny_riscv.v`)](#top-level-cpu-core-tiny_riscvv) section after we cover the exact implementation of each core internal component of the CPU.

---

## Internal Component Implementation & Verification Coverage with Icarus Verilog

The following sections define the purpose of the aforementioned internal components and walk through my process for verifying each component’s correctness.

In my initial project proposal, I outlined the process by which I would build out testbenches and simulate my modules to ensure they were working correctly. I followed this approach to the letter during my project, using Icarus Verilog via the MSYS2 build environment. In addition to covering my Verilog implementation, I will discuss the test groups and assertions I used in my test cases.

---

### Fetch (IF)

The Fetch step involves the CPU retrieving the next instruction from memory using the Program Counter (PC) to locate it and loading it into the instruction bus.

#### Program Counter (`program_counter.v`)

A 32-bit synchronous state register that holds the current instruction byte address `pc` and controls execution flow, stalls, program slot loading, and halting.

The program counter is by far the easiest core component to implement in Verilog, and the module declaration is defined as follows:

```verilog
module program_counter (
	input wire clk,
	input wire reset,
	input wire enable,
	input wire load_pc,
	input wire [31:0] start_pc,
	input wire [31:0] next_pc,
	output reg [31:0] pc
);