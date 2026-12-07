# Seven-Segment Display Logic Circuit

## How it works

This project implements a combinational digital logic
circuit that controls a seven-segment display using
eight dedicated digital inputs.

The circuit uses cascaded two-input OR gates to
generate the control signals for the seven display
segments. A separate network of AND gates controls
the decimal point, which is activated when all
eight inputs are high.

The circuit operates asynchronously and does not
require a clock or reset signal.

## How to test

Connect the eight dedicated inputs to digital
switches and the eight dedicated outputs to a
common-cathode seven-segment display with suitable
current-limiting resistors.

Toggle the input switches individually and observe
the corresponding display segments.

Set all inputs low to verify that all display
segments are turned off.

Set all inputs high to verify that all display
segments and the decimal point are illuminated.

Test different combinations of inputs to verify
the combinational logic behaviour.
