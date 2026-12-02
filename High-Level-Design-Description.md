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

* `SW[3:0]` selects from one of 10 predefined program slots. These slots contain preloaded compiled C-code tests of the CPU's functionality and are discussed in more detail later. `KEY[1]` is debounced to trigger the FPGA FSM, which sets `start_pc = {16'b0, SW[3:0], 12'b0}` and starts `tiny_riscv`.
* `pc` fetches from the 256-word `instruction_memory` ROM, `control_unit` decodes the instruction, and `alu`/`data_memory` execute and write back to `register_file`.
* When `EBREAK` (defined as `0x00100073`) is reached, `done` asserts and the FSM latches `a0` into `results[program_number]`. This result is displayed on `HEX5`–`HEX0` via `seven_seg_decoder`.

A more detailed, datapath-only diagram of the `tiny_riscv` module will be presented after we cover the exact implementation of each core internal component of the CPU in the following sections.