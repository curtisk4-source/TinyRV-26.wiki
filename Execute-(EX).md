# Execute (EX)

The Execute step performs arithmetic, logical, shift, and comparison operations in the ALU, computes effective memory addresses for loads and stores, and evaluates conditional branch outcomes and jump target addresses.

---

## Arithmetic Logic Unit (ALU)

A purely combinational 32-bit execution unit that implements all ten RV32I arithmetic, bitwise, shift, and comparison operations driven by the 4-bit `alu_op` control signal.

```verilog
module alu (
    input  wire [31:0] a,
    input  wire [31:0] b,
    input  wire [3:0]  alu_op,
    output reg  [31:0] result,
    output wire        zero
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `a` | Input | 32 | Operand A: `rs1_data` for standard ops, or `pc` when `auipc_sel = 1` |
| `b` | Input | 32 | Operand B: `rs2_data` when `alu_src = 0`, or `imm` when `alu_src = 1` |
| `alu_op` | Input | 4 | 4-bit operation selector driven directly by `control_unit` |
| `result` | Output | 32 | 32-bit ALU output routed to write-back mux and `data_memory` address bus |
| `zero` | Output | 1 | Asserted (`1'b1`) when `result == 32'b0`; used for `BEQ`/`BNE` evaluation |

The ALU is implemented as a single combinational `case (alu_op)` block. Per the RV32I specification, all shift operations (`SLL`, `SRL`, `SRA`) mask the shift amount to the lower 5 bits (`b[4:0]`), and signed operations (`SRA`, `SLT`) explicitly cast operands using `$signed()` so Verilog does not default to unsigned arithmetic:

```verilog
always @(*) begin
    case (alu_op)
        4'b0000: result = a + b;                                          // ADD
        4'b0001: result = a - b;                                          // SUB
        4'b0010: result = a & b;                                          // AND
        4'b0011: result = a | b;                                          // OR
        4'b0100: result = a ^ b;                                          // XOR
        4'b0101: result = a << b[4:0];                                    // SLL
        4'b0110: result = a >> b[4:0];                                    // SRL
        4'b0111: result = $signed(a) >>> b[4:0];                          // SRA
        4'b1000: result = ($signed(a) < $signed(b)) ? 32'd1 : 32'd0;      // SLT
        4'b1001: result = (a < b) ? 32'd1 : 32'd0;                        // SLTU
        default: result = 32'b0;
    endcase
end

assign zero = (result == 32'b0);
```

Because `result` also serves as the effective byte address for `LW`/`LH`/`LB`/`LHU`/`LBU` and `SW`/`SH`/`SB`, the `ADD` path doubles as the address calculation unit (`rs1_data + imm`) without requiring a separate memory-address adder.

### ALU Verification Coverage (`alu_tb.v`)

Checking `alu.v` across all 10 operations, edge cases, and flag behavior:

| Test Category | Verification Scope |
| :--- | :--- |
| Arithmetic (`ADD`, `SUB`) | Verifies positive/negative addition and subtraction, 32-bit unsigned wraparound, signed overflow boundaries (`0x7FFFFFFF`, `0x80000000`), and `zero` flag assertion. |
| Bitwise Logic (`AND`, `OR`, `XOR`) | Confirms bit-level masking, setting, and toggling across alternating patterns (`0xAAAAAAAA`, `0x55555555`, `0xFFFFFFFF`, `0x00000000`). |
| Shifts (`SLL`, `SRL`, `SRA`) | Verifies shift amounts from 0 to 31, confirms upper bits `b[31:5]` are ignored, and validates sign-bit preservation on negative inputs for `SRA` vs. zero-fill for `SRL`. |
| Comparisons (`SLT`, `SLTU`) | Tests signed vs. unsigned ordering (e.g., `-1` vs. `+1` returning `1` for `SLT` and `0` for `SLTU`) and equality cases returning `0`. |
| Invalid Opcodes | Confirms undefined `alu_op` values cleanly default to `32'h00000000` with `zero = 1'b1`. |

---

## Execute-Stage Routing & Branch Logic

Inside the top-level CPU datapath (`cpu.v`), combinational multiplexers and adders surround the ALU to select operands and resolve control flow within the same cycle.

### Operand Selection

```verilog
wire [31:0] alu_a = auipc_sel ? pc  : rs1_data;
wire [31:0] alu_b = alu_src   ? imm : rs2_data;
```

- **`auipc_sel`**: Routes the current `pc` into ALU operand A for `AUIPC` (`pc + imm`), while all other instructions use `rs1_data`.
- **`alu_src`**: Routes the sign-extended `imm` into ALU operand B for I-type ALU ops, loads, stores, and `AUIPC`, while R-type and branch instructions use `rs2_data`.

### Branch Evaluation & Next-PC Calculation

Conditional branches (`BEQ`, `BNE`, `BLT`, `BGE`) evaluate `rs1_data` against `rs2_data` based on `funct3`, while `JAL` forces an unconditional jump:

```verilog
wire [31:0] pc_plus_4     = pc + 32'd4;
wire [31:0] branch_target = pc + imm;

reg branch_taken;
always @(*) begin
    case (funct3)
        3'b000:  branch_taken = (rs1_data == rs2_data);                   // BEQ
        3'b001:  branch_taken = (rs1_data != rs2_data);                   // BNE
        3'b100:  branch_taken = ($signed(rs1_data) <  $signed(rs2_data)); // BLT
        3'b101:  branch_taken = ($signed(rs1_data) >= $signed(rs2_data)); // BGE
        default: branch_taken = 1'b0;
    endcase
end

wire take_branch = (branch && branch_taken) || jump;
wire [31:0] next_pc = take_branch ? branch_target : pc_plus_4;
```

When `take_branch` is asserted, `next_pc` steers `program_counter` directly to `pc + imm` on the next rising clock edge; otherwise, execution advances sequentially to `pc + 4`.