## How it works

This circuit implements a "minimal viable version" of Flappy Bird. Its
main party trick is that it is implemented in Clash, a Haskell HDL. 

See https://unsafeperform.io/retroclash/flappy/ for the original Clash
source code. The generated Verilog is simply dropped into the default
Tiny Tapeout template, with the VGA output and the single pushbutton
input wired up.

Want to learn more about Clash? Try "Retrocomputing with Clash:
Haskell for FPGA Hardware Design" at https://retrocla.sh/

## How to test

Connect a VGA interface, and plug it into a VGA monitor. Input #1 is
used as a pushbutton to give the "bird" an upward nudge.

## External hardware

VGA interface PMOD to convert the RGB 222 digital signal to analog
VGA, which can then be connected to any VGA compatible screen.
