# Decode (ID)

The Decode step interprets the fetched 32-bit instruction word by generating datapath control signals, extracting and sign-extending immediate values, and reading source operands from the register file.

---

## Control Unit

A purely combinational decoder that inspects the instruction's `opcode`, `funct3`, and `funct7` fields to drive all datapath multiplexers, ALU operations, memory strobes, and halt signaling.

```verilog
module control_unit (
    input  wire [6:0] opcode,
    input  wire [2:0] funct3,
    input  wire [6:0] funct7,
    output reg        reg_write,
    output reg        alu_src,
    output reg        mem_read,
    output reg        mem_write,
    output reg [1:0]  wb_sel,
    output reg        branch,
    output reg        jump,
    output reg        auipc_sel,
    output reg [3:0]  alu_op,
    output reg        halt
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `opcode` | Input | 7 | Primary RV32I instruction format and class (`instruction[6:0]`) |
| `funct3` | Input | 3 | Sub-operation selector (`instruction[14:12]`) |
| `funct7` | Input | 7 | Secondary sub-operation selector (`instruction[31:25]`) for `SUB`/`SRA` |
| `reg_write` | Output | 1 | Enables synchronous write-back to `register_file` (`rd`) |
| `alu_src` | Output | 1 | Selects ALU operand B (`0` = `rs2_data`, `1` = `imm`) |
| `mem_read` | Output | 1 | Asserts a load operation (`LW`, `LH`, `LB`, `LHU`, `LBU`) and triggers `load_stall` |
| `mem_write` | Output | 1 | Enables a store operation (`SW`, `SH`, `SB`) in `data_memory` |
| `wb_sel` | Output | 2 | Selects write-back source: `2'b00` = ALU, `2'b01` = Memory, `2'b10` = `PC + 4`, `2'b11` = `imm` (`LUI`) |
| `branch` | Output | 1 | Enables conditional branch evaluation (`BEQ`, `BNE`, `BLT`, `BGE`) |
| `jump` | Output | 1 | Enables unconditional jump (`JAL`) |
| `auipc_sel` | Output | 1 | Selects `pc` instead of `rs1_data` as ALU operand A (`AUIPC`) |
| `alu_op` | Output | 4 | 4-bit operation code routed directly to `alu` |
| `halt` | Output | 1 | Asserts on `EBREAK` (`0x00100073`) to freeze execution and signal completion |

To prevent unintended latch inference during synthesis, the combinational `always @(*)` block begins by assigning safe, inactive defaults (`0` / `ALU_ADD`) to every output before entering the `case (opcode)` structure:

```verilog
always @(*) begin
    reg_write = 1'b0;
    alu_src   = 1'b0;
    mem_read  = 1'b0;
    mem_write = 1'b0;
    wb_sel    = 2'b00;
    branch    = 1'b0;
    jump      = 1'b0;
    auipc_sel = 1'b0;
    alu_op    = 4'b0000;
    halt      = 1'b0;

    case (opcode)
        7'b0110011: begin // R-Type
            reg_write = 1'b1;
            case (funct3)
                3'b000: alu_op = (funct7 == 7'b0100000) ? 4'b0001 : 4'b0000; // SUB : ADD
                3'b101: alu_op = (funct7 == 7'b0100000) ? 4'b0111 : 4'b0110; // SRA : SRL
                // ... remaining R-type funct3 encodings
            endcase
        end
        // ... I-Type, Load, Store, Branch, JAL, LUI, AUIPC, and SYSTEM (EBREAK)
    endcase
end
```

By decoding `opcode` alongside `funct3` and `funct7` in a single flat combinational block, the control unit eliminates the need for a separate secondary ALU-control module. Unrecognized opcodes fall through to the safe default state, executing harmlessly as NOPs without corrupting architectural state.

### Control Unit Verification Coverage (`control_unit_tb.v`)

Checking `control_unit.v` across 13 test groups (206 assertions):

| Test Category | Test Groups | Verification Scope |
| :--- | :--- | :--- |
| R-Type & I-Type ALU Ops | Groups 1–2 | Verifies all 10 R-type instructions (including `SUB`/`SRA` `funct7` differentiation) and all I-type immediate ALU instructions (`ADDI`, `ANDI`, `ORI`, `XORI`, `SLTI`, `SLTIU`, `SLLI`, `SRLI`, `SRAI`). |
| Memory & Upper Immediates | Groups 3–6 | Confirms `mem_read`/`mem_write`, `wb_sel`, and `alu_src` across all load (`LW`, `LH`, `LB`, `LHU`, `LBU`) and store (`SW`, `SH`, `SB`) variants, plus `LUI` (`wb_sel = 2'b11`) and `AUIPC` (`auipc_sel = 1`). |
| Control Flow & System | Groups 7–9 | Verifies `branch` for `BEQ`/`BNE`/`BLT`/`BGE`, `jump` and `wb_sel = 2'b10` for `JAL`, and `halt = 1` for `EBREAK`. |
| Invalid Opcodes & Defaults | Groups 10–13 | Confirms unsupported opcodes and invalid `funct3`/`funct7` combinations safely deassert all write/memory/branch/halt strobes without latching. |

---

## Immediate Generator

A combinational bit-scrambler and sign-extender that extracts the immediate field from any of the five RV32I immediate formats (I, S, B, U, J) and produces a 32-bit signed value.

