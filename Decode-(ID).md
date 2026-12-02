# Decode (ID)

The Decode step interprets the fetched instruction to determine what operation to perform and which hardware component to activate. Simultaneously, the 32-bit instruction word is distributed across three parallel modules.

---

## Control Unit (CU)

A purely combinational main decoder that examines the 7-bit `opcode`, 3-bit `funct3`, and 7-bit `funct7` fields to assert the datapath control signals governing ALU execution, memory access, branching/jumping, and register writeback.

```verilog
module control_unit (
	input wire [6:0] opcode,
	input wire [2:0] funct3,
	input wire [6:0] funct7,
	
	output reg RegWrite,
	output reg ALUSrc,
	output reg MemWrite,
	output reg MemRead,
	output reg MemToReg,
	output reg Branch,
	output reg Jump,
	
	output reg [3:0] ALUControl,
	output reg [2:0] ImmSrc
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `opcode` | Input | 7 | Primary instruction format field (`instruction[6:0]`) |
| `funct3` | Input | 3 | Secondary operation / comparison / width selector (`instruction[14:12]`) |
| `funct7` | Input | 7 | Tertiary modifier (`instruction[31:25]`) for R-type and I-type shift instructions |
| `RegWrite` | Output | 1 | Enables writeback to destination register `rd` in `register_file` |
| `ALUSrc` | Output | 1 | Selects immediate (`1`) vs. `rs2` (`0`) for `alu.input_b` |
| `MemWrite` | Output | 1 | Enables synchronous write to M10K `data_memory` (`SW`) |
| `MemRead` | Output | 1 | Indicates a memory read (`LW`), triggering the 1-cycle `load_stall` in `tiny_riscv` |
| `MemToReg` | Output | 1 | Selects `data_memory` read data (`1`) vs. ALU/PC/Imm result (`0`) at writeback |
| `Branch` | Output | 1 | Qualifies conditional branch target selection when `alu.zero == 1` (`BEQ`) |
| `Jump` | Output | 1 | Forces unconditional PC jump and `PC + 4` link writeback (`JAL`) |
| `ALUControl` | Output | 4 | Selects one of 10 arithmetic, logic, shift, or comparison operations in `alu` |
| `ImmSrc` | Output | 3 | Selects immediate bit-unpacking format (I, S, B, U, or J) in `immediate_generator` |

Identical to combinational `always` blocks we’ve used in class, all write/control strobes are initialized to 0, `ALUControl` defaults to `ALU_ADD`, and `ImmSrc` (Immediate Source) defaults to `IMM_I`. As a result, any unsupported opcode (a consequence of our reduced instruction set), unimplemented `funct3` (e.g., `LB`, `SB`, or `BNE`), or `EBREAK` safely falls through as a NOP where nothing changes:

```verilog
always @(*) begin
	// Default values
	RegWrite   = 0;
	ALUSrc     = 0;
	MemWrite   = 0;
	MemRead    = 0;
	MemToReg   = 0;
	Branch     = 0;
	Jump       = 0;
	ALUControl = ALU_ADD;
	ImmSrc     = IMM_I;
