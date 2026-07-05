# Asynchronous FIFO RTL-to-GDSII ASIC Design

> Complete ASIC implementation of an Asynchronous FIFO using Cadence EDA tools from RTL design to GDSII generation.

---

## Project Overview

This project demonstrates the complete digital ASIC implementation flow of an **Asynchronous FIFO** using a standard-cell based design methodology.

The project starts from RTL coding in Verilog HDL, followed by functional simulation, logic synthesis, physical implementation, verification, and finally GDSII generation.

The design was implemented using the **GPDK090 (90nm CMOS Technology)** and Cadence EDA toolchain.

---

## Design Specifications

| Item | Specification |
|------|---------------|
| FIFO Type | Asynchronous FIFO |
| Data Width | 8-bit |
| FIFO Depth | 16 Words |
| Pointer | Gray Code |
| Technology | GPDK090 (90nm) |
| Language | Verilog HDL |
| Clock Domains | Independent Read/Write Clock |

---

## ASIC Design Flow

```
RTL Design
     │
     ▼
Functional Simulation
     │
     ▼
Logic Synthesis
(RTL Compiler)
     │
     ▼
Floorplanning
     │
     ▼
Placement
     │
     ▼
Clock Tree Synthesis
     │
     ▼
Routing
     │
     ▼
DRC / Connectivity Verification
     │
     ▼
GDSII Generation
     │
     ▼
Layout Verification (Virtuoso)
```

---

## Directory Structure

```
Async_FIFO/
│
├── rtl/
│   ├── async_fifo.v
│   ├── fifomem.v
│   ├── sync_r2w.v
│   ├── sync_w2r.v
│   ├── rptr_empty.v
│   └── wptr_full.v
│
├── testbench/
│   └── tb_async_fifo.v
│
├── synthesis/
│   ├── async_fifo_pr.v
│   └── constraints.sdc
│
├── scripts/
│   ├── synthesis.tcl
│   ├── floorplan.tcl
│   ├── placement.tcl
│   ├── cts.tcl
│   ├── routing.tcl
│   ├── verify.tcl
│   └── streamout.tcl
│
├── gds/
│   └── async_fifo.gds
│
├── reports/
│
├── docs/
│
└── README.md
```

---

# Design Architecture

The FIFO consists of the following modules:

- FIFO Memory
- Binary Write Pointer
- Binary Read Pointer
- Gray Code Synchronizers
- Full Detection Logic
- Empty Detection Logic

---

# Simulation

The RTL was verified using a self-checking testbench.

Simulation includes:

- Reset
- Write Operation
- Read Operation
- FIFO Full Detection
- FIFO Empty Detection
- Independent Read/Write Clocks

Example waveform:

![Waveform](docs/images/waveform.png)

---

# RTL Synthesis

Tool:

- Cadence RTL Compiler

Outputs:

- Gate-level Netlist
- Timing Report
- Area Report

---

# Physical Design

Tool:

- Cadence Encounter

Flow:

- Floorplan
- Placement
- Clock Tree Synthesis
- Routing
- Optimization

Example Floorplan

![Floorplan](docs/images/floorplan.png)

Placement

![Placement](docs/images/placement.png)

Routing

![Routing](docs/images/routing.png)

---

# Physical Verification

Verification performed:

- Geometry Verification
- Connectivity Verification

Result

✔ No Geometry Violations

✔ No Connectivity Violations

---

# GDSII Generation

Final layout exported successfully.

Example Layout

![Layout](docs/images/layout.png)

---

# Tools Used

- Verilog HDL
- Cadence RTL Compiler
- Cadence Encounter
- Cadence Virtuoso
- SimVision
- Linux
- Git

---

# Skills Demonstrated

- RTL Design
- CDC Design
- Gray Code Synchronization
- ASIC Design Flow
- Standard Cell Design
- Physical Design
- Floorplanning
- Placement
- CTS
- Routing
- DRC
- LVS Preparation
- GDSII Generation
---
# Future Work
- Static Timing Analysis (STA)
- Scan Chain Insertion
- Formal Verification
- Power Analysis
- Full LVS Verification
# Author
NGUYEN THANH LUAN
RTL DESIGN INTERN
LinkedIn:
[https://linkedin.com/in/yourname](https://www.linkedin.com/in/nguyen-thanh-luan-753a88290/details/skills/)
