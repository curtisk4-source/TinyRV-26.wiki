# Compiling Bare-Metal C Code into RISC-V Machine Code

Now that we can control our CPU, we can cover the 10 C-code test cases referenced above. First, let's discuss how we translate C code into something our processor can work with.

These 10 programs are written in bare-metal C and compiled into 32-bit RISC-V machine code using a custom Python converter driving the xPack GNU RISC-V Embedded GCC toolchain (`riscv-none-elf-gcc` v15.2.0-1 and `riscv-none-elf-objcopy`). This toolchain was implemented from a GitHub repository authored by Liviu Ionescu (xPack Dev Tools), published October 23, 2025.

The compiled instruction words are loaded directly into the DE1-SoC's on-chip instruction memory during Quartus synthesis. The Python converter, and Ionescu's toolchain that it drives, have been included in this project's GitHub repository for whatever purpose you may see fit.

---

## Compilation & Packaging Pipeline

| Stage | Format Flow | Tool / Mechanism | Output & Purpose |
| :--- | :--- | :--- | :--- |
| 1. Bare-Metal Cross Compilation | `.c` → `.elf` | `riscv-none-elf-gcc` (via Python script) | Compiles each program slot `i` (`0`–`9`) into an RV32I ELF at its 4 KB-aligned base address with `main` as entry point |
| 2. Raw Binary Extraction | `.elf` → `.bin` | `riscv-none-elf-objcopy -O binary` | Strips ELF headers, symbol tables, and metadata into raw machine-code bytes (`program{i}.bin`) |
| 3. Little-Endian Word Formatting | `.bin` → `.mem` | Custom Python converter | Pads to 4-byte boundary, decodes 4-byte little-endian groups, and outputs 8-digit hex words for `$readmemh` \vert{} \vert{} 4. Quartus Bitstream \vert{} `.mem` → `.sof` \vert{} Quartus synthesis (`$readmemh` in `instruction_memory.v`) | Preloads all 10 program regions into on-chip FPGA memory blocks and flashes logic + programs via USB |

A C file goes through the following stages during compilation and packaging:

1. **Bare-Metal Cross Compilation (`.c` → `.elf`)** – For each program slot `i` (`0`–`9`), the Python script invokes `riscv-none-elf-gcc` to translate the C source into an RV32I `.elf` (Executable and Linkable Format) file at its dedicated 4 KB-aligned base address. Flags restrict code generation to instructions we've implemented, disable OS startup/runtime libraries, and set `main` as the direct entry point.
2. **Raw Binary Extraction (`.elf` → `.bin`)** – ELF executables contain headers, symbol tables, and metadata that our hardware cannot interpret. The toolchain command `riscv-none-elf-objcopy -O binary` strips away container overhead and extracts raw machine-code bytes into `program{i}.bin`.
3. **Little-Endian Word Formatting (`.bin` → `.mem`)** – RISC-V stores instructions in little-endian byte order, whereas Verilog's `$readmemh` expects one human-readable 32-bit hexadecimal word per line. This mismatch requires us to pad each binary to a 4-byte boundary, group every four bytes using little-endian decoding, and write 8-digit hex words into our `.mem` files. 4. **Quartus Bitstream (`.mem` → `.sof`)** – Recall that inside `instruction_memory.v`, each `.mem` file is preloaded into its corresponding program region of the instruction memory array via `$readmemh`. When Quartus synthesizes our code, it compiles these initial memory contents directly into the FPGA's on-chip memory blocks inside the generated bitstream. Flashing the board via USB configures the processor logic and all 10 executable programs simultaneously—enabling our `SW` switch-controlled program selection.
4. **Quartus Bitstream (`.mem` → `.sof`) – Recall that inside `instruction_memory.v`, each `.mem` file is preloaded into its corresponding program region of the instruction memory array via `$readmemh`. When Quartus synthesizes our code, it compiles these initial memory contents directly into the FPGA’s on-chip memory blocks inside the generated bitstream. Flashing the board via USB configures the processor logic and all 10 executable programs simultaneously—enabling our SW switch-controlled program selection.
