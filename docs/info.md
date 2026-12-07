<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a 4-bit synchronous binary counter built using four D flip-flops and logic gates (NOT, XOR and AND).

The counter increases its value by one every time a clock pulse is received. All four D flip-flops share the same clock signal and update their stored values simultaneously.

The logic gates calculate the next binary value based on the current outputs of the flip-flops.

The counter supports 16 different states, counting from 0 to 15 in binary:

0000 = 0

0001 = 1

0010 = 2

0011 = 3

...

1110 = 14

1111 = 15

After reaching 1111, the next clock pulse returns the counter to 0000, and the counting cycle repeats.

The four output pins represent the binary count:

OUT0: Least significant bit (LSB)

OUT1: Second bit

OUT2: Third bit

OUT3: Most significant bit (MSB)

## How to test

Open the Wokwi simulation.

Click the green Play button to start the simulation.

Press the Step button to generate a clock pulse.

Observe the four output indicators (OUT0 to OUT3).

Each clock pulse should increase the binary count by one.

Continue pressing the Step button to observe the counter count from 0000 to 1111.

After reaching 1111, press Step again. The counter should return to 0000.

Repeat the process to verify that the counting cycle continues correctly.

## External hardware

This project uses:

RGB LED – provides visual output to indicate the counter's output states.

Buzzer – provides audio feedback based on the counter's output.

Both components are connected to the circuit outputs and can be tested in the Wokwi simulation.
