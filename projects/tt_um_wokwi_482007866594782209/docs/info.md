<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a Rock-Paper-Scissors game using combinational logic gates.

There are two players, each with two input switches. The inputs represent the player's choice:

- `00` = Rock
- `01` = Paper
- `10` = Scissors
- `11` = Invalid

Player A uses `IN0` and `IN1`, while Player B uses `IN6` and `IN7`. The other four inputs are not used.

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

The circuit uses only combinational logic, so the result updates immediately whenever the input switches change. No clock or memory elements are required.

## How to test

1. Set the input switches for Player A using `IN0` and `IN1`.
2. Set the input switches for Player B using `IN6` and `IN7`.
3. Leave `IN2` to `IN5` at `0`, as they are not used.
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

If the displayed result matches the expected result for all test cases, the circuit is working correctly.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
