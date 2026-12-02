# Memory (MEM)

The Memory step handles data reads and writes between the CPU and on-chip RAM for load (`LW`, `LH`, `LB`, `LHU`, `LBU`) and store (`SW`, `SH`, `SB`) instructions using the effective byte address computed by the ALU.

---

## Data Memory

A synchronous 1024-word (4 KB) read/write RAM designed to infer Cyclone V M10K embedded block memory, supporting byte, halfword, and word accesses with sign/zero extension on loads.

```verilog
module data_memory (
    input  wire        clk,
    input  wire        mem_read,
    input  wire        mem_write,
    input  wire [2:0]  funct3,
    input  wire [31:0] addr,
    input  wire [31:0] write_data,
    output reg  [31:0] read_data
);
```

| Signal | Direction | Width | Role in System |
| :--- | :--- | :--- | :--- |
| `clk` | Input | 1 | 50 MHz system clock (`CLOCK_50`) |
| `mem_read` | Input | 1 | Enables a synchronous read from RAM |
| `mem_write` | Input | 1 | Enables a synchronous write to RAM |
| `funct3` | Input | 3 | Encodes access width and sign extension (`LB`/`LH`/`LW`/`LBU`/`LHU`, `SB`/`SH`/`SW`) |
| `addr` | Input | 32 | Effective byte address from `alu` (`rs1_data + imm`) |
| `write_data` | Input | 32 | Store operand (`rs2_data`) routed from `register_file` |
| `read_data` | Output | 32 | Loaded 32-bit word (sign- or zero-extended for byte/halfword loads) |

### M10K Block RAM Storage & Byte-Enable Writes

To map cleanly onto Cyclone V M10K blocks without consuming logic registers, the 4 KB memory is organized as a 1024 × 32-bit word array indexed by `addr[11:2]`, while `addr[1:0]` selects the target byte or halfword lane:

```verilog
reg [31:0] memory [0:1023];

wire [9:0] word_addr   = addr[11:2];
wire [1:0] byte_offset = addr[1:0];

// Synchronous write with byte/halfword/word granularity
always @(posedge clk) begin
    if (mem_write) begin
        case (funct3)
            3'b000: begin // SB (Store Byte)
                case (byte_offset)
                    2'b00: memory[word_addr][7:0]   <= write_data[7:0];
                    2'b01: memory[word_addr][15:8]  <= write_data[7:0];
                    2'b10: memory[word_addr] <= write_data[7:0];
                    2'b11: memory[word_addr] <= write_data[7:0];
                endcase
            end
            3'b001: begin // SH (Store Halfword)
                if (byte_offset[1] == 1'b0)
                    memory[word_addr][15:0]  <= write_data[15:0];
                else
                    memory[word_addr] <= write_data[15:0];
            end
            3'b010: begin // SW (Store Word)
                memory[word_addr] <= write_data;
            end
        endcase
    end
end
```

### Synchronous Reads & Sub-Word Extraction

Because Cyclone V M10K block RAM requires a registered address/read cycle, the raw 32-bit word is latched on `posedge clk`, and a combinational extraction block slices and sign- or zero-extends the result according to `funct3` and the registered `byte_offset`:

```verilog
reg [31:0] raw_word;
reg [1:0]  latched_offset;
reg [2:0]  latched_funct3;

always @(posedge clk) begin
    if (mem_read) begin
        raw_word       <= memory[word_addr];
        latched_offset <= byte_offset;
        latched_funct3 <= funct3;
    end
end

reg [7:0]  selected_byte;
reg [15:0] selected_half;

always @(*) begin
    case (latched_offset)
        2'b00: selected_byte = raw_word[7:0];
        2'b01: selected_byte = raw_word[15:8];
        2'b10: selected_byte = raw_word;
        2'b11: selected_byte = raw_word;
    endcase

    selected_half = latched_offset[1] ? raw_word : raw_word[15:0];

    case (latched_funct3)
        3'b000:  read_data = {{24{selected_byte[7]}},  selected_byte}; // LB
        3'b001:  read_data = {{16{selected_half[15]}}, selected_half}; // LH
        3'b010:  read_data = raw_word;                                 // LW
        3'b100:  read_data = {24'b0, selected_byte};                   // LBU
        3'b101:  read_data = {16'b0, selected_half};                   // LHU
        default: read_data = 32'b0;
    endcase
end
```

---

## Single-Cycle Load Stall (`load_stall`)

Unlike `instruction_memory` (which reads asynchronously), `data_memory` uses synchronous M10K reads—meaning loaded data is not valid until the clock edge *after* the address is presented. To handle this without adding a full pipeline, `cpu.v` implements a 1-bit `load_stall` state register that stretches every load instruction across two clock cycles:

1. **Cycle 1 (`mem_read = 1`, `load_stall = 0`):** The ALU presents the address to `data_memory`, `pc` is frozen (`enable = 0`), `register_file` write-back is suppressed, and `load_stall` transitions to `1` on the rising clock edge as `raw_word` is latched.
2. **Cycle 2 (`mem_read = 1`, `load_stall = 1`):** `read_data` is now valid on the write-back bus. `register_file` writes the loaded value to `rd`, `pc` advances to `pc + 4`, and `load_stall` clears back to `0`.

```verilog
reg load_stall;

always @(posedge clk) begin
    if (reset)
        load_stall <= 1'b0;
    else if (mem_read && !load_stall)
        load_stall <= 1'b1;
    else
        load_stall <= 1'b0;
end
```

All non-load instructions complete in 1 clock cycle, while loads cleanly take 2 cycles without requiring distributed LUT RAM for data storage.

### Data Memory Verification Coverage (`data_memory_tb.v`)

Checking `data_memory.v` across word, halfword, and byte read/write operations:

| Test Category | Verification Scope |
| :--- | :--- |
| Word Access (`SW` / `LW`) | Verifies synchronous 32-bit writes and reads across multiple addresses, including boundary indices `0x000` and `0xFFC`. |
| Byte Access (`SB` / `LB` / `LBU`) | Tests all four `byte_offset` lanes (`00`–`11`), confirming non-target bytes in the same word remain undisturbed and verifying signed vs. unsigned extension on bit 7 (`0x80` -> `0xFFFFFF80` vs. `0x00000080`). |
| Halfword Access (`SH` / `LH` / `LHU`) | Tests lower (`00`) and upper (`10`) halfword lanes, confirming adjacent halfwords remain intact and verifying signed vs. unsigned extension on bit 15. |
| Control Gating | Confirms `mem_write = 0` prevents unintended overwrites and `mem_read = 0` holds output state cleanly. |