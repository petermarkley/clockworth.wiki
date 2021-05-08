# Intro

Clockworth is a robotics project, which means that it combines both hardware and software.

# Hardware

## Functioning Parts

For all brand-new parts, plan on a budget of at least $160.

| Item                                    | Qty | Approx. Price  |
| --------------------------------------- |:---:| ------:|
| Raspberry Pi 3 Model B+                 |  1  |    $40 |
| Power Supply, 5V 3A Micro USB           |  1  |     $6 |
| Parallax Feedback 360° High Speed Servo* |  2  |    $28 |
| USB Audio Interface                     |  1  |     $8 |
| Small Computer Speakers                 |  1  |     $9 |
| AC USB-A Power Adapter (if needed for speakers) | 1 | $5 |
| MicroSD Card, 16GB or bigger            |  1  |    $12 |
| Raspberry Pi Case                       |  1  |     $5 |
| Clock Movement Kit (with 2 movements)   |  1  |     $9 |
| PCB Wires with Individual Pin Header Sockets | 6 | *n/a* |
| **Total**                               |     |   **$150** |

**Warning:** The servo motors are the most specific, non-substitutable part. The code in Clockworth is designed to work with the model called "Feedback 360° High Speed Servo" (#900-00360) made by the brand Parallax. If you buy motors with a different spec sheet, you will need to edit the code in `build/face.c` to properly control the new motor.

Make sure you have wire-cutters and a soldering iron handy. Once you have the parts, you will need to do some cable-splicing on the feeds from the servo motors, to separate them. They are manufactured with the power/ground/control wires attached in a row, which doesn't work for our needs.

Replace the ends of the conjoined wires with the six individual pin header sockets.

Next, choose which motor you want to use as the hour hand and minute hand. The wires should attach to the [Raspberry Pi header pins](https://pinout.xyz/#) as follows:

| Clock Hand | Wire           | Color  | Physical Pin No. | Name     |
| ---------- | -------------- | ------ | ----------------:| -------- |
| Hour       | Power          | Red    |                2 | 5V Power |
| Hour       | Ground         | Black  |               14 | Ground   |
| Hour       | Feedback       | Yellow |               16 | GPIO 23  |
| Hour       | Control Signal | White  |               18 | GPIO 24  |
| Minute     | Power          | Red    |                4 | 5V Power |
| Minute     | Ground         | Black  |                9 | Ground   |
| Minute     | Feedback       | Yellow |               11 | GPIO 17  |
| Minute     | Control Signal | White  |               13 | GPIO 27  |

## Housing

This part is the least prescriptive, and most aesthetically significant.
1. Find a working clock that suits your taste.*
2. Rip out its guts.
3. Replace with your Clockworth assembly!

**Note:** The fully assembled functioning parts will need a depth of 60mm (2.36 inches), and a width/height of 20cm x 20cm (8"x8").

That's very thick, I know. 😢 The mechanics of the servo motors are the most unyielding requirement.

# Software

Lorem ipsum dolor sit amet.