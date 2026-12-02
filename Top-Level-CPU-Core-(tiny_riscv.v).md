# Top-Level CPU Core (`tiny_riscv.v`)

Our top-level module `tiny_riscv.v` integrates the 9 core elements into a single-cycle core. The core datapath follows the block diagram below.

```mermaid
flowchart LR
    %% Top-Level I/O
    subgraph IO_IN [Top-Level Inputs]
        direction TB
        IN_EN([enable])
        IN_LOADPC([load_pc])
        IN_STARTPC(["start_pc [31:0]"])
    end

    subgraph IO_OUT [Top-Level Outputs]
        direction TB
        OUT_DONE([done])
        OUT_RES(["result [31:0]"])
    end

    %% Global Control & Stall
    subgraph CTRL_SYS [Halt & Load-Stall Control]
        direction TB
        HALT["Halt Control<br/>EBREAK == 32'h00100073<br/>halted / cpu_active"]
        STALL["Load Stall Control<br/>1-Cycle Sync DMEM<br/>load_wait / load_stall"]
    end

    %% Fetch Stage
    subgraph FETCH [Fetch]
        direction TB
        PC["Program Counter<br/>PC"]
        PC4((+4))
        IMEM["Instruction Memory<br/>IMEM"]
        PCL["PC Logic<br/>PCL"]
    end

    %% Decode Stage
    subgraph DECODE [Decode & Control]
        direction TB
        DEC["Instruction Decoder<br/>opcode, rd, rs1, rs2,<br/>funct3, funct7"]
        CU["Control Unit<br/>CU"]
        RF["Register File<br/>RF"]
        IG["Immediate Generator<br/>IG"]
    end

    %% Execute Stage
    subgraph EXEC [Execute]
        direction TB
        MUX_A{"ALU A Mux<br/>opcode"}
        MUX_B{"ALU B Mux<br/>ALUSrc"}
        ALU[ALU]
    end

    %% Memory Stage
    subgraph MEM [Memory]
        direction TB
        DMEM["Data Memory<br/>DMEM"]
    end

    %% Writeback Stage
    subgraph WRITEBACK [Writeback]
        direction TB
        WB_CTRL["Writeback Control<br/>opcode -> WritebackSel"]
        WB["Writeback Mux<br/>WB"]
    end

    %% --- Top-Level Connections ---
    IN_EN -.-> HALT
    IN_LOADPC -.-> PC
    IN_LOADPC -.-> STALL
    IN_STARTPC --> PC
    HALT -.->|halted| OUT_DONE
    RF -->|reg_a0| OUT_RES

    %% --- Halt & Stall Signals ---
    IMEM -.->|instruction| HALT
    HALT -.->|cpu_active| STALL
    HALT -.->|cpu_active| RF
    HALT -.->|cpu_active| DMEM
    CU -.->|MemRead| STALL
    STALL -.->|!load_stall| PC
    STALL -.->|!load_stall| RF

    %% --- Fetch Datapath ---
    PCL -->|next_pc| PC
    PC -->|pc| IMEM
    PC -->|pc| PC4
    PC -->|pc| PCL
    PC -->|pc| MUX_A
    IMEM -->|instruction| DEC
    IMEM -->|instruction| IG

    %% --- Decode Datapath & Control ---
    DEC -->|opcode, funct3, funct7| CU
    DEC -->|rs1, rs2, rd| RF
    DEC -.->|opcode| MUX_A
    DEC -.->|opcode| WB_CTRL
    CU -.->|ImmSrc| IG
    CU -.->|RegWrite| RF
    CU -.->|ALUSrc| MUX_B
    CU -.->|ALUControl| ALU
    CU -.->|MemRead, MemWrite| DMEM
    CU -.->|Branch, Jump| PCL

    %% --- Execute Datapath ---
    RF -->|reg_data1| MUX_A
    RF -->|reg_data2| MUX_B
    RF -->|reg_data2| DMEM
    IG -->|immediate| MUX_B
    IG -->|immediate| PCL
    IG -->|immediate| WB
    MUX_A -->|alu_input_a| ALU
    MUX_B -->|alu_input_b| ALU

    %% --- Memory & Branch Feedback ---
    ALU -->|alu_result / Address| DMEM
    ALU -->|alu_result| WB
    ALU -.->|zero| PCL

    %% --- Writeback Datapath ---
    DMEM -->|memory_data| WB
    PC4 -->|pc_plus4| WB
    WB_CTRL -.->|WritebackSel| WB
    WB -->|writeback_data| RF
```
[Open Interactive tiny_riscv Block Diagram](https://curtisk4-source.github.io/TinyRV-26/tiny_riscv%20Core%20Datapath%20Block%20Diagram%20%28IF%20%E2%86%92%20ID%20%E2%86%92%20EX%20%E2%86%92%20MEM%20%E2%86%92%20WB%29.html)

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `clk` | Input | 1 | System clock driving sequential state (`PC`, `RF`, `DMEM`, `halted`, `load_wait`) |
| `reset` | Input | 1 | Synchronous active-high reset; clears `PC`, `RF`, `DMEM`, `halted`, and `load_wait` |
| `enable` | Input | 1 | External run/pause gate; execution progresses only when `enable && !halted` |
| `load_pc` | Input | 1 | Loads `start_pc` into `program_counter` and resets `load_wait` |
| `start_pc` | Input | 32 | Custom entry-point address for starting execution at a chosen program offset |
| `done` | Output | 1 | Asserted (`1`) once the processor fetches and latches an `EBREAK` instruction |
| `result` | Output | 32 | Direct combinational tap of register `a0` (`x10`) exposing the program's return value |

---

## Module Integration

The connections between modules allowing them to work together are summarized in the table below:

| Instance | Module | Key Top-Level Connections |
| :--- | :--- | :--- |
| `PC` | `program_counter` | Gated by `cpu_active && !load_stall`; fed by `PCL.NextPC` (or `start_pc` when `load_pc` is high). |
| `IMEM` | `instruction_memory` | Combinational lookup indexed by `pc`; feeds field slicers, `IG`, and the `EBREAK` comparator. |
| `CU` | `control_unit` | Decodes `opcode`, `funct3`, `funct7` into datapath control signals (`RegWrite`, `ALUSrc`, `MemRead`, `MemWrite`, `Branch`, `Jump`, `ALUControl`, `ImmSrc`). |
| `RF` | `register_file` | Reads `rs1`/`rs2` and taps `read_a0` → `result`. Writes gated by `RegWrite && cpu_active && !load_stall`. |
| `IG` | `immediate_generator` | Extracts sign-extended 32-bit immediate using `ImmSrc`; fans out to ALU input B, `WB`, and both `PCL` offset ports. |
| `ALU` | `alu` | Operates on muxed `alu_input_a`/`alu_input_b`; outputs `alu_result` (to `DMEM.Address` and `WB`) and `zero` (to `PCL`). |
| `DMEM` | `data_memory` | Synchronous read/write memory enabled by `cpu_active`; receives `alu_result` as address and `reg_data2` as store payload. |
| `WB` | `writeback` | Selects `writeback_data` from `alu_result`, `memory_data`, `pc_plus4`, or `immediate` using local `WritebackSel`. |
| `PCL` | `pc_logic` | Computes `next_pc` from `pc`, `immediate` (wired to both `BranchImmediate` and `JumpImmediate`), `Branch`, `Jump`, and `zero`. |

---

## Execution Control & Halt Logic

Part of our FPGA control, an internal `cpu_active = enable && !halted` signal acts as the master execution gate across `PC`, `RF`, `DMEM`, and the stall controller. A combinational comparator continuously checks `instruction == 32'h00100073` (`EBREAK`) such that on the next rising clock edge, while `cpu_active` is asserted, `halted` latches to `1`, driving `done` high and freezing state until `reset` is asserted. Recall we've exposed `read_a0` directly to `result`, allowing a testbench or wrapper FPGA module to read the final computation as soon as `done` goes high:

```verilog
reg halted;
wire cpu_active;

assign cpu_active = enable && !halted;
assign done = halted;
```

> **Note:** `halted` is cleared only by `reset`, not by `load_pc`. To run a second program at a new `start_pc` after `done` asserts, `reset` must pulse.

---

## Two-Cycle Synchronous Load Stall

Here we see the solution to the largest problem I encountered. Recall that `data_memory` performs synchronous reads (producing `ReadData` on the clock edge after `Address` is presented), so a single-cycle `LW` would capture stale memory data. The implementation of a two-cycle synchronous load stall in our top-level module resolves these timing issues.

Using a 1-bit state register (`load_wait`) and a combinational stall signal (`load_stall = cpu_active && MemRead && !load_wait`), the following occurs:

* **Cycle 1 (`MemRead = 1`, `load_wait = 0` → `load_stall = 1`):** `PC.enable` and `RF.reg_write` are deasserted, holding the `LW` instruction in place and blocking premature writeback. At the same time, `DMEM.MemRead` remains asserted such that `DMEM` latches the requested word on the clock edge, and `load_wait` transitions to `1`.
* **Cycle 2 (`MemRead = 1`, `load_wait = 1` → `load_stall = 0`):** `memory_data` now holds the valid loaded word. `RF.reg_write` and `PC.enable` are asserted, committing the loaded word to `rd`, advancing `PC` to `next_pc`, and clearing `load_wait` back to `0`.

```verilog
reg load_wait;
wire load_stall;

assign load_stall = cpu_active && MemRead && !load_wait;

always @(posedge clk) begin
	if (reset || load_pc)
		load_wait <= 1'b0;
	else if (load_stall)
		load_wait <= 1'b1;
	else if (cpu_active)
		load_wait <= 1'b0;
end
```

---

## Instruction Unpacking & Writeback Selection

The instruction needs to be unpacked into appropriate fields (`opcode`, `rd`, `funct3`, `rs1`, `rs2`, `funct7`):

```verilog
wire [6:0] opcode;
wire [4:0] rd_field;
wire [4:0] rs1_field;
wire [4:0] rs2_field;
wire [2:0] funct3;
wire [6:0] funct7;

assign opcode    = instruction[6:0];
assign rd_field  = instruction[11:7];
assign rs1_field = instruction;
assign rs2_field = instruction;
assign funct3    = instruction;
assign funct7    = instruction;

wire [4:0] rd;
wire [4:0] rs1;
wire [4:0] rs2;

assign rd  = rd_field;
assign rs1 = rs1_field;
assign rs2 = rs2_field;
```

Instead of using the 1-bit `MemToReg` flag from `CU`, the top-level module derives the 2-bit `WritebackSel` directly from the `opcode`:

```verilog
wire [1:0] WritebackSel;
reg [1:0] writeback_select;

always @(*) begin
	case (opcode)
		7'b0000011:
			writeback_select = 2'b01;
		7'b1101111:
			writeback_select = 2'b10;
		7'b0110111:
			writeback_select = 2'b11;
		default:
			writeback_select = 2'b00;
	endcase
end

assign WritebackSel = writeback_select;
```
Note that halted is cleared only by reset, not by load_pc. To run a second program at a new start_pc after done asserts, reset must pulse.