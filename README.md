# VSD Hardware Design Program - Week 1: RTL to GDS Flow

## Complete ASIC Design Flow - 2:1 Multiplexer Example

This repository implements the **RTL-to-synthesis** stage of the ASIC design flow using open-source EDA tools (**Icarus Verilog**, **GTKWave**, **Yosys**) with the **Sky130 PDK**. The example design is a simple **2:1 multiplexer (MUX)**.

---

## Repository Overview

| Stage | Description |
|-------|-------------|
| **RTL Design** | Verilog code for the 2:1 MUX |
| **Simulation** | Functional verification using testbenches |
| **Synthesis** | Gate-level netlist generation using Yosys |

---

## 1. Introduction to RTL Design and Simulation

**RTL Design** (Register Transfer Level Design) describes hardware logic and data flow using Verilog. The design is technology-independent at this stage, meaning it can be synthesized targeting any technology library.

### Key Components

- **Simulator**: Validates functional correctness before synthesis
- **Design file**: Verilog implementation of the hardware (`good_mux.v`)
- **Testbench**: Stimulus generator and response checker (`tb_good_mux.v`)

### Simulation Types

| Type | Description |
|------|-------------|
| **Pre-Synthesis** | Verifies logical correctness at RTL level |
| **Post-Synthesis** | Verifies gate-level netlist with timing delays |

---

## 2. Simulation Workflow (Icarus Verilog + GTKWave)

The simulation flow uses Icarus Verilog for compilation and GTKWave for waveform visualization.

### Step-by-Step Commands

```bash
# 1. Compile design and testbench
iverilog -o good_mux_tb.out good_mux.v tb_good_mux.v

# 2. Run simulation and generate VCD file
./good_mux_tb.out

# 3. Open waveform viewer
gtkwave good_mux.vcd
```

### Simulation Results

- Verified logical correctness of the 2:1 MUX truth table
- Observed waveform outputs for all input combinations
- Confirmed proper selector behavior (S=0 -> output A, S=1 -> output B)

---

## 3. Gate-Level Synthesis (Yosys + Sky130)

Synthesis converts the RTL Verilog into a technology-specific gate-level netlist.

### Synthesis Flow

```bash
# 1. Launch Yosys
yosys

# 2. Read RTL design
read_verilog good_mux.v

# 3. Run synthesis with Sky130 library
synth -top good_mux

# 4. Generate gate-level netlist
write_verilog good_mux_synthesized.v

# 5. Check ASIC statistics
stat
```

### Synthesis Output

- Generated a gate-level netlist mapped to Sky130 standard cells
- Verified no latches or timing issues in the simple MUX design
- Observed cell count and area utilization statistics

---

## 4. Toolchain Summary

| Tool | Version | Purpose |
|------|---------|--------|
| **Icarus Verilog** | iverilog | RTL compilation and simulation |
| **GTKWave** | gtkwave | Waveform visualization |
| **Yosys** | yosys | RTL synthesis |
| **Sky130 PDK** | v180.8 | Open-source standard cell library |

---

## Key Learnings

- Understood the complete RTL-to-synthesis flow for a simple digital circuit
- Practiced writing Verilog and testbenches for functional verification
- Used GTKWave for waveform debugging and signal analysis
- Generated technology-specific netlists using open-source synthesis tools
- Established foundation for physical design stages (Week 2+)

---

## Files in This Repository

```
KrishBhavsar_VSD_TAPEOUT-Week-1/
|-- README.md              # This documentation file
|-- good_mux.v             # 2:1 MUX RTL design
|-- tb_good_mux.v          # Testbench for simulation
|-- good_mux_tb.out        # Compiled simulation binary
|-- good_mux.vcd           # Waveform dump file
|-- good_mux_synthesized.v # Gate-level netlist
```

---

## Next Steps

- **Week 2**: SoC-level functional modeling and verification
- **Physical Design**: Floorplan, placement, CTS, routing using OpenLANE
- **Sign-off**: Timing analysis and DRC/LVS checks

---

## Author

**Krish Bhavsar**  
Electronics & Communication Engineering  
[GitHub: @Kribh19](https://github.com/Kribh19)  
bhavsar.krish33@gmail.com
