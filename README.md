# VSD Hardware Design Program – RTL to GDS Flow

This repository demonstrates the complete **ASIC design flow** using open-source tools such as **Icarus Verilog (iverilog)**, **GTKWave**, and **Yosys** with the **Sky130 PDK**. The example used here is a simple **2:1 multiplexer (MUX)**, starting from RTL coding, simulation, and ending with gate-level synthesis.

---

## 🔹 Introduction to RTL Design and Simulation
**RTL Design** (Register Transfer Level Design) is the process of describing hardware logic and data flow using Verilog. At this stage, the design is independent of the physical library. To verify correctness, **simulation** is performed using testbenches.

- **Simulator**: Ensures the functional correctness of the design before synthesis.
- **Design file**: Describes the intended hardware (in Verilog).
- **Testbench**: Applies stimulus and monitors responses; it has no I/O ports since it is not synthesized.

Simulation is **event-driven** – outputs change only when inputs trigger events, ensuring efficiency.

---

## 🔹 Icarus Verilog + GTKWave Flow
The open-source tool **Icarus Verilog (iverilog)** is used to compile and simulate, while **GTKWave** provides waveform visualization.

```bash
# Step 1: Compile design and testbench
iverilog -o good_mux_tb.out good_mux.v tb_good_mux.v

# Step 2: Run simulation and generate VCD file
./good_mux_tb.out

# Step 3: Open waveform in GTKWave
gtkwave good_mux.vcd
# KrishBhavsar_VSD_TAPEOUT-Week-1
