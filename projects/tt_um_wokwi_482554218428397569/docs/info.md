## How it works

This design implements a synchronous 4-bit multi-mode counter and hexadecimal 7-segment display decoder.

* **Counter Core:** Four D flip-flops form a synchronous up/down counter with selectable wrap-around logic for full hexadecimal (0–F) or BCD (0–9) counting.
* **Mode Selection (`ui[0]`–`ui[3]`):** Selects between automatic counting modes or manual 4-bit binary input via 2-to-1 multiplexers.
* **7-Segment Decoder:** Converts the active 4-bit value (from either the counter or manual switches) into active-high segment signals (`A`–`G`) driving the onboard common-cathode 7-segment display (`uo[0]`–`uo[6]`).

### Switch Legend

| Input | Function |
| :--- | :--- |
| `ui[0]` | Hex Up counter (`0` → `F` → `0`) |
| `ui[1]` | Hex Down counter (`F` → `0` → `F`) |
| `ui[2]` | BCD Up counter (`0` → `9` → `0`) |
| `ui[3]` | BCD Down counter (`9` → `0` → `9`) |
| `ui[4]`–`ui[7]` | Manual 4-bit binary display (`ui[4]` = MSB, `ui[7]` = LSB) when `ui[0]`–`ui[3]` are all OFF |

## How to test

1. Apply a 1 Hz clock (default) and pulse `rst_n` low to reset the counter to `0`.
2. Turn **only one** mode switch ON at a time:
   * `ui[0]` ON: Verify the display counts `0` through `F` and wraps to `0`.
   * `ui[1]` ON: Verify the display counts down `F` through `0` and wraps to `F`.
   * `ui[2]` ON: Verify the display counts `0` through `9` and wraps to `0`.
   * `ui[3]` ON: Verify the display counts down `9` through `0` and wraps to `9`.
3. Turn `ui[0]`–`ui[3]` all OFF and toggle `ui[4]` (MSB) through `ui[7]` (LSB) to display any hex digit (`0`–`F`) immediately.

## External hardware

None required—uses the onboard 7-segment display and DIP switches on the Tiny Tapeout demo PCB.
