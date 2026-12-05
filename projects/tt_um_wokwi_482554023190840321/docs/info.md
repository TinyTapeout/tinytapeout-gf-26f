<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Each of the eight inputs is a switch numbered 1 to 8 (`ui[0]` is switch 1, `ui[7]` is switch 8).
When one switch is on, the 7-segment display shows that switch's number.

The design is made only of 2-input OR gates. Each segment output is the OR of every switch whose
digit uses that segment. For example, segment A (the top bar) lights for 2, 3, 5, 6, 7 and 8.
Partial results such as "switch 3 OR switch 8" are shared between segments, so the whole design
needs 15 OR gates. The decimal point (`uo[7]`) is tied low.

| Switch | Segments lit |
|--------|--------------|
| 1 | B C |
| 2 | A B D E G |
| 3 | A B C D G |
| 4 | B C F G |
| 5 | A C D F G |
| 6 | A C D E F G |
| 7 | A B C |
| 8 | A B C D E F G |

The design is purely combinational: the clock and reset are not used.

## How to test

Connect a common-cathode 7-segment display to the outputs (`uo[0]` = segment A through `uo[6]` = segment G).
Turn on one input switch at a time and check that the display shows that switch's number.
With all switches off, the display is blank.

Turn on only one switch at a time: with two or more on, their segments combine (for example, 1 and 2 together look like 8).

## External hardware

- 8 DIP switches on the inputs (the Tiny Tapeout demo board's switches work)
- A common-cathode 7-segment display on the outputs (the demo board's display works)
