<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Hopefully this adds 2 two bit numbers on lines 1-2 and 3-4, amoung other things.
Slow oscilator for eyes on line 0
8 switches on line 0-7
0: High for oscilator, low to off
in12: num 1
in34: num 2
out123: 001 = 4 

## How to test
In0 High for oscilator, Out1 should oscilate between high and low
In1 or In3 High: Out1 high
In1+In3 High, or In2 High or In4 high: Out2 High
In2+In4 High: Out3 High

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
