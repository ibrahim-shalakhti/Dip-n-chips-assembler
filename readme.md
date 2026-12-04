# 32-Bit MIPS Instruction Assembler (`Dip-n-chips-assembler`)
### Deterministic Two-Pass C++ Assembler for the Jordan SoC Design Competition (JoSDC 2024)

[![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=flat-square)](#architecture--two-pass-translation-pipeline)
[![ISA](https://img.shields.io/badge/ISA-32--Bit%20MIPS-6E4C13?style=flat-square)](#supported-instruction-set--addressing-modes)
[![Competition](https://img.shields.io/badge/JoSDC%202024-System--on--Chip%20Toolchain-2E7D32?style=flat-square)](#overview)

## Overview

A deterministic **two-pass 32-bit MIPS instruction assembler** written in modern `C++` as the core software-to-hardware binary translation toolchain for the **2024 Jordan System-on-Chip Design Competition (JoSDC)**. It parses `.data` and `.text` MIPS assembly programs, resolves forward and backward symbolic labels, expands pseudo-instructions with PC-offset compensation, and emits bit-accurate **32-bit binary** and **hexadecimal memory initialization images** ready for RTL/FPGA processor simulation.

---

## Architecture & Two-Pass Translation Pipeline

```mermaid
flowchart LR
    ASM["MIPS Assembly Source<br/>(.data & .text Segments)"] --> Lex["Lexical Tokenizer &<br/>Comment/Directive Parser"]
    Lex --> P1["Pass 1: Symbol Table Builder<br/>Label Address Mapping &<br/>Pseudo-Op PC Compensation"]
    P1 --> Sym[("Label Hash Map<br/>(unordered_map)")]
    P1 --> P2["Pass 2: Bit-Exact Encoder<br/>R-Type | I-Type | J-Type &<br/>Pseudo-Instruction Expansion"]
    Sym --> P2
    P2 --> OutText["Instruction Memory Images<br/>machine_code.txt (32-bit Bin)<br/>hex_machine_code.txt (8-digit Hex)"]
    Lex --> OutData["Data Memory Image<br/>data_memory.txt (Hex)"]
```

---

## Supported Instruction Set & Addressing Modes

| Category | Supported Mnemonics | Binary Layout / Translation Details |
| :--- | :--- | :--- |
| **R-Type (Register)** | `ADD`, `SUB`, `AND`, `OR`, `XOR`, `NOR`, `SLT`, `SGT`, `SLL`, `SRL`, `JR` | `opcode(6) \| rs(5) \| rt(5) \| rd(5) \| shamt(5) \| funct(6)` across all 32 named (`$zero`–`$ra`) and numbered (`$0`–`$31`) registers |
| **I-Type (Immediate & Memory)** | `ADDI`, `ANDI`, `ORI`, `XORI`, `SLTI`, `LW`, `SW` | `opcode(6) \| rs(5) \| rt(5) \| imm(16)` with `offset(base)` base-displacement parsing and decimal, hex (`0x`), and binary (`0b`) literals |
| **I-Type (PC-Relative Branch)** | `BEQ`, `BNE` | Computes signed 16-bit PC-relative branch offsets (`target - PC - 1`) with automatic adjustment around expanded pseudo-instructions |
| **J-Type (Jump)** | `J`, `JAL` | `opcode(6) \| target_address(26)` resolving both symbolic labels and direct jump targets |
| **Pseudo-Instructions** | `BLTZ`, `BGEZ`, `NOP` | Hardware-faithful multi-instruction expansion via `$at` (`SLT` + `BNE`/`BEQ`) and canonical `SLL $0, $0, 0` for `NOP` |

---

## Repository Structure

- `Dip'n chips' assembler/main_project.cpp` — Core two-pass assembler driver, `.data`/`.text` segment parser, pseudo-instruction expander, and R/I/J binary encoders.
- `Dip'n chips' assembler/mapsAndHelpers.cpp` — Opcode, `funct`, and 32-register lookup tables plus numeric base parsers (`dec`, `0x`, `0b`) and two's-complement bitset formatters.
- `Dip'n chips' assembler/assembly_code.txt` — Sample MIPS assembly input program.
- `Dip'n chips' assembler/output/` — Generated `.text` (`machine_code.txt`, `hex_machine_code.txt`) and `.data` (`data_memory.txt`) memory images for SoC verification.

---

## Build & Run

```bash
g++ -std=c++17 "Dip'n chips' assembler/main_project.cpp" -o mips_assembler
./mips_assembler
```

Generated 32-bit binary and hexadecimal memory files are written to `output/text/` and `output/data/`.
