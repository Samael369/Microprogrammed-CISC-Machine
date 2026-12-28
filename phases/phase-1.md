# Phase 1: Datapath, Registers, ALU & Main Memory

**Owner:** Abolfazl Samarghandi  
**Scope:** Core datapath hardware, memory array, and per-module unit verification.

## Objectives

1. **Shared Architectural Conventions**
   - Coordinate with Phase 2 to finalize word/address widths, instruction format (opcode, addressing mode, operand/address field), and the control signal interface between the datapath and control unit.
2. **Synthesizable VHDL Modules (from scratch)**
   - Implement core registers: `PC`, `IR`, `MAR`, and `MDR` (plus accumulator/working register and status flags as needed for ALU operations and conditional branching).
   - Implement `ALU` supporting all arithmetic and logic operations required by the ≥8 instructions.
   - Implement `Main Memory` as a synthesizable VHDL array.
   - Avoid IP cores, vendor templates, and non-synthesizable constructs (`wait for` only in testbenches).
3. **Unit Verification & Vivado Checks**
   - Write a separate self-checking (`assert`) testbench for every module in this phase (`PC`, `IR`, `MAR`, `MDR`, `ALU`, `Main Memory`).
   - Verify each module compiles cleanly, passes **Vivado synthesis checks**, and passes behavioral simulation in **Vivado Simulator (`xsim`)**.

## Deliverables & Done Criteria

- Synthesizable RTL files for all datapath registers, `ALU`, and `Main Memory`.
- Passing self-checking unit testbenches verified in Vivado (`xsim`) with zero synthesis errors/latches.
- Documented port list and control-signal interface handed off to Phase 2 and Phase 3.
