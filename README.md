# Half-Adder Implementation
**ECE 221 Digital Logic Design · Lab 2 · Valparaiso University · Fall 2026**

> **Key result:** About 21 ns input-to-SUM propagation delay, roughly 10 ns per gate

Built the NOR-only half adder from Design Project 1 on a breadboard and measured its real-world propagation delay.

## What I did

- Wired five NOR gates across two 74LS02 chips, with switches for the inputs and LEDs for SUM and carry out.
- Verified all four input combinations on hardware.
- Measured the input-Y-to-SUM delay on the oscilloscope: about 21 ns between the 50% points (25 ns by the original cursor placement); total parts cost was under $4.

## Report
- [Full report (PDF)](Guerrero_ECE221_Lab2_Half_Adder_Implementation.pdf)
- Revised December 2026; corrections are listed in the report’s Revision Notes.

## Figures

### Built circuit: Half adder built on a breadboard with two 74LS02 chips
![Half adder built on a breadboard with two 74LS02 chips](Lab2_Breadboard_Build.jpg)

### Waveform: Oscilloscope capture: input-to-SUM delay
![Oscilloscope capture: input-to-SUM delay](Lab2_Oscilloscope_Delay.jpg)

### Schematic: Wiring schematic with input switches and LED outputs
![Wiring schematic with input switches and LED outputs](Lab2_Circuit_Schematic.jpg)

## Tools
Breadboarding, 74LS-series logic, oscilloscope, OrCAD Capture

---

**Austin Guerrero** · Electrical Engineering, Valparaiso University (Christ Honors College)  
Portfolio: [austinguerrero.dev](https://austinguerrero.dev) · LinkedIn: [in/guerrero-austin](https://www.linkedin.com/in/guerrero-austin)
