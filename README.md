# 5-Stage Pipelined MIPS32 Processor

A high-performance, 32-bit 5-stage pipelined MIPS32 processor designed in Verilog. This architecture implements a custom 15-instruction Instruction Set Architecture (ISA) spanning R-type, I-type, and J-type formats. It features advanced hazard mitigation units to resolve structural, data, and control hazards dynamically in hardware.

##  Key Features

*   **Classic 5-Stage Pipeline:** Implements a fully decoupled datapath split into Instruction Fetch (IF), Instruction Decode (ID), Execution (EX), Memory Access (MEM), and Write-Back (WB) stages.
*   **Custom 15-Instruction ISA:** Complete support for essential arithmetic, logical, memory-access, and control-flow instructions (R, I, and J types).
*   **Dynamic Data Forwarding:** Resolves Read-After-Write (RAW) data hazards by bypassing data directly from the EX/MEM and MEM/WB pipeline registers back to the ALU inputs, eliminating unnecessary stalls.
*   **Hazard Detection & Mitigation Unit:** Automatically handles load-use dependencies by interlocking (stalling) the pipeline and flushes speculative instructions during branch penalties to maintain architectural correctness.
*   **Synthesis Ready:** Successfully synthesized using Intel Quartus Prime and functionally verified via ModelSim.

---

## Architecture & Pipeline Stages

The processor pipeline is structured around five synchronous stages separated by pipeline registers (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`):

```text
       +----+     +----+     +----+     +----+     +----+
 ----> | IF | --> | ID | --> | EX | --> |MEM | --> | WB | ----+
       +----+     +----+     +----+     +----+     +----+     |
         |          |          ^          ^          |        |
         |          |          |          |          |        |
         |          +---- Hazard Detection Unit -----+        |
         |                     |                             |
         +----------------- Data Forwarding Unit ------------+
