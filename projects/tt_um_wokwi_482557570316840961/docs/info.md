## How it works

This circuit measures periodic changes in the power of a tuned radio channel. An external receiver supplies analog I and Q to a dual ADC. The chip computes sample power from I and Q, averages the readings, and scores how closely the power varies at the selected modulation frequency.

At a 2 MHz chip clock, `ui[7:3]` selects the modulation frequency in steps of about 7.629 Hz. Bin 4 measures 30.52 Hz and bin 8 measures 61.04 Hz. The receiver controls RF tuning.

## How to test

In Wokwi, select the automatic clock and the 4 Hz I source. Turn on DIP 6 only to select bin 4. Start the simulation, press and release RESET, and wait for a complete score. With DIP 3 off, the LED bar shows the low score byte. Turn DIP 3 on to see the upper score bits and status.

Keep the 4 Hz source running. Turn DIP 6 off and DIP 5 on to select bin 2. After two full measurement windows, the score should be close to zero.

On hardware, hold `rst_n` low across a rising clock edge, then release it. On the high page, `uio[6]` indicates the first score is ready and `uio[5]` toggles for each new score. Read the low byte with `ui[2]` low and the upper five bits with `ui[2]` high. Read both pages between toggle changes.

## External hardware

Use a 3.3 V Digilent Pmod AD1 and connect J1-1 to `uo[0]`, J1-2 to `ui[0]`, J1-3 to `ui[1]`, and J1-4 to `uo[1]`. Connect J1-5 to common ground and J1-6 to 3.3 V. Receiver I goes to J2-1 and Q goes to J2-3. Keep both analog inputs within 0–3.3 V and connect the analog grounds at J2-2 and J2-4.
