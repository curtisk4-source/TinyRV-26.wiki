# Attributions & References

## Code Attributions

To satisfy course attribution requirements, the table below distinguishes modules written for TinyRV-26 from modules adapted from prior coursework, AI tools, external toolchains, and other references:

| Project Element / File | Source / Author | Attribution & Usage Details |
| :--- | :--- | :--- |
| **`seven_seg_decoder.v` & `debouncer.v`** | Prior ECE 287 Lab Solutions (Kevin Curtis) | Reused almost directly from earlier semester lab assignments to debounce `KEY[1]` and drive the hexadecimal outputs on `HEX5`–`HEX0`. |
| **TinyRV-26 Instruction Subset Selection** | Christopher Batten (Cornell ECE 6745) [4] & Anthropic Claude [11] | Adapted from Batten's TinyRV2 specification (34 instructions) down to 26 instructions; Claude was consulted to evaluate FPGA hardware trade-offs and identify high-complexity instructions (`MUL`, `JALR`, sub-word loads/stores, CSRs) for removal. |
| **RISC-V Cross-Compilation Toolchain** | Liviu Ionescu (xPack Dev Tools) [5] | Precompiled `riscv-none-elf-gcc` (v15.2.0-1) and `riscv-none-elf-objcopy` binaries bundled in the repository and driven by `compile_programs.py` to generate `.mem` files. |
| **Technical Documentation & Report Structuring** | Google Gemini [12] | Consulted for report organization, IEEE citation formatting, and technical editing of the project documentation. |

> **AI Consultation Disclosure:** Anthropic Claude [11] and Google Gemini [12] were used strictly in an advisory and editorial capacity for architectural trade-off analysis, debugging guidance, and report structuring; all synthesizable Verilog modules, testbenches, and Python build scripts were authored and verified by the project creator.

---

## References

[1] YouTube, "RISCV CPU Design in System Verilog," YouTube, Chip Design with Rashid. [Online]. Available: https://www.youtube.com/watch?v=5rZKeeqPsYI. [Accessed: Oct. 27, 2026].

[2] E. Biju, "emil-risc-v: 32 bit RISC-V CPU implementation in Verilog," GitHub. [Online]. Available: https://github.com/emilbiju/emil-risc-v. [Accessed: Oct. 27, 2026].

[3] EcrioniX, "The Plan—What We're Going to Build," RISC-V from Scratch, Jun. 6, 2026. [Online]. Available: https://ecrionix.org/riscv-from-scratch/day-01-introduction-and-plan/. [Accessed: Oct. 27, 2026].

[4] C. Batten, "ECE 6745 Handout: TinyRV1 and TinyRV2 Instruction Set Architecture," Cornell University School of Electrical and Computer Engineering, 2016. [Online]. Available: https://www.csl.cornell.edu/courses/ece6745/handouts/ece6745-tinyrv-isa.txt. [Accessed: Oct. 27, 2026].

[5] L. Ionescu, "xPack GNU RISC-V Embedded GCC (riscv-none-elf-gcc-xpack)," GitHub, Oct. 23, 2025. [Online]. Available: https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack. [Accessed: Oct. 27, 2026].

[6] RISC-V International, "The RISC-V Instruction Set Manual, Volume I: Unprivileged ISA (Ratified Specifications)," RISC-V.org. [Online]. Available: https://riscv.org/specifications/ratified/. [Accessed: Oct. 27, 2026].

[7] Hushon, "Tiny-RISCV-CPU: Verilog Implementation of Tiny RISC-V," GitHub. [Online]. Available: https://github.com/hushon/Tiny-RISCV-CPU. [Accessed: Oct. 27, 2026].

[8] M. Otto, "Tiny RISC-V Processor Project Overview," GitHub Pages. [Online]. Available: https://matthew-otto.github.io/projects/tiny-riscv/. [Accessed: Oct. 27, 2026].

[9] E. Roberts, "RISC Architecture and Instruction Pipelining," Stanford University CS. [Online]. Available: https://cs.stanford.edu/people/eroberts/courses/soco/projects/risc/pipelining/index.html. [Accessed: Oct. 27, 2026].

[10] Munich University of Applied Sciences (HM), "Computer Architecture: Pipelining Lecture Slides (ca_2020_03_pipelining)," HM Computer Science. [Online]. Available: https://riscv.cs.hm.edu/slides/ca_2020_03_pipelining.pdf. [Accessed: Oct. 27, 2026].

[11] Anthropic, *Claude (Large Language Model)*. [Online]. Available: https://claude.ai. [Accessed: Dec. 1, 2026].

[12] Google, *Gemini (Large Language Model)*. [Online]. Available: https://gemini.google.com. [Accessed: Dec. 1, 2026].