<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works
PUF using mux-chains that race against each other

## How to test
1. Set SW8 LOW
2. Set SW1 to 7 to some random input
3. Set SW7 HIGH
4. Under MANUAL clock control, toggle clock a couple of times (at least 2)
5. Observe if 7-seg gives 0 or 1

## External hardware
N/A