```

The `opcode` identifies the instruction family (R-type, I-type, S-type, etc.). Within a family, the exact operation selected is decoded using `funct3` and `funct7` as part of a two-level hierarchical decoding scheme:

1. `funct3` is a secondary selector within a family, identifying a group of operations (e.g., R-type arithmetic instructions with `funct3 = 000`).
2. `funct7` is a tertiary selector that picks out the exact operation within this group (e.g., `ADD` and `SUB`, both R-type with `funct3 = 000`, use `funct7 = 0000000` for `ADD` and `funct7 = 0100000` for `SUB`).

In our design, `funct3` secondary selection is implemented with a `case` statement and `funct7` tertiary selection is implemented with `if` statements within appropriate function cases:

```verilog
	case (opcode)
		// R-Type
		7'b0110011: begin
			RegWrite = 1;
			
			case (funct3)
				// ADD / SUB
				3'b000: begin
					if (funct7 == 7'b0000000)
						ALUControl = ALU_ADD;
					else if (funct7 == 7'b0100000)
						ALUControl = ALU_SUB;
					else begin
						RegWrite = 0;
						ALUControl = ALU_ADD;
					end
				end
				// and so on …
```

Note that don't-care (`–`) fields in non-shift I-type encodings—bits `[31:25]` (and `[14:12]` for J/U formats)—carry immediate operand bits rather than function codes, so they are left unconstrained.

An additional unique design choice is how `EBREAK` (`0x00100073`) handling falls into the CU’s `default` branch and is matched directly in `tiny_riscv.v` to assert `halt`/`done`:

```verilog
		default: begin
			// Unsupported instruction
		end
	endcase
end

endmodule
```

### Control Unit Verification Coverage (`control_unit_tb.v`)

Checking `control_unit.v` across 14 test groups (84 assertions):

| Test Category | Test Groups | Verification Scope |
| :--- | :--- | :--- |
| Valid Instruction Decoding | Groups 1–2, 4–5 | Verifies every control bit, `ALUControl`, and `ImmSrc` across all 10 R-type, 9 I-type ALU, `LW`, `SW`, `BEQ`, `JAL`, `LUI`, and `AUIPC` instructions. |
| Non-Shift I-Type Immediate Tolerance | Group 3 | Confirms `ADDI`, `SLTI`, `SLTIU`, and `XORI` accept arbitrary `funct7` bit patterns (`1111111`, `1010101`, `0101010`) since those bits hold signed immediate values. |
| Illegal Encoding Rejection | Groups 6–9 | Confirms invalid `funct7` fields (e.g., `MUL`'s `0000001`), unsupported sub-word loads/stores (`LB`, `LH`, `SB`, `SH`), unsupported branches (`BNE`, `BGEU`), and invalid opcodes safely deassert all write/branch strobes. |
| Combinational State Recovery | Groups 10, 14 | Ensures valid `ADD`, `LW`, and `JAL` instructions decode cleanly immediately following invalid opcodes without retaining stale outputs. |
| Exhaustive `funct3` & Unknown (`X`) Sweep | Groups 11–13 | Sweeps all 8 `funct3` combinations (`000`–`111`) for R-type and I-type opcodes and verifies unknown `X` bits on `opcode`, `funct3`, or `funct7` fall back to safe zero-write defaults. |

---

## Immediate Generator

A purely combinational bit-unpacking and sign-extension unit that extracts asymmetric immediate fields within a 32-bit RISC-V instruction and reconstructs an aligned, 32-bit signed constant selected by `ImmSrc` from the CU.

```verilog
module immediate_generator (
	input wire [31:0] instruction,
	input wire [2:0] imm_sel,
	
	output reg [31:0] immediate
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `instruction` | Input | 32 | Raw 32-bit instruction word fetched from `instruction_memory` |
| `imm_sel` | Input | 3 | 3-bit format selector (`ImmSrc`) driven by `control_unit` |
| `immediate` | Output | 32 | Sign-extended (or zero-padded for U-type) 32-bit immediate operand |

Across every signed RISC-V immediate format (I, S, B, and J), the MSB sign bit is always stored at bit 31 of the instruction word. This allows the hardware to replicate `instruction[31]` directly across the upper sign-extension bits in parallel with instruction decoding. RISC-V scrambles immediate bit positions so that `rs1` (`[19:15]`), `rs2` (`[24:20]`), and `rd` (`[11:7]`) remain in identical bit locations across all instruction formats, allowing `register_file` to read source operands before `control_unit` finishes decoding.

Inside the `always` block, `case (imm_sel)` reassembles each format via wire concatenation:

```verilog
always @(*) begin
	case (imm_sel)
		// I-type immediate
		IMM_I: begin
			immediate = {
				{20{instruction[31]}},
				instruction
			};
		end
		
		// S-type immediate
		IMM_S: begin
			immediate = {
				{20{instruction[31]}},
				instruction,
				instruction[11:7]
			};
		end
		// and so on…
```

The format-specific bit unpacking and alignment are as follows:

| `imm_sel` | Format | Instructions | 32-Bit Reconstruction (`immediate[31:0]`) | Key Architectural Detail |
| :--- | :--- | :--- | :--- | :--- |
| `3'b000` | `IMM_I` | `ADDI`, `SLTI`, `SLTIU`, `XORI`, `ORI`, `ANDI`, `LW` | `{{20{inst[31]}}, inst[31:20]}` | 12-bit signed constant; bit 31 extended across `[31:12]`. |
| `3'b001` | `IMM_S` | `SW` | `{{20{inst[31]}}, inst[31:25], inst[11:7]}` | Splits 12-bit store offset around `rs1`/`rs2` so source registers stay fixed. |
| `3'b010` | `IMM_B` | `BEQ` | `{{19{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0}` | 13-bit signed branch offset; `immediate[0]` hardcoded to 0 for 2-byte alignment. |
| `3'b011` | `IMM_U` | `LUI`, `AUIPC` | `{inst[31:12], 12'b0}` | 20-bit upper payload placed in `[31:12]` with `[11:0]` zero-filled. |
| `3'b100` | `IMM_J` | `JAL` | `{{11{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0}` | 21-bit signed jump offset; `immediate[0]` hardcoded to 0 for 2-byte alignment. |

As a slight optimization, `IMM_B` and `IMM_J` append `1'b0` at bit 0 so the output is already scaled in bytes, eliminating the need for a `<< 1` bit shifter in the PC target calculation (`pc + immediate`):

```verilog
		// B-type immediate
		IMM_B: begin
			immediate = {
				{19{instruction[31]}},
				instruction[31],
				instruction[7],
				instruction,
				instruction[11:8],
				1'b0
			};
		end

		// J-type immediate
		IMM_J: begin
			immediate = {
				{11{instruction[31]}},
				instruction[31],
				instruction,
				instruction[20],
				instruction,
				1'b0
			};
		end
```

The `default` branch assigns `immediate = 32'b0` to handle unused `imm_sel` encodings and keep the bus deterministic for test cases.

### Immediate Generator Verification Coverage (`immediate_generator_tb.v`)

Checking `immediate_generator.v` across 7 test groups (45 assertions):

| Test Category | Test Groups | Assertions | Verification Scope |
| :--- | :--- | :--- | :--- |
| Per-Format Boundary & Sign-Extension Tests | Groups 1–5 | 37 | Verifies zero, minimum positive (+1 / +2), maximum positive, minimum negative (-2048 / -4096 / -1048576), -1 / -2, and alternating `0x555` / `0xAAA` bit patterns across I (7), S (7), B (8), U (7), and J (8) formats, including LSB truncation on odd B/J inputs (`13'h1FFF`, `21'h1FFFFF`). |
| Dynamic Format Switching | Group 6 | 5 | Holds a fixed instruction word (`32'h7FF00013`) and sweeps `imm_sel` from `3'b000` to `3'b100`, confirming each format extracts its exact bit slice (`0x000007FF`, `0x000007E0`, `0x7FF00000`, `0x000FF7FE`). |
| Invalid Selector Handling | Group 7 | 3 | Verifies unallocated `imm_sel` codes (`3'b101`, `3'b110`, `3'b111`) cleanly output `32'h00000000`. |

---

## Register File

32 general-purpose 32-bit registers (`x0`–`x31`) required by RV32I, featuring two independent asynchronous read ports and one synchronous write port gated by `enable` and `reg_write`. It also includes hardware stack pointer initialization on reset and a dedicated observation tap of `a0` (`x10`).

```verilog
module register_file (
    input wire clk,
    input wire reset,
    input wire enable,

    input wire [4:0] rs1,
    input wire [4:0] rs2,

    input wire [4:0] rd,
    input wire [31:0] write_data,

    input wire reg_write,

    output wire [31:0] read_data1,
    output wire [31:0] read_data2,
    output wire [31:0] read_a0
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `clk` | Input | 1 | System clock driving synchronous writes and synchronous reset |
| `reset` | Input | 1 | Synchronous active-high reset; clears `x1`–`x31` and initializes `x2` (`sp`) |
| `enable` | Input | 1 | Global execution enable; blocks writes during stalls or halted states |
| `rs1` | Input | 5 | Source register 1 index (`instruction[19:15]`) |
| `rs2` | Input | 5 | Source register 2 index (`instruction[24:20]`) |
| `rd` | Input | 5 | Destination register index (`instruction[11:7]`) |
| `write_data` | Input | 32 | 32-bit writeback payload (ALU result, `LW` data, or `PC + 4` link address) |
| `reg_write` | Input | 1 | Writeback strobe driven by `control_unit.RegWrite` |
| `read_data1` | Output | 32 | Asynchronous 32-bit value of `rs1` (feeds `alu.input_a`) |
| `read_data2` | Output | 32 | Asynchronous 32-bit value of `rs2` (feeds `alu.input_b` mux and `data_memory` write data) |
| `read_a0` | Output | 32 | Direct combinational tap of `x10` (`a0`) for result display and verification |

The declaration `reg [31:0] registers [0:31];` implements the bank as a flip-flop array rather than M10K block RAM (a choice that led to a series of issues I had to debug that will be discussed at length later). A benefit of purely combinational reads is that `read_data1` and `read_data2` settle immediately in the same cycle the instruction is fetched and decoded, enabling a single-cycle execution path without needing an extra pipelining state.

In almost every RISC architecture, including RISC-V, the first general-purpose register, `x0` (ABI name `zero`), is hardwired to 0. We enforce this requirement conditionally by blocking any writes targeting `x0`. Because neither the read nor write ports access `registers[0]` and the reset loop starts at `i = 1`, Quartus automatically prunes the 32 unused flip-flops and guarantees `x0` is locked to 0 from cycle 1.

When `reset` is asserted, the `for` loop clears `x1` through `x31` to `32'b0`, and the trailing non-blocking assignment `registers[2] <= 32'h000003FC;` overrides `x2` (the stack pointer, `sp`) to the top word-aligned address of the 1 KB data memory. Initializing `sp` in hardware allows our C/assembly routines to allocate stack frames immediately without software setup. Additionally, gating writes with `enable && reg_write` prevents `EBREAK` or stalls from corrupting register state while the CPU is halted:

```verilog
always @(posedge clk) begin
    if (reset) begin
        for (i = 1; i < 32; i = i + 1)
            registers[i] <= 32'b0;

        registers[2] <= 32'h000003FC;
    end
    else if (enable && reg_write && rd != 5'd0) begin
        registers[rd] <= write_data;
    end
end

// Asynchronous register reads
assign read_data1 = (rs1 == 5'd0) ? 32'b0 : registers[rs1];
assign read_data2 = (rs2 == 5'd0) ? 32'b0 : registers[rs2];
```

Finally, to display the return value of our C-code test programs without consuming a read port, `assign read_a0 = registers[10];` mirrors the RISC-V return-value register `a0` to the top-level output (our seven-segment displays):

```verilog
// a0 = x10
assign read_a0 = registers[10];
```

### Register File Verification Coverage (`register_file_tb.v`)

Checking `register_file.v` across 11 test groups (45 assertions):

| Test Category | Test Groups | Assertions | Verification Scope |
| :--- | :--- | :--- | :--- |
| Reset & Stack Pointer Behavior | Groups 1, 10, 11 | 5 | Confirms `x1`–`x31` clear to 0, `x2` initializes to `32'h000003FC`, post-write resets wipe dirty state and `a0`, and `reset` beats simultaneous `enable && reg_write`. |
| Hardwired `x0` Immunity | Group 2 | 1 | Attempts to write 100 to `x0` with `enable = 1` and `reg_write = 1`, verifying both read ports still return 0. |
| Full Bank & Boundary Integrity | Groups 3, 4, 5 | 35 | Validates basic writes/reads, boundary indices (`x0`, `x1`, `x31`), signed/unsigned extremes (`0x80000000`, `0xFFFFFFFF`), and an exhaustive sweep of all 31 writable registers (`x1`–`x31`) with `a0` tracking `x10`. |
| Write Control Gating | Groups 6, 7 | 2 | Verifies writes are cleanly suppressed whenever either `enable = 0` or `reg_write = 0`, preserving prior register contents (`x5 = 500`, `x6 = 600`). |
| Overwrites & Dual-Port Independence | Groups 8, 9 | 2 | Confirms sequential writes to `x10` (100 → 200 → 300) update `read_data1`, `read_data2`, and `read_a0`, and verifies simultaneous independent reads of `x1` and `x31`. |