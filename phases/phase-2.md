# Phase 2: Microprogrammed Control Unit

**Owner:** Abolfazl Samarghandi  
**Scope:** `Control Memory`, `Microsequencer`, microinstruction architecture, and unit verification.

## Objectives

1. **Microinstruction Format & Control Memory Contents**
   - Define and document the microinstruction word format (control signal fields, next-address/branch select fields).
   - Document the complete Control Memory table/contents for all micro-routines.
2. **Microprogram Routines**
   - Design the instruction `Fetch` routine.
   - Design addressing mode resolution routines for **Immediate**, **Direct**, and **Indirect** modes.
   - Design `Execute` routines for all ≥8 instructions covering data transfer, arithmetic, logic, and branch operations.
3. **Synthesizable VHDL Modules (from scratch)**
   - Implement `Control Memory` as an array-based ROM.
   - Implement `Microsequencer` (Control Address Register `CAR`, next-address selection, opcode dispatch, and conditional micro-branching using datapath status flags).
   - Ensure all RTL is synthesizable (`wait for` only in testbenches).
4. **Unit Verification & Vivado Checks**
   - Write separate self-checking (`assert`) unit testbenches for `Control Memory` and `Microsequencer`.
   - Verify both modules compile cleanly, pass **Vivado synthesis checks**, and pass behavioral simulation in **Vivado Simulator (`xsim`)**.

## Deliverables & Done Criteria

- Synthesizable RTL files for `Control Memory` and `Microsequencer`.
- Passing self-checking unit testbenches verified in Vivado (`xsim`) with zero synthesis errors/latches.
- Documented microinstruction format and full Control Memory contents table.
