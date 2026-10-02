# Lab 1 Report: GCC Compilation Pipeline

Module: ST5039CMD Programming and Operating Systems
Student: Sagar Patel (250415)
Date: 2 October 2026
Related Files: [README.md](README.md) | [GCC_Compilation_Process_Step_by_Step_Guide.pdf](GCC_Compilation_Process_Step_by_Step_Guide.pdf) | [LAB_1_GCC_Compilation_Pipeline_Documentation.html](LAB_1_GCC_Compilation_Pipeline_Documentation.html)

## 1. Introduction and Objective
A CPU only executes binary machine code, not C source text. The goal of this lab is to step through all four stages of GCC compilation on `src/main.c` and inspect every intermediate file before running the final executable.

## 2. Environment
- OS: Linux (x86-64)
- Compiler: GCC
- Tools: `head`, `cat`, `objdump`, `file`, `readelf`, `size`

## 3. Procedure and Observations
1. **Source (`cat src/main.c`)**: Viewed the original C program containing `#include <stdio.h>` and `main()`.
2. **Preprocessing (`gcc -E`)**: Produced `.i` output with expanded `stdio.h` declarations, removed comments, and line markers for debugging.
3. **Compilation (`gcc -S`)**: Produced x86-64 assembly (`.s`) with function prologue/epilogue and string data.
4. **Assembly (`gcc -c` and `objdump -d`)**: Produced relocatable object code (`.o`) containing raw machine bytes with unresolved external call offsets.
5. **Linking (`gcc main.o -o main` and `file main`)**: Linked against `libc` and bound the dynamic loader to produce a runnable ELF64 executable.
6. **Execution (`./main`)**: The OS loaded the binary via `execve` and printed `Hello World!`.

Terminal captures for all 6 steps are inside `docs/assets/screenshots/` and linked in [README.md](README.md).

## 4. Additional Experiments in This Repo
- Multi-file linking: `src/demo_multi.c`, `src/math_utils.c`, `src/math_utils.h`
- Macro testing: `src/macro_test.c`
- Optimization comparison: `stages/02_compile/optimization_comparison.txt`
- Static vs dynamic linking: `stages/04_link/static_vs_dynamic.txt`
- ELF inspection scripts: `scripts/inspect_elf.sh`, `scripts/inspect_symbols.sh`, `scripts/analyze_binary_size.sh`

## 5. Limitations and Notes
By default GCC links dynamically, so the executable depends on shared libraries like `libc.so.6`. Running with `-static` avoids that dependency at the cost of a much larger binary file.

## 6. Conclusion
Isolating GCC stages with `-E`, `-S`, and `-c` showed how C code moves step by step from text to assembly, relocatable machine code, and a final ELF executable that Linux can run.
