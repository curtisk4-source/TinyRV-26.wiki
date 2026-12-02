# Extending TinyRV-26: Developer & Classmate Guide

If you are looking to build upon TinyRV-26—whether to run your own bare-metal C algorithms on the DE1-SoC or to expand the hardware ISA—the repository is structured to make modifications straightforward.

---

## Adding or Modifying C Test Programs

The test programs I used can be replaced with your own C routine(s) using the tools and process I defined above.

1. **Edit the C Source:** An existing `program{i}.c` file in the `software/` directory can be directly edited. Keep in mind that the system operates bare-metal without an operating system or standard library, so avoid `printf`, dynamic allocation (`malloc`), or floating-point math. Place your final return value into register `a0` and halt execution with the inline assembly block shown earlier (`mv a0, %0` followed by `ebreak`).

2. **Compile to `.mem`:** Run `compile_programs.py` using the included xPack RISC-V GCC toolchain. This script automatically compiles your `.c` file to an `.elf` binary, strips headers with `riscv-none-elf-objcopy`, and converts the little-endian machine code into 32-bit word-aligned `program{i}.mem` files.

3. **Update ROM Bounds in `instruction_memory.v`:** Check the line count of your newly generated `.mem` file and update the ROM bounds in `instruction_memory.v`. Adjust the start and end indices in the `$readmemh` initialization block and update the corresponding `program_offset` bounds check inside the address-translation `case` statement so all instructions fit contiguously within the 256-word ROM without overlapping adjacent program slots.

4. **Rebuild and Flash:** Recompile the Quartus project to bake the updated `.mem` initialization files into the M10K/ROM bitstream (`.sof`) and flash the DE1-SoC.

> **Note:** As mentioned earlier, `tiny_riscv_on_fpga_tb.v` checks hardcoded return values for the original 10 test programs, so update its expected assertions if you modify existing slots.

---

## Adding New RV32I Instructions to Hardware

If you want to restore one of the omitted TinyRV2 instructions (such as `BNE`, `BLT`, or `JALR`), follow this hardware-to-verification workflow:

* **Control Unit Decoding:** Add the instruction's `opcode`, `funct3`, and `funct7` pattern to the decoder `case` structure and drive the appropriate datapath control signals (`RegWrite`, `ALUSrc`, `Branch`, `Jump`, `ALUControl`, and `ImmSrc`).
* **Datapath & Branch Logic:** If the instruction requires a new operation, add a new `alu_control` case in `alu.v`. For additional conditional branches (e.g., `BNE`), update `pc_logic.v` to evaluate inverted or comparison-based `Zero` flag conditions alongside `Branch`.
* **Simulation Verification:** Targeted test cases can be added to `control_unit_tb.v`, `alu_tb.v`, and `pc_logic_tb.v` to extend test coverage to new implementations. Execute `./run_tests.sh` in MSYS2 or an environment of your choice (containing Icarus Verilog) to verify your additions pass simulation without breaking any of the existing 630 baseline assertions before synthesizing on the FPGA.