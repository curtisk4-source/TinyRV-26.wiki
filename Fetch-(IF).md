# Fetch (IF)

The Fetch step involves the CPU retrieving the next instruction from memory using the Program Counter (PC) to locate it and loading it into the instruction bus.

---

## Program Counter (PC)

A 32-bit synchronous state register that holds the current instruction byte address `pc` and controls execution flow, stalls, program slot loading, and halting.

The program counter is by far the easiest core component to implement in Verilog, and the module declaration is defined as follows:

```verilog
module program_counter (
	input wire clk,
	input wire reset,
	input wire enable,
	input wire load_pc,
	input wire [31:0] start_pc,
	input wire [31:0] next_pc,
	output reg [31:0] pc
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `clk` | Input | 1 | 50 MHz system clock (`CLOCK_50`) |
| `reset` | Input | 1 | Synchronous reset; initializes `pc` to `start_pc` |
| `enable` | Input | 1 | Advances `pc` to `next_pc` when high; freezes `pc` during `load_stall` or `EBREAK` |
| `load_pc` | Input | 1 | Loads `start_pc` into `pc` on program launch without requiring a full reset |
| `start_pc` | Input | 32 | Entry address of the selected program slot (`{16'b0, SW[3:0], 12'b0}`) |
| `next_pc` | Input | 32 | Next sequential (`PC + 4`), branch (`BEQ`), or jump (`JAL`) target address |
| `pc` | Output | 32 | Current byte address driven to `instruction_memory` and `PC + 4` / `AUIPC` logic |

We want to use a synchronous reset and control that maps cleanly onto logic elements of the FPGA and avoids reset-recovery timing issues that might occur. This can be achieved with a simple sequential logic block:

```verilog
always @(posedge clk) begin
	if (reset)
		pc <= start_pc;
	else if (load_pc)
		pc <= start_pc;
	else if (enable)
		pc <= next_pc;
end
```

While a standard RISC-V core uses a single fixed vector reset, our design diverges from this to enable functionality of the top-level FPGA controller we will discuss later. Both `reset` and `load_pc` initialize `pc <= start_pc`, allowing the controller to point the CPU directly to the 4 KB boundary of any of the 10 preloaded test programs. To further enable the FPGA control, this code enforces a strict control priority where `reset > load_pc > enable > Hold`.

### Program Counter Verification Coverage (`program_counter_tb.v`)

Checking `program_counter.v` across 16 test groups (32 assertions):

| Test Category | Test Groups | Verification Scope |
| :--- | :--- | :--- |
| Reset & Initialization | Groups 1–2, 13–14, 16 | Verifies synchronous reset to `0x00000000` and arbitrary `start_pc` values, mid-execution reset overrides, repeated resets, and clean sequential recovery after reset deasserts. |
| Normal & Non-Sequential Updates | Groups 3–6 | Tests sequential +4 increments, forward/backward jumps, jumps to `0x00000000`, repeated identical target addresses, and 32-bit boundary values (`0x00000001`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`). |
| Clock-Enable Gating | Groups 7–8, 15 | Confirms `pc` holds steady across multiple cycles when `enable = 0` (even as `next_pc` and `start_pc` change) and resumes immediately when `enable = 1`. |
| Load & Priority Arbitration | Groups 9–12 | Explicitly verifies that `load_pc` works independently of `enable`, `load_pc` overrides `enable`, and `reset` overrides both `load_pc` and `enable` simultaneously. |

---

## Instruction Memory

An asynchronous combinational 256-word read-only memory (ROM) that stores the 10 C-code demo programs precompiled for Verilog.

```verilog
module instruction_memory (
    input wire [31:0] pc,
    output reg [31:0] instruction
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `pc` | Input | 32 | Current byte address from `program_counter` |
| `instruction` | Output | 32 | Fetched 32-bit RV32I machine word (or `32'b0` if out of bounds) |

Implementation begins with ROM allocation and zero-initialization. The storage array is declared as a 256 × 32-bit word array (1 KB):

```verilog
// 256-word power-of-2 ROM storage
reg [31:0] memory [0:255];
```

