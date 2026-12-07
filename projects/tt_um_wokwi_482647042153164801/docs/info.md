<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a seven-segment display
controller using combinational logic.

When the STEP button is released, the display
shows the digit 6. When the STEP button is pressed,
the display shows the digit 7.

The circuit uses logic gates to control the
seven segments according to the input signal.
No sequential logic or memory is required.

## How to test

1. Start the Wokwi simulation.
2. Select the manual clock mode.
3. Release the STEP button. The display should show 6.
4. Press and hold STEP. The display should show 7.
5. Release STEP. The display should return to 6.

## External hardware

A common-cathode seven-segment display.
