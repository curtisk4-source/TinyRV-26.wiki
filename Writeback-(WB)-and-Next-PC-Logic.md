# Writeback (WB) & Next-PC Logic

---

## Writeback

A purely combinational 4-to-1 32-bit selector that routes the final instruction result back to `register_file.write_data`. Controlled by `WritebackSel`, it unifies all four required RV32I writeback sources (ALU computations, memory loads, jump return addresses, and upper immediates) onto a single writeback bus:

```verilog
module writeback (
	input wire [31:0] ALUResult,
	input wire [31:0] ReadData,
	input wire [31:0] PCPlus4,
	input wire [31:0] Immediate,
	input wire [1:0] WritebackSel,
	output reg [31:0] WriteData
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `ALUResult` | Input | 32 | Computed result from `alu.result` (arithmetic, logic, shift, compare, `AUIPC`) |
| `ReadData` | Input | 32 | Loaded 32-bit word from `data_memory.ReadData` (`LW`) |
| `PCPlus4` | Input | 32 | Sequential return address (`PC + 4`) for link-register saves (`JAL`, `JALR`) |
| `Immediate` | Input | 32 | Shifted 20-bit upper immediate from `immediate_generator` (`LUI`) |
| `WritebackSel` | Input | 2 | 2-bit channel selector driven by top-level `WritebackSel` |
| `WriteData` | Output | 32 | Selected 32-bit payload driving `register_file.write_data` |

### Selection Encoding

The selection encoding used via `WritebackSel` is defined as follows:

| `WritebackSel` | Selected Input | RV32I Instructions Served |
| :--- | :--- | :--- |
| `2'b00` | `ALUResult` | R-type (`ADD`–`SLTU`), I-type ALU (`ADDI`–`SRAI`), `AUIPC` |
| `2'b01` | `ReadData` | `LW` |
| `2'b10` | `PCPlus4` | `JAL`, `JALR` |
| `2'b11` | `Immediate` | `LUI` |
| `default` | `32'b0` | Safe simulation fallback for unknown (`X`/`Z`) select bits |

### Implementation Details

The implementation of this component is exceedingly simple. Rather than cascading two separate 2-to-1 muxes (e.g., `MemToReg`, `JumpToReg`, `LuiToReg`), I implemented a single 2-bit `WritebackSel` that drives all four writeback paths in one combinational `case` block, mapping directly to 4-to-6 input FPGA LUTs:

```verilog
always @(*) begin
	case (WritebackSel)
		// ALU result
		2'b00:
			WriteData = ALUResult;
		// Data memory
		2'b01:
			WriteData = ReadData;
		// PC + 4 (JAL)
		2'b10:
			WriteData = PCPlus4;
		// Immediate (LUI)
		2'b11:
			WriteData = Immediate;
		default:
			WriteData = 32'b0;
	endcase
end
```

In this module we actually cover all four binary encodings of a 2-bit signal, but we still include the explicit `default: WriteData = 32'b0;` to resolve unknown bits to `0` for our test cases. Note that because the `case` statement evaluates only the selected channel, values sitting on inactive inputs (e.g., an uninitialized `ReadData` during an `ADD` instruction) are isolated and will not corrupt `WriteData`.

### Writeback Verification Coverage (`writeback_tb.v`)

Checking `writeback.v` across 10 test groups (48 assertions):

| Test Category | Test Groups | Assertions | Verification Scope |
| :--- | :--- | :--- | :--- |
| Channel Routing & Data Boundaries | Groups 1–5 | 20 | Verifies all four channels (`2'b00`–`2'b11`) across distinct active values (`15`, `25`, `104`, `50`), all-zeros, `0xFFFFFFFF`, signed extremes (`0x7FFFFFFF`, `0x80000000`), and alternating bit patterns (`0xAAAAAAAA`, `0x55555555`). |
| Dynamic Reactivity | Groups 6, 7 | 14 | Confirms combinational tracking both when the active data input changes under a fixed `WritebackSel` and when `WritebackSel` cycles continuously across fixed inputs (`00` → `01` → `10` → `11` → `00`). |
| 4-State (`X`/`Z`) Safety & Isolation | Groups 8, 9, 10 | 14 | Verifies unknown/high-impedance select lines (`x0`, `0x`, `xx`, `z0`, `0z`, `zz`) hit `default` (`32'b0`), selected `X`/`Z` data propagates transparently, and unselected `X`/`Z` inputs are fully isolated from the output. |

