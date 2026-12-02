# Execute (EX)

The Execute step carries out arithmetic, logical, shift, and comparison operations in the ALU, computes effective memory addresses for loads and stores, and resolves conditional branch outcomes and jump target addresses within the same cycle.

---

## Arithmetic Logic Unit (ALU)

A purely combinational 32-bit execution block implementing all ten RV32I arithmetic, bitwise, shift, and comparison operations. Driven by the 4-bit `alu_op` control signal, it produces a 32-bit computational `result` alongside a universal `zero` flag.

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
| `a` | Input | 32 | Operand A (`rs1_data` for standard ops, or `pc` when `auipc_sel = 1`) |
| `b` | Input | 32 | Operand B (`rs2_data` when `alu_src = 0`, or sign-extended `imm` when `alu_src = 1`) |
| `alu_op` | Input | 4 | 4-bit operation selector driven directly by `control_unit` |
| `result` | Output | 32 | Combinational 32-bit output (write-back value, `data_memory` address, or `0`/`1` comparison flag) |
| `zero` | Output | 1 | Asserted (`1'b1`) whenever `result == 32'b0`; used for `BEQ`/`BNE` evaluation |

### Operation Encoding

RV32I enforces specific hardware behaviors across its arithmetic, shift, and comparison instructions. Operations are encoded via `alu_op` as follows:

| `alu_op` | Operation | Expression | RV32I Instructions Served |
| :--- | :--- | :--- | :--- |
| `4'b0000` | `ADD` | `a + b` | `ADD`, `ADDI`, `LW`, `LH`, `LB`, `LHU`, `LBU`, `SW`, `SH`, `SB`, `AUIPC` |
| `4'b0001` | `SUB` | `a - b` | `SUB`, `BEQ`, `BNE` |
| `4'b0010` | `AND` | `a & b` | `AND`, `ANDI` |
| `4'b0011` | `OR` | `a \| b` | `OR`, `ORI` |
| `4'b0100` | `XOR` | `a ^ b` | `XOR`, `XORI` |
| `4'b0101` | `SLL` | `a << b[4:0]` | `SLL`, `SLLI` |
| `4'b0110` | `SRL` | `a >> b[4:0]` | `SRL`, `SRLI` |
| `4'b0111` | `SRA` | `$signed(a) >>> b[4:0]` | `SRA`, `SRAI` |
| `4'b1000` | `SLT` | `($signed(a) < $signed(b)) ? 32'd1 : 32'd0` | `SLT`, `SLTI` |
| `4'b1001` | `SLTU` | `(a < b) ? 32'd1 : 32'd0` | `SLTU`, `SLTIU` |
| `4'b1010`–`4'b1111` | Default | `32'b0` | Safe fallback (prevents latch inference) |

### Implementation Details

The ALU is implemented as a single combinational `case (alu_op)` block:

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

- **Address Calculation Reuse:** Because `result` also drives the effective byte address bus for loads (`LW`/`LH`/`LB`/`LHU`/`LBU`) and stores (`SW`/`SH`/`SB`), the `ADD` path doubles as the memory-address calculation unit (`rs1_data + imm`) without requiring a dedicated address adder.
- **5-Bit Shift Masking:** Per the RV32I specification, all three shift operations (`SLL`, `SRL`, `SRA`) index strictly on `b[4:0]`, ignoring upper bits `b[31:5]` (so shifting by 32 behaves as a shift by 0).
- **Explicit Signed Casting:** In Verilog, `>>>` degrades to a logical shift on unsigned operands. Wrapping `a` in `$signed(a)` enforces true sign-bit replication for `SRA`, while `$signed(a) < $signed(b)` cleanly separates signed `SLT` from unsigned `SLTU`.
- **Safe Default & Universal `zero` Flag:** An explicit `default: result = 32'b0;` prevents latch inference on unused `alu_op` encodings. Tapping `zero = (result == 32'b0)` after the `case` mux ensures the flag reflects the final ALU output across all operations.

### ALU Verification Coverage (`alu_tb.v`)

Checking `alu.v` across all 10 operations, edge cases, and flag behavior:

| Test Category | Verification Scope |
| :--- | :--- |
| Arithmetic (`ADD`, `SUB`) | Verifies positive/negative addition and subtraction, 32-bit unsigned wraparound, signed overflow boundaries (`0x7FFFFFFF`, `0x80000000`), and `zero` flag assertion. |
| Bitwise Logic (`AND`, `OR`, `XOR`) | Confirms bit-level masking, setting, and toggling across alternating patterns (`0xAAAAAAAA`, `0x55555555`, `0xFFFFFFFF`, `0x00000000`). |
| Shifts (`SLL`, `SRL`, `SRA`) | Verifies shift amounts from `0` to `31`, confirms upper bits `b[31:5]` are ignored, and validates sign-bit preservation on negative inputs for `SRA` vs. zero-fill for `SRL`. |
| Comparisons (`SLT`, `SLTU`) | Tests signed vs. unsigned ordering (e.g., `-1` vs. `+1` returning `1` for `SLT` and `0` for `SLTU`) and equality cases returning `0`. |
| Invalid Opcodes | Confirms undefined `alu_op` values cleanly default to `32'h00000000` with `zero = 1'b1`. |

---

## Execute-Stage Routing & Branch Logic

Inside the top-level CPU datapath (`cpu.v`), combinational multiplexers and adders surround the ALU to select operands and resolve control flow within the same clock cycle.

### Operand Selection

```verilog
wire [31:0] alu_a = auipc_sel ? pc  : rs1_data;
wire [31:0] alu_b = alu_src   ? imm : rs2_data;
```

- **`auipc_sel`**: Routes the current `pc` into ALU operand `a` for `AUIPC` (`pc + imm`), while all other instructions use `rs1_data`.
- **`alu_src`**: Routes the sign-extended `imm` into ALU operand `b` for I-type ALU ops, loads, stores, and `AUIPC`, while R-type and branch instructions use `rs2_data`.

### Branch Evaluation & Next-PC Calculation

Conditional branches (`BEQ`, `BNE`, `BLT`, `BGE`) evaluate `rs1_data` against `rs2_data` directly using `funct3`, while `JAL` forces an unconditional jump:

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