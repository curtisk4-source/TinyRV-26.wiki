# CPU Instruction Pipeline

We will orient our discussion around a high-level overview of the algorithm a CPU executes. A CPU instruction pipeline classically follows five stages throughout the datapath:

1. **Fetch (`IF` – Instruction Fetch)**
2. **Decode (`ID` – Instruction Decode)**
3. **Execute (`EX`)**
4. **Memory (`MEM`)**
5. **Writeback (`WB`)**

These stages and the execution of their various functionalities rely on several core internal components we will define and implement later. The top-level module brings these components together to form a functional single-cycle CPU core.

---

## System Overview and Architecture

A block diagram of the completed CPU core, including FPGA control, is shown below:

<img width="1376" height="768" alt="FPGA Top-Level Wrapper (fpga v)   CPU Core System Block Diagram" src="https://github.com/user-attachments/assets/0e5e4554-6427-4283-9c71-f1a29df8fe63" />

A summary of the signal flow is as follows:

* `SW[3:0]` selects from one of 10 predefined program slots. These slots contain preloaded compiled C-code tests of the CPU's functionality and are discussed in more detail later. `KEY[1]` is debounced to trigger the FPGA FSM, which sets `start_pc = {16'b0, SW[3:0], 12'b0}` and starts `tiny_riscv`.
* `pc` fetches from the 256-word `instruction_memory` ROM, `control_unit` decodes the instruction, and `alu`/`data_memory` execute and write back to `register_file`.
* When `EBREAK` (defined as `0x00100073`) is reached, `done` asserts and the FSM latches `a0` into `results[program_number]`. This result is displayed on `HEX5`–`HEX0` via `seven_seg_decoder`.

A more detailed, datapath-only diagram of the `tiny_riscv` module will be presented after we cover the exact implementation of each core internal component of the CPU in the following sections.