---

## PC Logic

A combinational address-resolution block that computes the next instruction address (`NextPC`) fed back into `program_counter`. It evaluates the control-flow signals from `control_unit.v` alongside the ALU `Zero` flag to choose between an unconditional PC-relative jump (`JAL`), a taken conditional branch (`BEQ`), or standard sequential execution (`PC + 4`):

```verilog
module pc_logic (
	input wire [31:0] PC,
	input wire [31:0] BranchImmediate,
	input wire [31:0] JumpImmediate,
	input wire Branch,
	input wire Jump,
	input wire Zero,
	output reg [31:0] NextPC
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `PC` | Input | 32 | Current instruction address from `program_counter` |
| `BranchImmediate` | Input | 32 | Sign-extended B-type byte offset for conditional branches (`BEQ`) |
| `JumpImmediate` | Input | 32 | Sign-extended J-type byte offset for unconditional jumps (`JAL`) |
| `Branch` | Input | 1 | Branch enable control signal from `control_unit` |
| `Jump` | Input | 1 | Unconditional jump control signal from `control_unit` |
| `Zero` | Input | 1 | Equality flag from `alu` (asserted when `rs1 - rs2 == 0`) |
| `NextPC` | Output | 32 | Resolved 32-bit target address driving `program_counter` |

### Control-Flow Priority

Control-flow priority and address selection are defined as follows:

| `Jump` | `Branch` | `Zero` | `NextPC` Calculation | Execution Path |
| :--- | :--- | :--- | :--- | :--- |
| `1` | `X` | `X` | `PC + JumpImmediate` | Unconditional jump (`JAL`) — highest priority |
| `0` | `1` | `1` | `PC + BranchImmediate` | Conditional branch taken (`BEQ` when `rs1 == rs2`) |
| `0` | `1` | `0` | `PC + 32'd4` | Conditional branch not taken (`BEQ` when `rs1 != rs2`) |
| `0` | `0` | `X` | `PC + 32'd4` | Normal sequential instruction fetch |

### Implementation Details

This module is, similarly, extremely simple to implement. Per the priority above, conditional logic establishes strict precedence: `Jump` overrides `Branch` regardless of `Zero`; `Branch && Zero` redirects execution only when the instruction is a branch and the ALU confirms equality; all other combinations fall through to `PC + 32'd4`. Again, we include an `else` branch to ensure latch-free synthesis:

```verilog
always @(*) begin
	// JAL
	if (Jump) begin
		NextPC = PC + JumpImmediate;
	end
	// BEQ (Branch Taken)
	else if (Branch && Zero) begin
		NextPC = PC + BranchImmediate;
	end
	// Normal Execution
	else begin
		NextPC = PC + 32'd4;
	end
end

endmodule
```

### PC Logic Verification Coverage (`pc_logic_tb.v`)

Checking `pc_logic.v` across 8 test groups (34 assertions):

| Test Category | Test Groups | Assertions | Verification Scope |
| :--- | :--- | :--- | :--- |
| Sequential Execution | Group 1 | 3 | Verifies `PC + 4` from addresses `0`, `100`, and `256` with `Branch = 0`, `Jump = 0`. |
| Conditional Branching & Jumps | Groups 2, 3 | 7 | Checks taken vs. untaken `BEQ`, `JAL` target calculation, and edge offsets of `0` (self-loop) and `4`. |
| Signal Priority Enforcement | Group 4 | 4 | Confirms `Jump` overrides both taken and untaken branches, `Zero` alone does not alter jumps, and `Branch` without `Zero` stays sequential. |
| Negative Offsets (Backward Loops) | Groups 5, 6 | 6 | Tests two's-complement negative offsets (`-1`, `-2`, `-4`) on both `BranchImmediate` and `JumpImmediate`. |
| 32-Bit Wraparound & Signed Boundaries | Group 7 | 6 | Verifies modulo-2³² overflow (`0xFFFFFFFC + 4` → `0x00000000`, `0xFFFFFFFF + 4` → `0x00000003`, `0xFFFFFFFF + 1` → `0x00000000`), underflow from `0`, and crossing the signed boundary (`0x80000000 - 1` → `0x7FFFFFFF`). |
| Exhaustive Control Truth Table | Group 8 | 8 | Iterates through all 2³ = 8 binary combinations of `{Branch, Jump, Zero}` against a reference ternary expression. |