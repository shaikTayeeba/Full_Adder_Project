# Full Adder using Verilog

## Project Description
This project implements a 1-bit Full Adder using Verilog HDL.

A Full Adder adds three binary inputs:
- A
- B
- Cin (Carry In)

It produces two outputs:
- Sum
- Carry

## Truth Table

| A | B | Cin | Sum | Carry |
|---|---|-----|-----|-------|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

## Files

- `full_adder.v` - Full Adder design
- `full_adder_tb.v` - Testbench

## Software Used

- Visual Studio Code
- Icarus Verilog
- Git
- GitHub

## Compile

```bash
iverilog -o full_adder_sim full_adder.v full_adder_tb.v
```

## Run

```bash
vvp full_adder_sim
```

## Author

Shaik Tayeeba