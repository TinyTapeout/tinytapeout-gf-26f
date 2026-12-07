<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

A 3-bit synchronous counter built from D flip-flops advances on every clock pulse and resets when RST_N goes low. Combinational logic gates decode the 3-bit state to drive a 7-segment display with digits 1 through 8.

## How to test

Set the clock slide switch toward the Step button, start the simulation, and tap Step repeatedly to cycle the 7-segment display from 1 to 8. Press RESET at any time to return to 1.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
