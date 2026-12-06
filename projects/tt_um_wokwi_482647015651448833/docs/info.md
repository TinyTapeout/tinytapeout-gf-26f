<!---
This file is used to generate your project datasheet.
-->

## How it works

TinyCPU-4 Pro is a 4-bit CPU built entirely from logic gates in Wokwi. It has registers A and B, carry and zero flags, a 4-bit program counter, a return-address register for CALL/RET, and an OUT register that drives the 7-segment display.

Each instruction is 8 bits (4-bit opcode + 4-bit operand) and executes in one clock cycle. The 16 instructions are: LDI, ADDI, SUBI, ADDB, SUBB, ANDI, XCH, OUT, IN, JMP, JC, JZ, CALL, RET, CPY and HALT.

A built-in ROM holds four programs, selected with ui[2:3]:

| ui[3] ui[2] | Program | Display |
|---|---|---|
| 0 0 | Fibonacci (output via a subroutine) | 1 1 2 3 5 8 D, repeats |
| 0 1 | Countdown from N, then halt | N ... 0 |
| 1 0 | N / 3 by repeated subtraction | quotient |
| 1 1 | Smallest factor of N (shows N if N is prime) | factor |

The display shows values in hex. The decimal point lights when the program has halted.

## How to test

1. Set the clock to about 5 Hz and press reset.
2. With all switches off, the display shows the Fibonacci sequence.
3. Set ui[2:3] to choose a program and ui[4:7] to set N, then press reset.
4. ui[0] pauses the CPU. ui[1] shows the program counter instead of the output, so you can watch the CPU step through instructions.

## External hardware

None. Uses the demo board's DIP switches and 7-segment display.
