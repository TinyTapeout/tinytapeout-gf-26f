<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is an 8-habit digital tracker that allows users to track the progress of eight different habits independently.

The project uses eight DIP switches as habit selectors. Each switch represents one habit. When a switch is selected, the circuit identifies the corresponding habit and displays its current count on a 7-segment display.

A pushbutton is used to increment the count of the selected habit. Each habit has its own counter, so its progress is stored independently. Switching between habits does not reset or affect the counts of other habits.

The counter uses digital logic gates and D flip-flops to store and update the counts. Each habit has a 4-bit counter that can represent values from 0 to 9. When the count reaches 9, the next increment returns it to 0.

A reset pushbutton clears all eight habit counters.

The circuit is designed using digital logic components in Wokwi and follows the Tiny Tapeout input/output interface.

## How to test

1. Start the Wokwi simulation.
2. Turn ON one DIP switch to select a habit. Only one DIP switch should be ON at a time.
3. Check the 7-segment display to see the selected habit's current count.
4. Press the green STEP pushbutton to increase the selected habit's count by one.
5. Turn OFF the current DIP switch and select another habit using a different DIP switch.
6. Press STEP to increase the newly selected habit's count.
7. Switch back to the previous habit and verify that its earlier count has been retained.
8. Repeat the process to test all eight habit counters.
9. Press the red RESET pushbutton to reset all eight counters to zero.

Each habit should maintain its own count independently, from 0 to 9. After reaching 9, the next increment should return the count to 0.

## External hardware

The project uses the following hardware components in the Wokwi simulation:

- 1 × 8-way DIP switch for selecting between eight habits.
- 1 × green pushbutton for incrementing the selected habit's count.
- 1 × red pushbutton for resetting all habit counters.
- 1 × clock generator for providing clock signals.
- 1 × slide switch for selecting the clock source.
- 1 × 7-segment display for showing the selected habit's count.
- D flip-flops for storing the eight independent counters.
- Logic gates for habit selection, counter updates and display control.
- Tiny Tapeout input and output interface blocks.

