<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a Rock-Paper-Scissors game with an additional JESSIE display mode, implemented using combinational logic gates and sequential logic.

The circuit has two operating modes, controlled by `IN2` (`MODE_SELECT`):

- `0` = Rock-Paper-Scissors Mode
- `1` = JESSIE Mode

### 1. Rock-Paper-Scissors Mode

When `MODE_SELECT = 0`, the circuit operates as a two-player Rock-Paper-Scissors game.

Each player has two input switches representing their choice:

- `00` = Rock
- `01` = Paper
- `10` = Scissors
- `11` = Invalid

Player A uses `IN0` and `IN1`, while Player B uses `IN6` and `IN7`.

The circuit first decodes each player's input to identify their choice. It then uses AND and OR gates to determine the game result:

- `AW` = Player A wins
- `BW` = Player B wins
- `DRAW` = Both players choose the same option
- `INVALID` = At least one player makes an invalid selection

Finally, the result is converted into signals for an 8-output 7-segment display:

- Player A wins: displays `1`
- Player B wins: displays `2`
- Draw: displays `0`
- Invalid selection: displays `E`

The result updates immediately whenever the input switches change.

### 2. JESSIE Mode

When `MODE_SELECT = 1`, the circuit switches from the Rock-Paper-Scissors game to an automatic letter display.

Three D Flip-Flops are connected to form a 3-bit Johnson Counter. The counter uses a shared clock signal to cycle through six states repeatedly.

Each counter state is decoded using logic gates to determine which letter should be displayed.

The display sequence is:

`J → E → S → S → I → E → (repeat)`

Since a 7-segment display cannot represent every letter perfectly, some letters are approximated using the available segments.

The D Flip-Flops and clock provide the sequential logic needed to advance the display automatically.

### 3. Output Selection

The circuit uses `MODE_SELECT` to select which set of output signals drives the 7-segment display:

- When `MODE_SELECT = 0`, the display shows the Rock-Paper-Scissors result.
- When `MODE_SELECT = 1`, the display shows the JESSIE sequence.

This allows both functions to share the same 7-segment display without interfering with each other.

## How to test

### 1. Test Rock-Paper-Scissors Mode

1. Set `IN2` (`MODE_SELECT`) to `0`.
2. Set the input switches for Player A using `IN0` and `IN1`.
3. Set the input switches for Player B using `IN6` and `IN7`.
4. Observe the 7-segment display and check whether the correct result is shown.

Use the following test cases:

| Test | Player A | Player B | Expected display |
|---|---|---|---|
| 1 | Rock (`00`) | Rock (`00`) | `0` |
| 2 | Rock (`00`) | Scissors (`10`) | `1` |
| 3 | Paper (`01`) | Rock (`00`) | `1` |
| 4 | Scissors (`10`) | Paper (`01`) | `1` |
| 5 | Rock (`00`) | Paper (`01`) | `2` |
| 6 | Paper (`01`) | Scissors (`10`) | `2` |
| 7 | Scissors (`10`) | Rock (`00`) | `2` |
| 8 | Invalid (`11`) | Rock (`00`) | `E` |
| 9 | Rock (`00`) | Invalid (`11`) | `E` |
| 10 | Invalid (`11`) | Invalid (`11`) | `E` |

### 2. Test JESSIE Mode

1. Set `IN2` (`MODE_SELECT`) to `1`.
2. Start or restart the simulation.
3. Ensure the clock generator is running.
4. Observe the 7-segment display as the counter advances.

The expected repeating sequence is:

`J → E → S → S → I → E`

Check that:
- The letters advance automatically with each clock cycle.
- The sequence contains all six display states.
- The sequence repeats continuously.
- The display does not show the Rock-Paper-Scissors result while JESSIE Mode is selected.

### 3. Test Mode Switching

1. Set `MODE_SELECT` to `0` and confirm that the Rock-Paper-Scissors result is displayed.
2. Change `MODE_SELECT` to `1` and confirm that the JESSIE sequence is displayed.
3. Switch back to `0` and confirm that the Rock-Paper-Scissors mode works again.

If all test cases pass and both modes operate correctly, the circuit is working as intended.


## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
