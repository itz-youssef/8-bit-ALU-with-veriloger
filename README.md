# 8-bit Arithmetic Logic Unit | Verilog HDL

A combinational 8-bit arithmetic logic unit with decomposed logic modules, a ripple-carry adder, a 16-way output selector and a simulation testbench.

## What it implements

- Arithmetic: A+B, B−A and A+1 using a shared adder.
- Equality, logical AND/OR/NAND/NOT, left and arithmetic right shifts, and bit rotations.
- Zero, Negative and signed Overflow flags (overflow enabled for addition/subtraction).
- Testbench drives representative operations and writes an ALU_8.vcd waveform.

## Source layout

- [`20230519.v`](20230519.v) — All RTL modules and ALU_8_test testbench.

## Getting started

With Icarus Verilog installed:

```bash
iverilog -g2012 -s ALU_8_test -o alu_sim 20230519.v
vvp alu_sim
```

Open `ALU_8.vcd` in a waveform viewer such as GTKWave.

## Scope and limitations

The included testbench monitors outputs but is not an exhaustive assertion-based verification suite. Unassigned opcodes output zero. No FPGA deployment is claimed.
