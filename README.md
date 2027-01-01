# Microprogrammed CISC Machine

A multi-cycle Complex Instruction Set Computer (CISC) implemented from scratch in synthesizable VHDL, driven by a microprogrammed control unit.

*Digital Systems Design · Dr. Adl · Project #3 · Pure VHDL / Xilinx Vivado*

## Overview

Rather than relying on hardwired finite-state-machine logic, this processor generates all datapath and memory control signals from microinstructions stored in an internal Control Memory. Every macro-instruction executes across multiple clock cycles as the Microsequencer steps through Fetch, Addressing Mode Resolution, and Execute micro-routines.

All hardware modules are written from scratch in pure synthesizable VHDL—without IP cores, vendor templates, or external libraries—with storage structures modeled using arrays and flip-flops. The complete design is compiled, synthesized, and simulated in **Xilinx Vivado**.

## Architecture & Execution Flow

```text
+----------------------------------+         Control Signals         +-----------------------------------+
|           Control Unit           | ------------------------------> |        Datapath & Memory          |
|                                  |                                 |                                   |
|  +----------------+  +--------+  |                                 |  +----+  +----+  +-----+  +-----+ |
|  | Microsequencer |->|Control |  |                                 |  | PC |  | IR |  | MAR |  | MDR | |
|  |     (CAR)      |  | Memory |  |                                 |  +----+  +----+  +-----+  +-----+ |
|  +----------------+  +--------+  |                                 |                                   |
|          ^                       |    Opcode, Mode & Status Flags  |  +-----+      +---------------+   |
|          +-----------------------| <------------------------------ |  | ALU |      |  Main Memory  |   |
+----------------------------------+                                 |  +-----+      +---------------+   |
                                                                     +-----------------------------------+
```

Each instruction progresses through three microprogrammed stages:

1. **Fetch:** The address in `PC` is placed in `MAR`, the instruction word is read from `Main Memory` into `MDR`, latched into `IR`, and `PC` is incremented.
2. **Addressing Mode Resolution:** Based on the instruction's addressing mode bits, the control unit resolves the effective operand or value through micro-routines for Immediate, Direct, or Indirect addressing.
3. **Execute:** The opcode dispatches to the target micro-routine, asserting the required register, `ALU`, memory, or branch control signals before returning to Fetch.

## Addressing Modes

| Mode | Operand Resolution | Post-Fetch Memory Accesses | Relative Cycle Cost |
| :--- | :--- | :---: | :--- |
| **Immediate** | Operand value is encoded directly inside the instruction field | 0 | Lowest |
| **Direct** | Instruction field contains the memory address of the operand | 1 | Moderate |
| **Indirect** | Instruction field points to a memory word holding the operand's effective address | 2 | Highest |

## Instruction Set Scope

The architecture defines at least **8 instructions** spanning four functional categories:

| Category | Role |
| :--- | :--- |
| **Data Transfer** | Move operands between memory and processor registers |
| **Arithmetic** | Perform integer arithmetic via the `ALU` and update status flags |
| **Logic** | Perform bitwise logical operations via the `ALU` and update status flags |
| **Branch** | Alter sequential execution flow based on control/status conditions |

*Specific opcode encodings, microinstruction bit-fields, and Control Memory contents are finalized and documented alongside the Control Unit design.*

## Hardware Modules

| Subsystem | Module | Functional Role |
| :--- | :--- | :--- |
| Control Unit | `Control Memory` | Array-based ROM storing microinstructions (control signals and next-address fields) |
| Control Unit | `Microsequencer` | Manages the Control Address Register (`CAR`), opcode dispatch, and conditional micro-branching |
| Datapath | `PC` | Program Counter tracking the address of the active or next macro-instruction |
| Datapath | `IR` | Instruction Register latching the fetched instruction word for opcode and mode decoding |
| Datapath | `MAR` | Memory Address Register holding the target address for main memory reads and writes |
| Datapath | `MDR` | Memory Data Register buffering instruction and operand words transferred with memory |
| Datapath | `ALU` | Arithmetic and Logic Unit executing computational operations and producing status flags |
| Memory | `Main Memory` | Unified array-based memory storing both program instructions and data |

## Verification & Documentation

- **Vivado Flow:** Compilation, synthesis checking (verifying zero errors and no inferred latches), and behavioral simulation are carried out in **Xilinx Vivado** (`xsim`).
- **Self-Checking Testbenches:** Every hardware module includes its own unit testbench, complemented by an end-to-end assertion-based system testbench.
- **Addressing-Mode Evaluation:** System verification executes the same instruction across Immediate, Direct, and Indirect addressing modes to compare functional results and exact clock cycle counts.
- **Design Records:** Deliverables include the microinstruction format specification, full Control Memory contents table, per-instruction cycle-count breakdown, and Vivado simulation waveforms with scenario explanations.

## Project Phases & Team

| Phase | Scope | Owner |
| :--- | :--- | :--- |
| [Phase 1](phases/phase-1.md) | Datapath, Registers (`PC`, `IR`, `MAR`, `MDR`), `ALU`, `Main Memory`, and unit tests | Abolfazl Samarghandi |
| [Phase 2](phases/phase-2.md) | Microprogrammed Control Unit (`Control Memory`, `Microsequencer`), microprogram design, and unit tests | Alireza Abasi |
| [Phase 3](phases/phase-3.md) | Top-level Vivado integration, system verification, waveform captures, and cycle-count report | Mostafa Sadidi |
