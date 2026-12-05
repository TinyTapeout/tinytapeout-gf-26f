<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a Barker-13 pulse-compression ranging system built from logic gates.

A mod-13 phase counter drives a Barker-13 code generator (1111100110101), so the
transmitter sends the 13-chip code continuously, one chip per clock. The transmitted
stream passes through a programmable delay line that acts as the "target", an optional
LFSR bit-flip noise injector, and then into a 13-stage receive shift register.

The receiver is a matched filter: each register stage is compared with the code bit it
should hold, and a 13-input population count (9 full adders + 1 half adder) gives a
match score from 0 to 13 every clock. For a periodic Barker-13 sequence the score is 13
at the correct alignment and 7 at every other lag, so the true delay stands out clearly.

A frame peak detector keeps the highest score and its phase over each 13-clock frame.
At the end of the frame, if the best score is at least 12 (or exactly 13 in strict mode),
the winning range bin is latched and shown on the 7-segment display (0-9, A, b, C) with
the decimal point lit. If no bin passes, the display shows a dash.

Delay codes 0-12 use the internal delay line. Delay code 15 switches the receiver to an
external echo on uio[5] (re-timed by one flip-flop), so the chip can measure the real
delay of any channel connected between TX (uio[4]) and RX (uio[5]), such as a wire,
a cable or an acoustic link. One range bin equals one clock period, and the range wraps
every 13 bins because the code repeats.

## How to test

1. Set the clock to 10 kHz (any rate works) and hold reset for a few clock cycles.
   For the first two frames after reset the receiver is filling up, so the display
   shows a dash.
2. Internal target: set ui[3:0] to a delay from 0 to 12. The display shows the same
   value (0-9, A, b, C) with the decimal point lit. Delays 13 and 14 show a dash.
3. Noise: ui[5:4] selects the bit-flip rate (00 off, 01 low, 10 medium, 11 high).
   Detection should still work at low noise. Setting ui[6] (strict) accepts only
   perfect 13/13 matches.
4. Self-test: setting ui[7] inverts every received chip, so detection must fail and
   the display shows a dash.
5. External echo: set ui[3:0] to 15 and connect uio[4] (TX) to uio[5] (RX) with a
   short wire. The display should read 2, which is the fixed pipeline offset. Each
   extra clock period of delay in the channel adds one bin, so subtract the
   short-wire reading to get the channel delay.
6. Monitoring: uio[3:0] carry the live match score every clock, uio[6] marks bin 0 of
   each frame, and uio[7] pulses on each accepted frame. A logic analyser or the demo
   board RP2040 can record these to plot the full correlation trace.

## External hardware

None for the internal tests: the demo board DIP switches and 7-segment display are
enough. For the external echo mode, use a jumper wire or cable between uio[4] and uio[5],
or an acoustic link (a speaker driven from uio[4], and a microphone, amplifier and
comparator feeding uio[5]). At an 8 kHz clock, one bin is about 4.3 cm of sound travel.
