# Execute (EX)

The Execute step carries out the operation on hardware.

---

## Arithmetic Logic Unit (ALU)

A purely combinational 32-bit execution block implementing 10 arithmetic, logical, shift, and comparison operations. It produces a 32-bit computational result and a universal `zero` flag used downstream for branch resolution.

```verilog
module alu (
	input wire [31:0] input_a,
	input wire [31:0] input_b,

	input wire [3:0] alu_control,

	output reg [31:0] result,
	output wire zero
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `input_a` | Input | 32 | Operand A (`rs1` data from `register_file`, or `PC` / `0` via datapath mux) |
| `input_b` | Input | 32 | Operand B (`rs2` data or sign-extended immediate selected by `ALUSrc`) |
| `alu_control` | Input | 4 | Operation selector driven by `control_unit.ALUControl` |
| `result` | Output | 32 | Combinational 32-bit output (writeback value, `LW`/`SW` address, or `0`/`1` comparison flag) |
| `zero` | Output | 1 | High (`1'b1`) whenever `result == 32'b0`; feeds branch decision logic |

### Operation Encoding

Although we implemented a simple ALU in ECE287 lab assignments, this ALU has many differences. In addition to entirely new instructions (e.g., `SRA`, `SRL`), RV32I systems have specific operation behaviors we must follow. ALU operations are encoded via `alu_control` as follows:

| `alu_control` | Operation | Expression | RV32I Instructions Served |
| :--- | :--- | :--- | :--- |
| `4'b0000` | `ADD` | `input_a + input_b` | `ADD`, `ADDI`, `LW`, `SW`, `AUIPC`, `JALR`, `LUI` |
| `4'b0001` | `SUB` | `input_a - input_b` | `SUB`, `BEQ`, `BNE` |
| `4'b0010` | `AND` | `input_a & input_b` | `AND`, `ANDI` |
| `4'b0011` | `OR` | `input_a \| input_b` | `OR`, `ORI` |
| `4'b0100` | `XOR` | `input_a ^ input_b` | `XOR`, `XORI` |
| `4'b0101` | `SLL` | `input_a << input_b[4:0]` | `SLL`, `SLLI` |
| `4'b0110` | `SRL` | `input_a >> input_b[4:0]` | `SRL`, `SRLI` |
| `4'b0111` | `SRA` | `$signed(input_a) >>> input_b[4:0]` | `SRA`, `SRAI` |
| `4'b1000` | `SLT` | `($signed(input_a) < $signed(input_b)) ? 32'd1 : 32'd0` | `SLT`, `SLTI`, `BLT`, `BGE` |
| `4'b1001` | `SLTU` | `(input_a < input_b) ? 32'd1 : 32'd0` | `SLTU`, `SLTIU`, `BLTU`, `BGEU` |
| `4'b1010`–`4'b1111` | Default | `32'b0` | Safe fallback (prevents latch inference) |

### Shared Adder Optimization

As a slight optimization, `ADD` and `SUB` share a single 33-bit adder rather than inferring two separate 32-bit arithmetic chains. RV32I requires silent modular 32-bit wraparound behavior without overflow traps, so `arithmetic_temp[31:0]` discards the carry-out bit:

```verilog
assign is_sub = (alu_control == 4'b0001);

assign arithmetic_temp =
	{1'b0, input_a} +
	{1'b0, (input_b ^ {32{is_sub}})} +
	is_sub;

assign arithmetic_result = arithmetic_temp[31:0];
```

### Shifts, Signed Operations & Default Fallback

To comply with the requirements of RV32I shift operations, all three shifters (`SLL`, `SRL`, and `SRA`) index strictly on `input_b[4:0]` so the upper bits are ignored (e.g., shifting by 32 acts as a shift by 0).

While implementing `SRA`, I learned that in Verilog, `>>>` degrades to a logical shift on unsigned operands, which was producing incorrect results. Wrapping `input_a` in `$signed(input_a)` forces true sign-bit replication for `SRA`, while `$signed(input_a) < $signed(input_b)` clearly differentiates signed `SLT` from unsigned `SLTU`:

```verilog
// SHIFT RIGHT ARITHMETIC
4'b0111:
	result = $signed(input_a) >>> input_b[4:0];

// SET LESS THAN SIGNED
4'b1000:
	result = ($signed(input_a) < $signed(input_b)) ? 32'd1 : 32'd0;

// SET LESS THAN UNSIGNED
4'b1001:
	result = (input_a < input_b) ? 32'd1 : 32'd0;
```

Finally, an explicit `default: result = 32'b0;` prevents undefined behavior on unused `alu_control` codes.

### Universal `zero` Flag

The final line `assign zero = (result == 32'b0);` is incredibly important: this assignment taps the final output after the `case` mux rather than the internal `arithmetic_result` wire directly. This decision lets all instructions rely on the same 1-bit `zero` flag instead of needing extra comparison flags from the ALU. Without this, `zero` would only reflect `A + B` or `A - B` and several instructions (`BLT`, `BGE`, `BLTU`, and `BGEU`) would break if they checked `zero`.

However, a consequence of tapping after the `case` mux is a small addition to the end of the ALU's combinational path, introducing a slight delay such that `zero` settles after `result`. For our single-cycle core, this small delay is well worth the cleaner datapath. The ALU now only needs a 1-bit status port (`zero`), and downstream branch logic only has to decide between `zero == 1` or `zero == 0`.

### ALU Verification Coverage (`alu_tb.v`)

Checking `alu.v` across 12 test groups (81 assertions):

| Test Category | Test Groups | Assertions | Verification Scope |
| :--- | :--- | :--- | :--- |
| Shared Arithmetic (`ADD`, `SUB`) | Groups 1, 2 | 17 | Positive/zero identities, unsigned wraparound (`0xFFFFFFFF + 1`, `0 - 1`), signed overflow boundaries (`0x7FFFFFFF` ↔ `0x80000000`), and equal-operand zeroing. |
| Bitwise Logic (`AND`, `OR`, `XOR`) | Groups 3, 4, 5 | 14 | All-ones/all-zeros identities, complementary alternating bitmasks (`0xAAAAAAAA` vs. `0x55555555`), MSB isolation, and self-cancellation (`XOR`). |
| Barrel Shifters (`SLL`, `SRL`, `SRA`) | Groups 6, 7, 8 | 21 | Shift by `0`, `1`, `2`, `4`, and max `31`; MSB drop-off (`SLL`); zero-fill vs. sign-extension on negative/min-signed values (`SRL` vs. `SRA`); and 5-bit masking wraparound at shift amount `32`. |
| Signed & Unsigned Comparisons (`SLT`, `SLTU`) | Groups 9, 10 | 16 | Equal operands, positive/negative pairs, and critical sign-bit divergence cases (`0xFFFFFFFF` vs. `1`, `0x80000000` vs. `0x7FFFFFFF`, `0xFFFFFFFF` vs. `0x80000000`). |
| Unsupported Control Fallback | Group 11 | 6 | Exhaustively sweeps all six unused encodings (`4'b1010`–`4'b1111`), verifying deterministic `result = 0` and `zero = 1`. |
| Cross-Operation `zero` Flag Checks | Group 12 | 7 | Confirms `zero` asserts and deasserts accurately across `SUB`, `AND`, `XOR`, `ADD`, `SLT`, and `SLTU`. |