# Microprogrammed CISC Machine

A multi-cycle CISC processor written in pure synthesizable VHDL for the **Digital Systems Design** course (Dr. Adl — Project #3).

## Overview

This project models a Complex Instruction Set Computer (CISC) whose control unit is driven by microinstructions stored in Control Memory rather than hardwired FSM logic. Instructions execute over multiple clock cycles, with the full design compiled, synthesized, and simulated in **Xilinx Vivado**.

## Key Features

- **Microprogrammed Control:** Execution flow is sequenced from a microprogram stored in Control Memory.
- **Multiple Addressing Modes:** Supports **Immediate**, **Direct**, and **Indirect** addressing modes.
- **Diverse Instruction Set:** Includes data transfer, arithmetic, logic, and branch instructions (8+ instructions).
- **Pure VHDL & Vivado Flow:** All hardware modules are built in synthesizable VHDL and verified through Xilinx Vivado simulation and synthesis.

## Architecture Components

| Component | Role |
| :--- | :--- |
| `Control Memory` | Stores microinstructions defining control signals and next-address sequencing |
| `Microsequencer` | Selects the next microinstruction address (dispatch, sequencing, and branching) |
| `PC` | Program Counter holding the address of the current or next instruction |
| `IR` | Instruction Register latching the fetched instruction for decoding |
| `MAR` | Memory Address Register pointing to the active main memory address |
| `MDR` | Memory Data Register buffering data transferred to and from main memory |
| `ALU` | Arithmetic and Logic Unit performing computation and status evaluation |
| `Main Memory` | Unified memory storing program instructions and data |

## Project Phases & Team

| Phase | Focus | Owner |
| :--- | :--- | :--- |
| [Phase 1](phases/phase-1.md) | Datapath, Registers (`PC`, `IR`, `MAR`, `MDR`), `ALU`, and `Main Memory` | Abolfazl Samarghandi |
| [Phase 2](phases/phase-2.md) | Microprogrammed Control Unit (`Control Memory` and `Microsequencer`) | Alireza Abasi |
| [Phase 3](phases/phase-3.md) | Top-Level Integration, Vivado Verification, Waveforms, and Cycle Analysis | Mostafa Sadidi |
