# Memory (MEM)

The Memory step reads from or writes to data memory as specified by load (`LW`) and store (`SW`) instructions.

---

## Data Memory

10 KB (2,560 × 32-bit words) of synchronous read-write RAM targeted at Cyclone V M10K embedded block RAM. It enforces word-aligned addressing, bounds checking, and write gating.

```verilog
module data_memory (
    input  wire        clk,
    input  wire        reset,
    input  wire        enable,
    input  wire        MemRead,
    input  wire        MemWrite,
    input  wire [31:0] Address,
    input  wire [31:0] WriteData,
    output wire [31:0] ReadData
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `clk` | Input | 1 | System clock driving synchronous RAM reads, RAM writes, and `read_valid` |
| `reset` | Input | 1 | Synchronous active-high reset; blocks writes and forces `ReadData` to `0` |
| `enable` | Input | 1 | Global execution enable; gates writes and suppresses `ReadData` when low |
| `MemRead` | Input | 1 | Load strobe driven by `control_unit.MemRead` (`LW`) |
| `MemWrite` | Input | 1 | Store strobe driven by `control_unit.MemWrite` (`SW`) |
| `Address` | Input | 32 | Byte address computed by `alu.result` (`rs1 + imm`) |
| `WriteData` | Input | 32 | 32-bit store payload from `register_file.read_data2` (`rs2`) |
| `ReadData` | Output | 32 | Registered 32-bit load data (gated to `0` on invalid, disabled, or reset cycles) |

### M10K Block RAM Inference & Read-Before-Write Semantics

The 2,560 × 32-bit array is annotated with `(* ramstyle = "M10K" *)` and placed inside a minimal synchronous `always` block with no reset logic inside it. Hardware block RAMs cannot clear all words in a single clock cycle; adding a reset loop over memory would force Quartus to synthesize over 80,000 flip-flops instead of M10K blocks.

```verilog
// 2560 words x 32 bits -> Cyclone V M10K block RAM
(* ramstyle = "M10K" *)
reg [31:0] memory [0:2559];
```

Because `ram_q <= memory[word_address]` executes alongside `if (we) memory[word_address] <= WriteData` using non-blocking assignments, simultaneous reads and writes to the same address follow **read-before-write (old-data)** semantics—matching native M10K single-port behavior.

### Word Alignment, Bounds Checking & Write Gating

`word_address = Address[13:2]` drops the lowest two byte-offset bits and slices a 12-bit word index, ignoring the upper address bits. Because the physical array holds 2,560 words rather than a full power-of-two 4,096 words, `address_valid = (word_address < 12'd2560)` restricts access to valid indices, blocks out-of-range writes, and forces `ReadData` to `0`.

The stack pointer (`sp = 32'h000003FC`) defined in the Register File sits cleanly inside this 10 KB window and can be raised as high as `32'h000027FC` for programs requiring more than 1 KB of stack/data space.

```verilog
wire [11:0] word_address  = Address[13:2];
wire        address_valid = (word_address < 12'd2560);
wire        we            = !reset && enable && address_valid && MemWrite;

reg [31:0] ram_q;
reg        read_valid;
```

Gating write enable with `we = !reset && enable && address_valid && MemWrite` ensures `reset` takes priority over simultaneous write strobes and preserves existing RAM contents during resets, halts, or out-of-range stores.

### Registered Read Output & Load Stall

Rather than placing reset/enable multiplexers inside the RAM block itself, a separate 1-bit flip-flop (`read_valid`) captures `address_valid && MemRead` on the exact same `posedge clk` that latches `ram_q`. This guarantees a clean zero output whenever a cycle is reset, disabled, non-read, or out of bounds:

```verilog
// Track whether the read was valid on that clock edge
always @(posedge clk) begin
    if (reset || !enable)
        read_valid <= 1'b0;
    else
        read_valid <= address_valid && MemRead;
end

assign ReadData = read_valid ? ram_q : 32'b0;
```

> **Note:** Because M10K block RAM outputs are registered, `LW` data is not available combinationally in the same cycle `Address` is presented—it becomes valid after the rising clock edge. Consequently, the top-level CPU controller introduces a **1-cycle load stall** before `register_file` latches `ReadData`.

### Data Memory Verification Coverage (`data_memory_tb.v`)

Checking `data_memory.v` across 17 test groups (40 assertions):

| Test Category | Test Groups | Verification Scope |
| :--- | :--- | :--- |
| Basic Read/Write, Retention & Overwrites | Groups 2, 3, 4, 10, 11 | Single/consecutive stores and loads, multi-address retention, repeated overwrites (`10` → `100` → `200`), and writes with `MemRead = 0`. |
| Reset & Control Signal Gating | Groups 1, 6, 7, 8, 9, 17 | Confirms `reset` forces `ReadData = 0` and overrides simultaneous `MemWrite` without corrupting stored RAM data; verifies `enable = 0`, `MemWrite = 0`, and `MemRead = 0` properly gate writes and zero out reads. |
| Boundary Data Patterns | Group 5 | Validates full 32-bit data integrity across `0x00000000`, `0xFFFFFFFF`, `0x7FFFFFFF`, `0x80000000`, `0xAAAAAAAA`, and `0x55555555`. |
| Simultaneous Read/Write Semantics | Group 12 | Asserts both `MemRead` and `MemWrite` on the same cycle, verifying read-before-write returns old data (`200`) on the write edge while committing new data (`999`) for the subsequent read. |
| Word Alignment & Upper-Bit Aliasing | Groups 13, 14 | Confirms byte offsets `00`/`01`/`10`/`11` resolve to the same word (`0x40`–`0x43`), and verifies upper bits above `Address[13]` (`0x00010040`, `0x12340040`) are ignored. |
| Address Bounds & Out-of-Range Safety | Groups 15, 16 | Tests first (`0x00000000`) and last (`0x000027FC`) valid words, and verifies out-of-range reads (`0x2800`, `0x2804`, `0xFFFFFFFF`) return `0` while out-of-range writes are silently ignored. |