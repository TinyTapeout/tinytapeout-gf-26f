## How it works

This project implements a two-input AND gate.

Input A is connected to ui[0].
Input B is connected to ui[1].
The output is connected to uo[0].

The output is HIGH only when both inputs are HIGH.
No clock or reset is required.

## How to test

Apply the following input combinations:

| A (ui[0]) | B (ui[1]) | Output (uo[0]) |
|-----------|-----------|----------------|
| 0         | 0         | 0              |
| 0         | 1         | 0              |
| 1         | 0         | 0              |
| 1         | 1         | 1              |

## External hardware

No external hardware is required for simulation.
An LED with a suitable series resistor can indicate the output on hardware.
