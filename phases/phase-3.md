# Phase 3: Top-Level Integration, System Verification & Reporting

**Owner:** Mostafa Sadidi  
**Scope:** Structural top-level assembly, end-to-end verification, synthesizability checks, and reporting.

## Objectives

1. **Top-Level Integration & Vivado Project Setup**
   - Set up and maintain the **Xilinx Vivado project** (`.xpr`) using the standard `sources_1` / `sim_1` directory layout.
   - Structurally connect Phase 1 (Datapath & Main Memory) and Phase 2 (Control Unit) via `port map` into the top-level Microprogrammed CISC Machine entity.
2. **End-to-End System Verification**
   - Write the final self-checking (`assert`) system testbench covering all ≥8 instructions.
   - Run **Vivado behavioral simulation (`xsim`)** on the top-level testbench, including the required scenario: executing the same instruction with **Immediate**, **Direct**, and **Indirect** addressing modes and verifying both results and cycle counts.
3. **Vivado Synthesis & Synthesizability Audit**
   - Run **Vivado Synthesis** across all RTL modules to confirm zero errors and no inferred latches.
   - Audit code compliance (`wait for` only in testbenches, array/FF-based storage only, no IP cores).
4. **Simulation Evidence & Cycle-Count Report**
   - Capture simulation waveform screenshots directly from **Vivado** with explanations for each tested scenario.
   - Compile and report the exact clock cycle count for every instruction and compare cycle counts across the three addressing modes.

## Deliverables & Done Criteria

- Vivado project (`.xpr`) and top-level structural VHDL entity connecting all modules.
- Passing end-to-end self-checking system testbench verified in Vivado (`xsim`).
- Clean Vivado Synthesis run (no errors, no inferred latches).
- Vivado simulation waveform screenshots with scenario explanations.
- Per-instruction cycle-count report and addressing-mode comparison.
