## How it works

The heart-rate monitor counts rising edges of a conditioned digital sensor signal on IN0. A two-stage synchronizer and edge detector feed a saturating two-digit BCD counter. At 128 Hz, each 768-cycle window lasts six seconds. The captured beat count multiplied by ten is the displayed BPM; no multiplier is needed because the units digit is zero.

The single common-cathode display shows hundreds, tens, and zero for one second each, then blanks for three seconds. For example, 0, 7, 0 means 70 BPM. The decimal point follows the synchronized sensor level. Results update every six seconds. Before the first complete window the display is blank. An empty window produces 000. Counts saturate at 99 beats per window (990 displayed BPM).

Source circuit: https://wokwi.com/projects/482671517989080065

The circuit uses 30 D flip-flops and 201 basic gates before synthesis. The existing 1x1 allocation is retained for the build to evaluate; fit is not assumed.

## How to test

1. Supply a 128 Hz clock. Hold active-low RST_N for at least three rising clock edges, then release with IN0 low. Reset is synchronous and requires the clock.
2. In Wokwi, use the automatic clock selector and toggle DIP switch 1 OFF-ON-OFF for each beat. Keep each high and low level stable for at least 16 ms.
3. Alternatively, feed a 1 Hz digital pulse train into IN0. After six seconds the result should read 0, 6, 0. A 2 Hz train should read 1, 2, 0.
4. Stop the pulses: after one fully empty window the result becomes 000. Reset again to blank the display and restart counting.

OUT0 through OUT6 drive segments A through G, active high. OUT7 drives the heartbeat decimal point. IN1 through IN7 and all bidirectional pins are unused.

Local ideal simulation of the generated JSON passed 400 counter/boundary cases, 600 display cases, reset and held-high-input checks, and 24-second pulse trains at 0, 40, 60, 70, 80, 100, 120, 180 and 240 BPM. Wokwi loaded and ran the circuit, captured a manual pulse, and captured six beats from a 1 Hz source after the first window. The complete display sequence and all rates were not exhaustively tested in Wokwi.

## External hardware

A conditioned digital-output heartbeat sensor, such as an appropriate ear-clip sensor module, is required for real heartbeats. A raw analogue optical sensor cannot connect directly. Verify the specific sensor's output voltage, pulse width, common ground and board input configuration before connecting it. Avoid another device driving IN0 simultaneously.

Resolution is 10 BPM; a steady 75 BPM signal can alternate between 70 and 80. There is no debounce, artifact rejection, refractory-period filter, high/low alarm, or separate disconnection indication. A high input at reset release can count as a pulse. This is an educational prototype, not a validated medical instrument.

Physical sensor compatibility, silicon area, timing and hardware operation remain unverified until the corresponding build and physical tests succeed.
