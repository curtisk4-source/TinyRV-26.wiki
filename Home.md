# TinyRV-26

## Problem Description & Project Background

Implementing a functional central processing unit (CPU) on a Field-Programmable Gate Array (FPGA) requires balancing architectural completeness against hardware complexity, timing constraints, and finite on-chip memory resources. While a full commercial processor supports dozens of instructions, privileged execution modes, and external DRAM controllers, translating all of those features directly into Verilog for an undergraduate is a good bit beyond the scope of my skills.

The goal of this project is to design, verify, and synthesize TinyRV-26—a self-contained, 32-bit RISC-V processor core deployed on the Terasic DE1-SoC FPGA development board. Specifically, the system solves three core design challenges:

* Stripping down the standard RISC-V integer instruction set to an essential 26-instruction subset that eliminates costly hardware blocks (such as hardware multipliers, sub-word byte-lane masking, and multi-comparator branch units) while preserving full Turing-completeness and the ability to execute compiled C code.
* Bridging the timing mismatch between a single-cycle datapath and the Cyclone V’s synchronous M10K embedded block RAM—which requires a clock edge to latch read data—without stalling the entire pipeline unnecessarily.
* Enabling users to load, execute, and inspect multiple bare-metal C programs directly on the DE1-SoC using physical slide switches (`SW[3:0]`), debounced pushbuttons (`KEY[1:0]`), and seven-segment hexadecimal displays (`HEX5`–`HEX0`), without relying on a host computer, JTAG debugger, or operating system during runtime.

---

## Introduction to ISAs and the TinyRV-26 Instruction Set

Modern processor design relies on an Instruction Set Architecture (ISA) to define the boundary between compiled software and physical digital logic. To establish this boundary cleanly, this project builds upon the open-standard RISC-V architecture and adapts it for the Intel Cyclone V FPGA used in ECE 287.

A CPU’s ISA (Instruction Set Architecture) specifies the instructions a CPU can execute, data types and sizes, registers and their purposes, and memory addressing modes/virtual memory rules.

This implementation was inspired by a previous ECE287 project completed by Gabe Littiken and Nat Wagner in the 2025–2026 Academic Year. Gabe and Nat successfully developed an RV32I Verilog CPU utilizing the RISC-V ISA. RISC (Reduced Instruction Set Computing) is an open-standard, simple, and efficient ISA that provides a great first step into the world of CPU design.

It is also important that we understand the compact code naming scheme “RV32I”:
* “RV” stands for “RISC-V,” the ISA.
* “32” indicates the word length of the architecture—the width in bits of general-purpose registers and of the address space.
* “I” stands for “integer,” meaning this is the base set of integer-only instructions and does not support floating-point (F), vector (V), or other extensions.

A full RV32I base integer instruction set supports 40 unique instructions (as of Version 2.1).

Following Dr. Jamieson’s recommendation, I scaled back my implementation to a smaller instruction set. Dr. Jamieson pointed me in the direction of “Tiny RISC-V,” which led me to the Cornell Tiny RISC-V specification developed by Christopher Batten in 2016.

In Batten’s implementation, the Tiny RISC-V ISA is divided into two versions:
* **TinyRV1** – Which includes just 8 instructions.
* **TinyRV2** – Includes 34 instructions and is suitable for running simple C programs.

My original project proposal outlined demonstrating functionality with compiled C programs, so I oriented my design around the TinyRV2 version. My final implementation settled somewhere between this implementation and full RV32I.

Upon completion, my CPU supports a subset of 26 instructions from the base RV32I instruction set. These instructions are specified in the table below:

| Category | Supported Instruction | Count |
| :--- | :--- | :--- |
| R-Type (Register ALU) | ADD, SUB, AND, OR, XOR, SLL, SRL, SRA, SLT, SLTU | 10 |
| I-Type (Immediate ALU) | ADDI, ANDI, ORI, XORI, SLTI, SLTIU, SLLI, SRLI, SRAI | 9 |
| U-Type (Upper Immediate) | LUI, AUIPC | 2 |
| Memory | LW, SW | 2 |
| Branch | BEQ | 1 |
| Jump | JAL | 1 |
| System / Halt | EBREAK | 1 |
| **Total** | – | **26** |

I used Claude to identify particularly challenging hardware implementations required by certain instructions and recommend instructions to be cut as follows:

* **Single-flag branching (`BEQ` only)** – The ALU only needs to output a zero flag. This avoids building a separate branch comparator unit for `<`, `>=`, and unsigned comparisons without the loss of expressive power. Any branch (`BNE`, `BLT`, `BGE`) can still be synthesized in software by pairing `SLT` / `SLTU` with `BEQ` against `x0`.
* **Word-aligned memory (`LW` / `SW` only)** – Dropping `LB`, `LH`, `SB`, and `SH` eliminates byte-lane masking, read-modify-write logic, and sub-word sign-extension hardware in data memory.
* **Skipping `MUL` and `JALR`** – Skipping `MUL` avoids consuming FPGA DSP blocks or long combinational multiply paths. Skipping `JALR` simplifies the `next_pc` mux by removing additional paths.
* **Replacing TinyRV2’s FIFO-backed CSRs with `EBREAK` + direct `a0` readout** – Removes an entire CSR register file and stall controller, making the CPU self-contained on the FPGA.

Compared to the Batten TinyRV2 set, our ISA omits 9 instructions: `MUL`, `JALR`, `CSRR`, `CSRW`, `BNE`, `BLT`, `BGE`, `BLTU`, and `BGEU`. We have also added the `EBREAK` instruction as part of our method to interface with the CPU via the DE1-SoC.

