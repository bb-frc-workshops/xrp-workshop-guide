# 1. Identify your board

There are two XRP control boards. They look alike and plug into the same chassis, but
they need **different firmware files**, so check which one you have before you start.

!!! tip "The 5-second check"
    **Is there a green Raspberry Pi Pico W module soldered onto the board?**

    - **Yes**, and it has a Micro-USB port: you have the **Beta** board.
    - **No**, and the board has its own USB-C port: you have the **non-beta XRP Controller**.

    Quick rule: **any green circuit board means Beta.** You can also count the servo ports:
    Beta has 2, non-beta has 4.

<div class="grid" markdown>

<figure markdown="span">
  ![XRP Controller Beta, with a green Pico W module on the board](https://docs.sparkfun.com/SparkFun_XRP_Controller/assets/img/XRP-Controller-Beta-Overview.jpg){ loading=lazy }
  <figcaption>**Beta** board. Note the green Pico W module. Photo: SparkFun Electronics</figcaption>
</figure>

<figure markdown="span">
  ![Non-beta XRP Controller with labelled components](https://docs.sparkfun.com/SparkFun_XRP_Controller/assets/img/XRP-Controller-Board-Annotated.jpg){ loading=lazy }
  <figcaption>**Non-beta XRP Controller**. No Pico module; it has USB-C and two rows of header pins. Photo: SparkFun Electronics</figcaption>
</figure>

</div>

## Side-by-side comparison

| | Beta | Non-beta XRP Controller |
|---|---|---|
| Kit | SparkFun KIT-22230 (retired) | SparkFun KIT-27644 (current) |
| Processor | Raspberry Pi **Pico W** module (RP2040) | **RP2350** on the board itself, with a Raspberry Pi Radio Module 2 |
| USB port | **Micro-USB** on the Pico W | **USB-C** |
| Boot button | **BOOTSEL**: white button on the green Pico W | **BOOT**: on the main board |
| Servo ports | 2 (Servo 1, Servo 2) | 4 (Servo 1 to 4) |
| Rangefinder port label | **Range** | **DIST** |
| Other sensor ports | Line, Extra, Qwiic | Line, Qwiic 0, Qwiic 1, and two 2×20 header rows |
| Extra LEDs | (none) | **LOW VOLT** LED and an RGB LED |
| WPILib firmware file | Name **contains** `-beta` | Name does **not** contain `-beta` |

Both boards have the same four motor ports (**Motor L**, **Motor R**, **Motor 3**,
**Motor 4**), a barrel jack for the battery pack, a power switch, a **RESET** button and a
**USER** button. The IMU (gyro and accelerometer) is on the board.

!!! warning "Write it down"
    Write **Beta** or **Non-beta** on a piece of tape on the chassis. You'll need it when
    you [install the firmware](firmware.md), and it helps whoever uses the robot next.

??? note "What about the NanoXRP?"
    The NanoXRP is a smaller robot on a purple Cytron board, sold only outside the US.
    The WPILib firmware has no build for it, so this guide doesn't cover it.

For full details of each board, see SparkFun's hardware overviews for the
[Beta](https://docs.sparkfun.com/SparkFun_XRP_Controller/hardware_overview_beta/) and
[non-beta](https://docs.sparkfun.com/SparkFun_XRP_Controller/hardware_overview/) boards.
