# Summary: Lab 1 - GCC Compilation Pipeline

Module: ST5039CMD Programming and Operating Systems
Student: Sagar Patel (250415)
Date: 2 October 2026

## What This Lab Covers
Compiling a C file with `gcc` is not a single jump from code to executable. It runs in four separate stages: preprocessing, compilation, assembly, and linking.

## Stages at a Glance

| Stage | Tool | Flag | Input -> Output | What Happens |
|---|---|---|---|---|
| 1. Preprocessing | `cpp` | `-E` | `main.c` -> `main.i` | Expands `#include` headers and macros, removes comments, adds line markers |
| 2. Compilation | `cc1` | `-S` | `main.i` -> `main.s` | Translates C code into x86-64 AT&T assembly |
| 3. Assembly | `as` | `-c` | `main.s` -> `main.o` | Converts assembly into ELF relocatable machine code with placeholder offsets |
| 4. Linking | `ld` | `-o` | `main.o` -> `main` | Resolves external calls like `printf` and outputs a runnable ELF64 binary |

## Main Commands
- `gcc -E src/main.c -o main.i`
- `gcc -S main.i -o main.s`
- `gcc -c main.s -o main.o`
- `gcc main.o -o main`
- Inspection tools: `head`, `cat`, `objdump -d`, `file`, `readelf -h`, `size`

## Key Takeaway
Each GCC flag stops the pipeline at a specific stage, making it possible to inspect headers, assembly instructions, machine opcodes, and linking behavior directly.