I’ve dubbed my implementation “TinyRV-26”. This 26-instruction subset achieves the reduction in hardware complexity Dr. Jamieson advised.

---

## CPU Instruction Pipeline

We will orient our discussion around a high-level overview of the algorithm a CPU executes. A CPU instruction pipeline classically follows five stages throughout the datapath:

1. **Fetch** (IF – Instruction Fetch)
2. **Decode** (ID – Instruction Decode)
3. **Execute** (EX)
4. **Memory** (MEM)
5. **Writeback** (WB)

These stages and the execution of their various functionalities rely on several core internal components we will define and implement later. The top-level module brings these components together to form a functional single-cycle CPU core.

---

## System Overview and Architecture

A block diagram of the completed cpu core, including fpga control, is show below:

```mermaid
flowchart LR
    %% FPGA Board Inputs
    subgraph BOARD_IN["FPGA Board Inputs"]
        direction TB
        CLK50(["CLOCK_50"])
        KEY0(["KEY[0] (Reset)"])
        KEY1(["KEY[1] (Start)"])
        SW(["SW[3:0] (Program 0..9)"])
    end

    %% Input Conditioning & Edge Detection
    subgraph INPUT_COND["Input Conditioning"]
        direction TB
        INV["Active-Low Inverters<br/>reset = ~KEY[0]<br/>key_start_raw = ~KEY[1]"]
        START_DB["Debouncer (START_DB)<br/>DEBOUNCE_CYCLES = 500,000"]
        EDGE_DET["Rising-Edge Detector<br/>key_start && !start_previous"]
    end

    %% Main Controller FSM
    subgraph CTRL_FSM["Program Controller"]
        direction TB
        FSM["Main Controller FSM<br/>IDLE -> LOAD -> RUN -> DONE"]
        PROG_REG["Program & PC Registers<br/>program_number [3:0]<br/>start_pc = {16'b0, SW[3:0], 12'b0}"]
    end

    %% RISC-V Core
    subgraph CPU_SUB["Processor Core"]
        direction TB
        CPU["tiny_riscv (CPU)<br/>32-bit RISC-V Core"]
    end

    %% Result Memory & Display Mux
    subgraph RES_MEM["Result Storage & Selection"]
        direction TB
        RES_ARR["Result Memory<br/>results[0:9] (10 x 32-bit)"]
        DISP_MUX["Display Selector<br/>display_data = results[program_number]"]
    end

    %% 7-Segment Display Outputs
    subgraph HEX_OUT["7-Segment Display Outputs"]
        direction TB
        DEC["DEC0 .. DEC5<br/>seven_segment_decoder (x6)<br/>Nibbles [3:0] .."]
        HEX(["HEX0 .. HEX5 [6:0]"])
    end

    %% --- Clock & Reset Distribution ---
    CLK50 -->|"clk"| START_DB
    CLK50 -->|"clk"| EDGE_DET
    CLK50 -->|"clk"| FSM
    CLK50 -->|"clk"| CPU
    KEY0 --> INV
    INV -.->|"reset"| START_DB
    INV -.->|"reset"| EDGE_DET
    INV -.->|"reset"| FSM
    INV -.->|"reset"| RES_ARR

    %% --- Start Button Path ---
    KEY1 --> INV
    INV -->|"key_start_raw"| START_DB
    START_DB -->|"key_start"| EDGE_DET
    EDGE_DET -.->|"start_pressed"| FSM

    %% --- Program Selection & FSM Control ---
    SW -->|"SW[3:0] <= 9"| FSM
    SW -->|"SW[3:0]"| PROG_REG
    FSM -.->|"latch on start"| PROG_REG
    PROG_REG -->|"start_pc [31:0]"| CPU
    FSM -.->|"cpu_reset, cpu_enable, cpu_load_pc"| CPU
    CPU -.->|"cpu_done"| FSM

    %% --- Result Capture & Display Datapath ---
    CPU -->|"cpu_result [31:0]"| RES_ARR
    FSM -.->|"write on cpu_done"| RES_ARR
    PROG_REG -->|"write index"| RES_ARR
    PROG_REG -->|"read index"| DISP_MUX
    RES_ARR -->|"results[0:9]"| DISP_MUX
    DISP_MUX -->|"display_data [23:0]"| DEC
    DEC -->|"7-seg encoding"| HEX
```
[Open Interactive tiny_riscv_onfpga_tb Testbench Diagram](https://curtisk4-source.github.io/TinyRV-26/blockdiagram_control.html)

A summary of the signal flow is as follows:

* `SW[3:0]` selects from one of 10 predefined program slots. These slots contain preloaded compiled C-code tests of the CPU’s functionality and are discussed in more detail later. `KEY[1]` is debounced to trigger the FPGA FSM, which sets `start_pc = {16'b0, SW[3:0], 12'b0}` and starts `tiny_riscv`.
* `pc` fetches from the 256-word `instruction_memory` ROM, `control_unit` decodes the instruction, and `alu`/`data_memory` execute and write back to `register_file`.
* When `EBREAK` (defined as `0x00100073`) is reached, `done` asserts and the FSM latches `a0` into `results[program_number]`. This result is displayed on `HEX5`–`HEX0` via `seven_seg_decoder`.

A more detailed, datapath-only diagram of the `tiny_riscv` module will be presented after we cover the exact implementation of each core internal component of the CPU in the following sections.