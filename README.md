# RISC-V Assembler & Simulator

A Python-based assembler and simulator for a subset of the **RV32I** (RISC-V 32-bit Integer) instruction set, built as part of a Computer Organization course assignment.

---

## Table of Contents

- [Overview](#overview)
- [Supported Instructions](#supported-instructions)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Usage](#usage)
  - [Assembler](#assembler)
  - [Simulator](#simulator)
- [Memory Layout](#memory-layout)
- [Input / Output Format](#input--output-format)
  - [Assembler Input](#assembler-input)
  - [Assembler Output](#assembler-output)
  - [Simulator Output](#simulator-output)
- [Error Handling](#error-handling)
- [Assembly Example](#assembly-example)

---

## Overview

This project implements two tools:

1. **Assembler** (`Assembler.py`) — Translates RISC-V assembly (`.asm`) into 32-bit binary machine code (one instruction per line).
2. **Simulator** (`Simulator.py`) — Executes the binary machine code, simulating the processor state (registers + memory) and producing a full execution trace.

The ISA subset covers R, I, S, B, and J instruction formats as defined in the RV32I specification.

---

## Supported Instructions

### R-Type
| Instruction | Operation |
|---|---|
| `add rd, rs1, rs2` | `rd = rs1 + rs2` |
| `sub rd, rs1, rs2` | `rd = rs1 - rs2` |
| `slt rd, rs1, rs2` | `rd = 1 if signed(rs1) < signed(rs2)` |
| `srl rd, rs1, rs2` | `rd = rs1 >> rs2[4:0]` (logical) |
| `or  rd, rs1, rs2` | `rd = rs1 \| rs2` |
| `and rd, rs1, rs2` | `rd = rs1 & rs2` |

### I-Type
| Instruction | Operation |
|---|---|
| `addi rd, rs1, imm` | `rd = rs1 + sext(imm)` |
| `lw rd, imm(rs1)` | `rd = mem[rs1 + sext(imm)]` |
| `jalr rd, rs1, imm` | `rd = PC+4; PC = (rs1 + sext(imm)) & ~1` |

### S-Type
| Instruction | Operation |
|---|---|
| `sw rs2, imm(rs1)` | `mem[rs1 + sext(imm)] = rs2` |

### B-Type
| Instruction | Operation |
|---|---|
| `beq rs1, rs2, label` | Branch if `rs1 == rs2` |
| `bne rs1, rs2, label` | Branch if `rs1 != rs2` |
| `blt rs1, rs2, label` | Branch if `signed(rs1) < signed(rs2)` |

### J-Type
| Instruction | Operation |
|---|---|
| `jal rd, label` | `rd = PC+4; PC = PC + sext(imm)` |

### Virtual Halt
```
beq zero, zero, 0
```
Every valid program **must** end with this instruction.

---

## Project Structure

```
Riscv-assembler-simulator-main/
├── Assembler.py      # Assembler: .asm → binary text file
├── Simulator.py      # Simulator: binary text file → execution trace
└── README.md
```

---

## Requirements

- Python 3.6+
- No external dependencies — standard library only.

---

## Usage

### Assembler

```bash
python Assembler.py <input_asm_file> <output_bin_file>
```

**Example:**
```bash
python Assembler.py program.asm program.bin
```

- Reads assembly from `program.asm`
- Writes 32-bit binary (one instruction per line) to `program.bin`
- If errors are found, they are printed to stdout **and** written to `error_log.txt`

### Simulator

```bash
python Simulator.py <input_bin_file> <output_trace_file>
```

**Example:**
```bash
python Simulator.py program.bin trace.txt
```

- Reads binary machine code from `program.bin`
- Writes the execution trace to `trace.txt`
- Simulation halts when the Virtual Halt instruction (`beq zero,zero,0`) is encountered

---

## Memory Layout

| Region | Address Range | Size | Locations |
|---|---|---|---|
| Program Memory | `0x00000000` – `0x000000FF` | 256 bytes | 64 × 32-bit |
| Stack Memory | `0x00000100` – `0x0000017F` | 128 bytes | 32 × 32-bit |
| Data Memory | `0x00010000` – `0x0001007F` | 128 bytes | 32 × 32-bit |

- The **stack pointer** (`sp` / `x2`) is initialized to `380`.
- The **stack grows downward** — decrement `sp` before storing.
- The **zero register** (`x0`) is always `0` and ignores writes.

---

## Input / Output Format

### Assembler Input

A plain text file where each line is one of:
- An **empty line** (ignored)
- A **label** followed by a colon: `loop:`
- An **instruction** (optionally preceded by a label on the same line): `loop: addi s1, s1, -1`

Registers can be referenced by ABI name (`zero`, `ra`, `sp`, `t0`, `a0`, `s1`, …) or by `xN` notation (`x0`–`x31`).

Immediates can be decimal (`-7`), hexadecimal (`0xFF`), binary (`0b1010`), or octal (`0o17`).

**Example input (`program.asm`):**
```asm
addi s1, zero, 10
addi s2, zero, 0
loop: add s2, s2, s1
      addi s1, s1, -1
      bne s1, zero, loop
beq zero, zero, 0
```

### Assembler Output

A text file where each line is a **32-character binary string** representing one instruction:

```
00000000101000000000010010010011
00000000000000000000100100010011
00000001001010010000100100110011
...
00000000000000000000000001100011
```

### Simulator Output

After every instruction, one line is written:

```
0b<PC> 0b<x0> 0b<x1> 0b<x2> ... 0b<x31>
```

After the Virtual Halt, the data memory contents (32 locations) are appended:

```
0x00010000:0b00000000000000000000000000000001
0x00010004:0b00000000000000000000000000000000
...
```

All values are in **32-bit binary** format.

---

## Error Handling

The assembler detects and reports:

| Error | Description |
|---|---|
| Unknown instruction | Typo or unsupported opcode |
| Unknown register | Typo or unsupported register name |
| Wrong operand count | Too few or too many operands |
| Undefined label | Label used in branch/jump but never declared |
| Malformed memory operand | Bad `imm(reg)` syntax for `lw`/`sw` |
| Missing Virtual Halt | Program does not end with `beq zero,zero,0` |

Errors include the **line number** from the source file. When multiple errors exist, all are collected and written to `error_log.txt`.

---

## Assembly Example

The following program checks if a number is even or odd and stores the result (`0` = even, `1` = odd) at data memory address `0x00010000`:

```asm
addi sp, zero, 380        # Initialize stack pointer
addi s2, zero, 21         # Load number to test
addi s3, zero, 1
xor t0, s2, s3
add s1, zero, t0
addi sp, sp, -8
sw ra, 4(sp)              # Save return address
jal ra, store_value       # Call subroutine
beq zero, zero, 0         # Virtual Halt

store_value:
addi sp, sp, -4
sw ra, 0(sp)
sw s1, 0(s0)              # Store result to data memory
lw ra, 0(sp)
addi sp, sp, 4
jalr zero, ra, 0          # Return
```