Specific to our implementation, we load our precompiled test software into the instruction memory. Note that uninitialized bits (`X`) can cause problems during synthesis and testing. Inside the following `initial` block, all 256 words are explicitly zeroed to guarantee unused indices hold deterministic 0 values in simulation, and `$readmemh` loads programs 0 through 9 with exact start and end word indices:

```verilog
// Zero-initialize all 256 words, then load program files
initial begin
    for (i = 0; i < 256; i = i + 1) begin
        memory[i] = 32'b0;
    end

    $readmemh("../software/program0.mem", memory, 0, 15);
    $readmemh("../software/program1.mem", memory, 16, 31);
    $readmemh("../software/program2.mem", memory, 32, 46);
    $readmemh("../software/program3.mem", memory, 47, 62);
    $readmemh("../software/program4.mem", memory, 63, 74);
    $readmemh("../software/program5.mem", memory, 75, 87);
    $readmemh("../software/program6.mem", memory, 88, 113);
    $readmemh("../software/program7.mem", memory, 114, 123);
    $readmemh("../software/program8.mem", memory, 124, 132);
    $readmemh("../software/program9.mem", memory, 133, 158);
end
```

A main function of the instruction memory is virtual-to-physical compact address translation—an efficient structure mapping virtual addresses to physical addresses. Dedicating a 4 KB block to each of our ten programs would consume 40 KB of memory for 159 instructions. Instead, the module splits incoming `pc` addresses into two fields:

1. `assign program_number = pc[15:12];` identifies the active program slot matching the `start_pc` convention in `fpga.v`.
2. `assign program_offset = pc[11:2];` extracts the 10-bit word index within the 4 KB virtual slot, ignoring byte-offset bits `pc[1:0]` and upper bits.

A combinational `case` statement adds `program_offset[7:0]` to each program’s physical base index, packing all 159 instructions contiguously into `memory[0:158]`:

```verilog
always @(*) begin
    compact_address = 8'd0;
    valid_address   = 1'b0;

    case (program_number)
        4'd0: if (program_offset < 10'd16) begin
            compact_address = program_offset[7:0];
            valid_address   = 1'b1;
        end

        // and so on…

        4'd9: if (program_offset < 10'd26) begin
            compact_address = 8'd133 + program_offset[7:0];
            valid_address   = 1'b1;
        end

        default: begin
            valid_address = 1'b0;
        end
    endcase
end
```

The construction of these `if` statement conditions handles bounds checking and out-of-range protection.

Arguably the most important element, the final combinational block defines the asynchronous fetch path. Unlike `data_memory` (which uses M10K block RAM), `instruction_memory` reads combinationally. As soon as `program_counter` updates `pc` on a rising clock edge, the new instruction propagates through decode and executes within the same cycle, eliminating fetch stall states.

### Instruction Memory Verification Coverage (`instruction_memory_tb.v`)

Checking `instruction_memory.v` across 9 test groups (211 assertions):

| Test Category | Test Groups | Verification Scope |
| :--- | :--- | :--- |
| ROM Initialization & Word Indexing | Groups 1–2, 7 | Confirms `$readmemh` populates memory accurately and byte addresses (+0, +4, +8, +12, +16) map sequentially to words 0–15. |
| Alignment & Upper-Bit Masking | Groups 3, 6 | Verifies sub-word offsets (`pc[1:0] = 01, 10, 11`) map to the containing 32-bit word and upper bits `pc[31:16]` are ignored. |
| Combinational Read Timing | Group 4 | Confirms `instruction` updates combinationally without a clock edge whenever `pc` transitions forward or backward. |
| Multi-Program Slot Mapping | Groups 5, 9 | Verifies all 10 virtual entry points (`0x0000`–`0x9000`) and exhaustively checks every single instruction across all 10 programs (159 words total). |
| Out-of-Bounds Protection | Group 8 | Confirms offsets past a program's length (`0x00000040`), invalid program slots (`0x0000A000`), and `0xFFFFFFFF` cleanly return `32'h00000000`. |