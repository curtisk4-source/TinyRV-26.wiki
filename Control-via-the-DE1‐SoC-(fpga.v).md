# Control via the DE1-SoC (`fpga.v`)

Before we cover the final verification coverage I implemented to ensure my processor was working as expected, we first need to examine how `tiny_riscv.v` is driven and observed on hardware.

The `fpga.v` top-level wrapper implements the processor on the DE1-SoC and uses its push buttons, slide switches, and 7-segment displays to control the execution of and display the results of 10 independent C-code programs, all directly on the board:

```verilog
module fpga (
	input wire CLOCK_50,
	input wire [3:0] KEY,
	input wire [9:0] SW,
	output wire [6:0] HEX0,
	output wire [6:0] HEX1,
	output wire [6:0] HEX2,
	output wire [6:0] HEX3,
	output wire [6:0] HEX4,
	output wire [6:0] HEX5
);
```

| Board Signal | Direction | Width | Active Polarity | Role in Wrapper |
| :--- | :--- | :--- | :--- | :--- |
| `CLOCK_50` | Input | 1 | Rising edge | 50 MHz master clock driving both the wrapper FSM and `tiny_riscv` |
| `KEY[0]` | Input | 1 | Active-low (`~KEY[0]`) | Global system reset; clears the controller FSM, `results[0:9]`, and holds CPU in reset |
| `KEY[1]` | Input | 1 | Active-low (`~KEY[1]`) | Program start trigger; debounced and edge-detected to launch the program selected on `SW[3:0]` |
| `SW[3:0]` | Input | 4 | Active-high | Selects program slot `0`–`9` (values `10`–`15` are ignored) |
| `HEX0`–`HEX5` | Output | 6×7 | Driven via `seven_seg_decoder` | Displays the lower 24 bits (`display_data[23:0]`) of the selected program's result in hexadecimal |

---

## Program Selection & Address Mapping

In this module I wanted to stick closer to the concepts we have covered in ECE287 lecture content to develop the CPU control. `seven_seg_decoder.v` and `debouncer.v` have been reused directly from my solutions earlier in the semester. These modules improve the functions of the board and allow us to display our program's results in a nice "come full circle" kind of way.

We should still discuss the exact way we control our CPU. The memory slots containing our 10 test programs are addressed with `SW[3:0]` wired directly to `start_pc`. Pressing `KEY[1]` only triggers a launch when `SW[3:0] <= 4'd9`, an easy way to guard against out-of-range settings. A valid program selection latches into `program_number` and maps directly to a 4 KB-aligned entry address via a simple concatenation statement:

```verilog
if (start_pressed && SW[3:0] <= 4'd9) begin
	program_number <= SW[3:0];
	start_pc <= {16'b0, SW[3:0], 12'b0};
	state <= LOAD;
end
```

---

## Execution Controller FSM

I'm particularly satisfied with the four-state FSM that governs the execution controller defined in the state table below:

| State | `cpu_reset` | `cpu_load_pc` | `cpu_enable` | Transition & Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `IDLE` (`2'b00`) | `1` | `0` | `0` | Holds CPU in reset after power-up/reset. On `start_pressed && SW[3:0] <= 4'd9`, latches `program_number` and `start_pc`, then moves to `LOAD`. |
| `LOAD` (`2'b01`) | `0` | `1` | `0` | Releases CPU reset and pulses `cpu_load_pc` for one cycle so `program_counter` cleanly captures `start_pc` before execution begins. Unconditionally moves to `RUN`. |
| `RUN` (`2'b10`) | `0` | `0` | `1` | Enables `tiny_riscv` to execute from `start_pc`. When `cpu_done` (`EBREAK`) asserts, saves `cpu_result` into `results[program_number]`, drops `cpu_enable`, and moves to `DONE`. |
| `DONE` (`2'b11`) | `1` | `0` | `0` | Places CPU back into reset while preserving `results[0:9]` on the 7-segment display. Accepts the next valid `start_pressed` to launch another program directly into `LOAD`. |

The reset functionality was particularly challenging to implement. Because `DONE` re-asserts `cpu_reset <= 1'b1` as soon as the program finishes, every subsequent program's launch starts with the CPU's registers, data memory, `load_wait`, and `halted` flag cleared without needing to modify the CPU's own halt logic or press `KEY[0]` between runs. State transition logic further supports this "reset handshake": while transitioning from `IDLE`/`DONE` to `LOAD` to `RUN`, `cpu_reset` is staggered—high entering `LOAD`, low entering `RUN`, and low on the following `RUN` cycle—guaranteeing `program_counter` is pointed at `start_pc` before the first instruction commits.

---

## Result Storage & 7-Segment Display

A 10-entry register array stores each program's return value when `cpu_done` is asserted and clears only on global reset `KEY[0]`. `display_data` continuously reads the appropriate indices of this array, feeding six decoder instances to render the result across `HEX0`–`HEX5`:

```verilog
always @(*) begin
	display_data = results[program_number];
end

seven_seg_decoder DEC0 (.value(display_data[3:0]),   .segments(HEX0));
seven_seg_decoder DEC1 (.value(display_data[7:4]),   .segments(HEX1));
seven_seg_decoder DEC2 (.value(display_data[11:8]),  .segments(HEX2));
seven_seg_decoder DEC3 (.value(display_data), .segments(HEX3));
seven_seg_decoder DEC4 (.value(display_data), .segments(HEX4));
seven_seg_decoder DEC5 (.value(display_data), .segments(HEX5));

endmodule
```

> **Note:** Using only `HEX0`–`HEX5` shows the lower 24 bits of our 32-bit `cpu_result`; the remaining bits are stored in `results[program_number]` but are not displayed on the board. `display_data` indexes `results` via a latched `program_number`, such that toggling switches while in `DONE` will not change the display until `KEY[1]` is pressed to run a newly selected program.