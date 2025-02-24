# Contents

* [Parts](#parts)
* [Tools](#tools)
* [Assembly](#assembly)

# Parts

For all brand-new parts, plan on a budget of at least $160.

> [!Note]
> Prices reflect what I spent in May 2021, and will differ over time.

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

![wiki-001](https://github.com/user-attachments/assets/a670880a-f733-4ece-9ec0-ecbfa706f86c)

> [!Warning]
> The servo motors are the most specific, non-substitutable part. The code in Clockworth is designed to work with the model called "Feedback 360° High Speed Servo" (#900-00360) made by the brand Parallax. If you buy motors with a different spec sheet, you will need to edit the code in `build/face.c` to properly control the new motor.

The motors being high-speed is actually detrimental to our design goals. This results in the clock hands being a little clumsy in their movements and directional precision. However, these motors were chosen for the feedback signal they give. As long as we maintain a 1:1 net gear ratio between servo and clock hand, the feedback allows our software to know where the hand is pointing so that it can calibrate itself, and never require manual intervention.

The way to fix the clumsiness of the hands would be to gear it down, which unfortunately would spoil our 1:1 gear ratio and undermine the whole purpose of having a feedback signal. 😢 If anybody out there finds a 360° servo motor with a feedback signal that's manufactured for low-speed high-precision movement, maybe they could improve on my design.

Until then, I think the clumsiness of the hands adds something to the charm and makes it more subtly apparent that it's a cool robot. After all, you can still tell time from it with plenty of precision for an art project.

<img src="https://github.com/user-attachments/assets/dbbf8e55-de59-4885-a31e-e51ef75ebd24" width="500" alt="Feedback 360° High Speed Servo Motors"/>

# Tools

* Wire-cutters.
* Soldering iron with solder.
* External monitor / keyboard / mouse, for initial setup of Raspberry Pi.

# Assembly

## Splice Cable Ends

The wire-cutters and soldering iron are necessary because you need to do some cable-splicing on the feeds from the servo motors, to separate them. They are manufactured with the power/ground/control wires attached in a row, which doesn't work for our needs.

Replace the ends of the conjoined wires with six individual pin header sockets.

<img src="https://github.com/user-attachments/assets/9d3ae4e0-d83c-438e-93d4-781c7c6714ed" alt="Using wire-cutters to strip cable ends" width="360"/>
<img src="https://github.com/user-attachments/assets/1d53756c-4905-4de4-a978-8b85bfb94a55" alt="Soldering cables" width="420"/>

<img src="https://github.com/user-attachments/assets/98a5cac0-6414-4f61-9b4f-769662616df1" alt="Servo motors with newly spliced, individual cable ends" width="780"/>

## Connect to Header Pins

Next, choose which motor you want to use as the hour hand and minute hand. The wires should attach to the [Raspberry Pi header pins](https://pinout.xyz/#) as follows:

| Clock Hand | Wire           | Color (at servo end)  | Physical Pin No. | Name     |
| ---------- | -------------- | ------ | ----------------:| -------- |
| _Hour_     | _Power_        | _Red_  |              _4_ | _5V Power_ |
| _Hour_     | _Ground_       | _Black_ |             _9_ | _Ground_   |
| Hour       | Feedback       | Yellow |               11 | GPIO 17  |
| Hour       | Control Signal | White  |               13 | GPIO 27  |
| _Minute_   | _Power_        | _Red_  |              _2_ | _5V Power_ |
| _Minute_   | _Ground_       | _Black_ |            _14_ | _Ground_   |
| Minute     | Feedback       | Yellow |               16 | GPIO 23  |
| Minute     | Control Signal | White  |               18 | GPIO 24  |

> [!Tip]
> For any italicized row above, you can switch the hour and minute wires and it won't affect anything.

| Outer view | Inner view |
|---|---|
| <img src="https://github.com/user-attachments/assets/d162f922-c7ab-43ae-9ce4-2269d9be9417" alt="Outer view of servo wires in pin header" width="300"/> | <img src="https://github.com/user-attachments/assets/3b0ddf7a-4d63-4104-abf4-9761d927af7c" alt="Inner view of servo wires in pin header" width="300"/> |

![wiki-008](https://github.com/user-attachments/assets/8ab79cbd-6a09-4d6a-acb5-42f58c05efca)
