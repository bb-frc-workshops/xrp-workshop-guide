# 4. Install the WPILib firmware

New XRPs ship with MicroPython firmware for XRPCode. WPILib needs the **WPILib XRP
firmware** instead. You install it by copying one file onto the robot. It takes about
5 minutes.

!!! info "Firmware v3 and WPILib 2027"
    The WPILib XRP firmware v3 talks to your laptop over **Bluetooth**. It's the supported
    firmware from WPILib 2027 onward, and it needs **WPILib 2027 or later**.

    If a robot was set up for an earlier season, its old WiFi firmware won't work with
    WPILib 2027 or the system check. Install v3 using the steps below.

!!! note "Back up any MicroPython programs first"
    Installing the WPILib firmware probably erases programs saved on the robot from XRPCode.
    Download anything you want to keep first. You can
    [switch back to MicroPython](#switching-back-to-xrpcode-micropython) later.

## Step 1: Download the right file

1. Open the [v3.0.0 release page](https://github.com/wpilibsuite/xrp-wpilib-firmware/releases/tag/v3.0.0)
   and expand **Assets**.
2. Download the zip for **your board** ([how to tell](boards.md)):

    | Your board | Download |
    |---|---|
    | **Beta** (green Pico W, Micro-USB) | `xrp-wpilib-firmware-beta-3.0.0-439f266.zip` |
    | **Non-beta** (USB-C) | `xrp-wpilib-firmware-3.0.0-439f266.zip` |

3. Unzip it. Inside is one `.uf2` file. That file is the firmware.

!!! tip "Wrong file?"
    If you copy the wrong board's file, nothing breaks. The robot just won't take it. Get the
    other file and try again.

## Step 2: Put the robot in bootloader mode

1. Plug the robot into your laptop with a **data** USB cable. The red power LED lights up
   even with the power switch off.
2. Press and hold the boot button:
    - **Beta**: the white **BOOTSEL** button on the green Pico W, next to its USB port.
    - **Non-beta**: the **BOOT** button on the board.
3. While still holding the boot button, press and release **RESET**.
4. Release the boot button.

<figure markdown="span">
  ![XRP reset button](https://docs.wpilib.org/en/stable/_images/xrp-reset-button.png){ loading=lazy width="420" }
  <figcaption>The RESET button. Image: WPILib documentation, CC BY 4.0</figcaption>
</figure>

A new USB drive appears on your laptop:

- **Beta**: `RPI-RP2`
- **Non-beta**: `RP2350`

??? question "No drive appeared?"
    - Unplug the USB cable. Hold the boot button, plug the cable back in, then release the
      button.
    - Try a different cable. Many USB cables only carry power, not data.
    - Try a different USB port, or a different adapter or hub.

## Step 3: Copy the firmware onto the drive

Drag the `.uf2` file onto the `RPI-RP2` or `RP2350` drive.

The drive disappears by itself after a few seconds, and the robot restarts running the
WPILib firmware. Your computer may warn that the drive was "not ejected properly". That's
normal; ignore it.

## Step 4: Check the install and find your robot's name

After the restart, a drive called **`PICODISK`** appears. Open the file
**`XRP-Status.txt`** on it. It shows:

- the **firmware version**. It should start with `3.`.
- the robot's **Bluetooth name**, which looks like **`WPIXRP-1a2b-3c4d`**.

!!! tip "Label your robot"
    Write the Bluetooth name on the tape label next to "Beta" or "Non-beta". In a room full
    of XRPs, the name is the only way to tell which one is yours when you connect.

Unplug the USB cable. You're ready for the [system check](system-check.md).

## What the robot does when it starts

Every time you turn the robot on or press **RESET**:

1. **The status LED blinks quickly for 3–5 seconds.** (It's green on the Beta board; it may be blue on the non-beta board.) The gyro is calibrating. Keep the robot
   **flat and still** until it stops, or headings will drift.
2. **The robot starts advertising over Bluetooth** with its `WPIXRP-…` name, ready to
   connect.

<!-- TODO: uncomment once the system check has a Rename option.
## Optional: rename your robot

You can give your robot a friendlier name, such as `WPIXRP-Team7`. The `WPIXRP-` prefix
always stays.

1. Connect with the [system check](system-check.md).
2. Click **Rename** and type the part after `WPIXRP-`: 1–19 ordinary characters.
3. The robot saves the name and restarts. Reconnect using the new name.

Update the name on your robot's tape label too.
-->

## Finding your robot in a crowded room

Every robot has a generated name like `WPIXRP-1a2b-3c4d`. To check which physical robot you're
connected to, use **Identify** in the [system check](system-check.md) or in WPILib's
**XRP Bluetooth** window. The status LED on that robot blinks for 5 seconds.

!!! warning "Anyone nearby can connect"
    The v3 firmware doesn't use Bluetooth pairing. Anyone within range can connect to an idle
    XRP, drive it or rename it. Only one computer can be connected at a time, so
    **disconnect when you're done**.

## Switching back to XRPCode / MicroPython

To use the robot with XRPCode again, install MicroPython the same way:

1. Download the MicroPython `.uf2` for your board:
   [non-beta](https://micropython.org/download/SPARKFUN_XRP_CONTROLLER/) ·
   [Beta](https://micropython.org/download/SPARKFUN_XRP_CONTROLLER_BETA/).
2. Follow Steps 2 and 3 above.
3. Connect to [XRPCode](https://xrpcode.wpi.edu). It offers to install the XRP library.
