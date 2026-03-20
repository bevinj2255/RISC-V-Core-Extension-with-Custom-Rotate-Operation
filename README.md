# RISC-V-Core-Extension-with-Custom-Rotate-Operation

Overview

This project enhances a standard RV32I RISC-V processor by introducing a custom rotate instruction at the RTL level. The added instruction enables circular bit shifting on 32-bit registers, which is highly useful in applications like cryptography, signal processing, and low-level data manipulation where traditional shift operations are inefficient.

The implementation involves modifying the instruction decoding logic, extending the ALU functionality, and validating the design through a Verilog-based simulation environment.

Custom Rotate Operation
Functionality

The custom instruction performs a circular rotation on a 32-bit input. Unlike conventional shift operations that discard bits, this operation preserves all bits by wrapping them around.

Example:

Rotate Right: Bits shifted out from the least significant side reappear at the most significant side.

Key Features

✔️ Single-cycle 32-bit rotate operation

✔️ Integrated directly into the ALU datapath

✔️ Utilizes RISC-V custom opcode space (CUSTOM-0)

✔️ Optimized performance compared to multi-instruction software implementations

✔️ Applicable for cryptographic and bit-level processing tasks

Simulation & Usage Guide
1. Clone Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2. Open in Vivado

Recommended version: Vivado 2024.2 or newer

Open the .xpr project file
OR

Manually add all RTL source files

3. Run Simulation

Set the appropriate top module and testbench

Execute behavioral simulation

Observe waveform outputs and verify register updates

4. Instruction Testing

The custom rotate instruction is encoded using the RISC-V custom opcode format. It is verified through the testbench by applying instruction inputs and monitoring the resulting register values.

Requirements

✔️ Vivado 2024.2 or later

✔️ Verilog HDL knowledge

✔️ Basic understanding of RISC-V architecture

✔️ (Optional) GTKWave for waveform visualization

Project Layout
RISCV_Custom_Instruction/
├── firmware/                    # Input hex files for simulation
├── RISCV_Custom_Instruction.xpr # Vivado project file
├── testbench_behav.wcfg         # Waveform configuration file
├── Simulation_Part-1.png        # Simulation output snapshot
├── Simulation_Part-2.png        # Detailed waveform capture
└── README.md                   # Project documentation
Simulation Results

The repository contains waveform screenshots demonstrating the execution of the custom rotate instruction:

Simulation_Part-1.png → Initial waveform setup

Simulation_Part-2.png → Detailed execution of rotate operation

Notes

This project was developed as part of a collaborative effort. The implementation focuses on extending processor capability through custom instruction design and RTL-level integration.
