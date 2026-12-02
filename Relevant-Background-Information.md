# Introduction to ISAs and the TinyRV-26 Instruction Set

Modern processor design relies on an Instruction Set Architecture (ISA) to define the boundary between compiled software and physical digital logic. To establish this boundary cleanly, this project builds upon the open-standard RISC-V architecture and adapts it for the Intel Cyclone V FPGA used in ECE 287.

A CPU's ISA (Instruction Set Architecture) specifies the instructions a CPU can execute, data types and sizes, registers and their purposes, and memory addressing modes/virtual memory rules.

This implementation was inspired by a previous ECE 287 project completed by Gabe Littiken and Nat Wagner in the 2025–2026 Academic Year. Gabe and Nat successfully developed an RV32I Verilog CPU utilizing the RISC-V ISA. RISC (Reduced Instruction Set Computing) is an open-standard, simple, and efficient ISA that provides a great first step into the world of CPU design.

It is also important that we understand the compact code naming scheme **"RV32I"**:

* **"RV"** stands for "RISC-V," the ISA.
* **"32"** indicates the word length of the architecture—the width in bits of general-purpose registers and of the address space.
* **"I"** stands for "integer," meaning this is the base set of integer-only instructions and does not support floating-point (`F`), vector (`V`), or other extensions.

A full RV32I base integer instruction set supports 40 unique instructions (as of Version 2.1).

Following Dr. Jamieson's recommendation, I scaled back my implementation to a smaller instruction set. Dr. Jamieson pointed me in the direction of "Tiny RISC-V," which led me to the Cornell Tiny RISC-V specification developed by Christopher Batten in 2016.

In Batten's implementation, the Tiny RISC-V ISA is divided into two versions:

1. **TinyRV1** – Includes just 8 instructions.
2. **TinyRV2** – Includes 34 instructions and is suitable for running simple C programs.

My original project proposal outlined demonstrating functionality with compiled C programs, so I oriented my design around the TinyRV2 version. My final implementation settled somewhere between this implementation and full RV32I.

---

## TinyRV-26 Supported Instructions

Upon completion, my CPU supports a subset of 26 instructions from the base RV32I instruction set. These instructions are specified in the table below:

| Category | Supported Instructions | Count |
| :--- | :--- | :---: |
| **R-Type (Register ALU)** | `ADD`, `SUB`, `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA`, `SLT`, `SLTU` | 10 |
| **I-Type (Immediate ALU)** | `ADDI`, `ANDI`, `ORI`, `XORI`, `SLTI`, `SLTIU`, `SLLI`, `SRLI`, `SRAI` | 9 |
| **U-Type (Upper Immediate)** | `LUI`, `AUIPC` | 2 |
| **Memory** | `LW`, `SW` | 2 |
| **Branch** | `BEQ` | 1 |
| **Jump** | `JAL` | 1 |
| **System / Halt** | `EBREAK` | 1 |
| **Total** | — | **26** |

Compared to the Batten TinyRV2 set, our ISA omits 9 instructions: `MUL`, `JALR`, `CSRR`, `CSRW`, `BNE`, `BLT`, `BGE`, `BLTU`, and `BGEU`. We have also added the `EBREAK` instruction as part of our method to interface with the CPU via the DE1-SoC.

---

## Design Rationale for Instruction Cuts

I've dubbed my implementation **"TinyRV-26"**. This 26-instruction subset achieves the reduction in hardware complexity Dr. Jamieson advised. I used Claude to identify particularly challenging hardware implementations required by certain instructions and recommend instructions to be cut as follows:

1. **Single-flag branching (`BEQ` only)** – The ALU only needs to output a zero flag. This avoids building a separate branch comparator unit for `<`, `>=`, and unsigned comparisons without the loss of expressive power. Any branch (`BNE`, `BLT`, `BGE`) can still be synthesized in software by pairing `SLT` / `SLTU` with `BEQ` against `x0`.
2. **Word-aligned memory (`LW` / `SW` only)** – Dropping `LB`, `LH`, `SB`, and `SH` eliminates byte-lane masking, read-modify-write logic, and sub-word sign-extension hardware in data memory.
3. **Skipping `MUL` and `JALR`** – Skipping `MUL` avoids consuming FPGA DSP blocks or long combinational multiply paths. Skipping `JALR` simplifies the `next_pc` mux by removing additional paths.
4. **Replacing TinyRV2's FIFO-backed CSRs with `EBREAK` + direct `a0` readout** – Removes an entire CSR register file and stall controller, making the CPU self-contained on the FPGA.