```verilog
module imm_gen (
    input  wire [31:0] instruction,
    output reg  [31:0] imm
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `instruction` | Input | 32 | Full 32-bit instruction word from `instruction_memory` |
| `imm` | Output | 32 | Sign-extended 32-bit immediate routed to the ALU, branch/jump adders, and `LUI` write-back |

Because RISC-V keeps the sign bit fixed at `instruction[31]` across all formats, sign extension is handled directly through Verilog replication. The module inspects `instruction[6:0]` (the opcode) to select the exact bit-concatenation pattern:

```verilog
always @(*) begin
    case (instruction[6:0])
        // I-Type: Loads, ALU-Immediate
        7'b0000011, 7'b0010011:
            imm = {{20{instruction[31]}}, instruction};

        // S-Type: Stores
        7'b0100011:
            imm = {{20{instruction[31]}}, instruction, instruction[11:7]};

        // B-Type: Conditional Branches (LSB implicitly 0)
        7'b1100011:
            imm = {{19{instruction[31]}}, instruction[31], instruction[7],
                   instruction, instruction[11:8], 1'b0};

        // U-Type: LUI, AUIPC (lower 12 bits zeroed)
        7'b0110111, 7'b0010111:
            imm = {instruction, 12'b0};

        // J-Type: JAL (LSB implicitly 0)
        7'b1101111:
            imm = {{11{instruction[31]}}, instruction[31], instruction,
                   instruction[20], instruction, 1'b0};

        default:
            imm = 32'b0;
    endcase
end
```

B-Type and J-Type formats append a literal `1'b0` in bit 0 to enforce halfword-aligned branch and jump offsets, while U-Type shifts the 20-bit immediate into the upper bits for `LUI` and `AUIPC`.

### Immediate Generator Verification Coverage (`imm_gen_tb.v`)

Checking `imm_gen.v` across all five RV32I immediate formats:

| Test Category | Verification Scope |
| :--- | :--- |
| I-Type & S-Type | Verifies positive/negative sign extension, zero values, and boundary values (`+2047`, `-2048`) for loads, ALU immediates, and stores. |
| B-Type & J-Type | Confirms scrambled bit reassembly, implicit `1'b0` LSB alignment, and negative backward-branch/jump sign extension. |
| U-Type & Default | Verifies upper 20-bit placement with zeroed lower 12 bits for `LUI`/`AUIPC`, and confirms R-Type/unsupported opcodes output `32'h00000000`. |

---

## Register File

A 32 × 32-bit architectural register array (`x0`–`x31`) featuring two asynchronous combinational read ports and one synchronous write port.

```verilog
module register_file (
    input  wire        clk,
    input  wire        reset,
    input  wire        reg_write,
    input  wire [4:0]  rs1,
    input  wire [4:0]  rs2,
    input  wire [4:0]  rd,
    input  wire [31:0] write_data,
    output wire [31:0] rs1_data,
    output wire [31:0] rs2_data,
    output wire [31:0] a0_out
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `clk` | Input | 1 | 50 MHz system clock (`CLOCK_50`) |
| `reset` | Input | 1 | Synchronous reset; clears all 32 registers to `32'b0` |
| `reg_write` | Input | 1 | Write-enable strobe from `control_unit` (gated by `load_stall` / `halt` at top level) |
| `rs1` | Input | 5 | Source register 1 index (`instruction[19:15]`) |
| `rs2` | Input | 5 | Source register 2 index (`instruction[24:20]`) |
| `rd` | Input | 5 | Destination register index (`instruction[11:7]`) |
| `write_data` | Input | 32 | 32-bit result from the write-back multiplexer |
| `rs1_data` | Output | 32 | Asynchronous read data for `rs1` (hardwired to `0` if `rs1 == 5'd0`) |
| `rs2_data` | Output | 32 | Asynchronous read data for `rs2` (hardwired to `0` if `rs2 == 5'd0`) |
| `a0_out` | Output | 32 | Dedicated observation tap exposing `x10` (`a0`) to the FPGA hex display controller |

RISC-V mandates that register `x0` is permanently hardwired to zero. Both the read path and the synchronous write block enforce this invariant:

```verilog
reg [31:0] registers;
integer i;

// Synchronous reset and write port
always @(posedge clk) begin
    if (reset) begin
        for (i = 0; i < 32; i = i + 1)
            registers[i] <= 32'b0;
    end else if (reg_write && (rd != 5'd0)) begin
        registers[rd] <= write_data;
    end
end

// Asynchronous combinational read ports
assign rs1_data = (rs1 == 5'd0) ? 32'b0 : registers[rs1];
assign rs2_data = (rs2 == 5'd0) ? 32'b0 : registers[rs2];
assign a0_out   = registers[10];
```

Because reads are combinational, operands become available immediately during the Decode stage without adding a pipeline latency cycle. Exposing `registers[10]` (`a0`) directly allows the top-level FPGA wrapper to display program return values on the DE1-SoC seven-segment displays after `EBREAK`.

### Register File Verification Coverage (`register_file_tb.v`)

Checking `register_file.v` across read, write, reset, and `x0` protection behaviors:

| Test Category | Verification Scope |
| :--- | :--- |
| Reset & Initialization | Confirms synchronous reset clears all 32 registers (`x0`–`x31`) to `0x00000000`. |
| Hardwired `x0` Protection | Verifies that writing non-zero values to `rd = 5'd0` with `reg_write = 1` is ignored and `x0` always reads `0`. |
| Synchronous Write & Enable Gating | Confirms data latches on `posedge clk` only when `reg_write = 1`, and holds steady when `reg_write = 0`. |
| Dual-Port Combinational Reads | Verifies simultaneous independent reads on `rs1` and `rs2` (including reading the same register on both ports) and confirms `a0_out` tracks `x10`. |