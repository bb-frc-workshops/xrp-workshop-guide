# XRP Workshop Guide

This guide takes you from a box of parts to a working XRP robot that's ready for
**WPILib** programming. Work through the pages in order:

| Step | What you'll do | Time |
|---|---|---|
| [1. Identify your board](boards.md) | Work out which XRP control board you have. This decides which firmware file you need. | 2 min |
| [2. Build the robot](assembly.md) | Assemble the chassis, motors, wheels, battery pack and controller. | 15–20 min |
| [3. Optional sensors](sensors.md) | Add the line follower, the ultrasonic rangefinder and the servo arm. | 10 min |
| [4. Install the WPILib firmware](firmware.md) | Replace the factory MicroPython firmware with the WPILib firmware. | 5 min |
| [5. Run the system check](system-check.md) | Connect from your browser over Bluetooth and confirm every part works. | 5 min |
| [6. Run the XRP Reference example](reference-example.md) | Drive the robot from WPILib and run an autonomous routine. | 15 min |
| [7. Save your code with GitHub](github.md) | Copy the workshop template, then commit and push your changes. | 10 min |

If something doesn't work, see [Troubleshooting](troubleshooting.md).

!!! info "This guide is for WPILib, not XRPCode"
    The official XRP guides are written for **XRPCode** with MicroPython or Blockly. This
    guide covers the same hardware but sets the robot up for **WPILib** (Java, C++ or
    Python, from WPILib VS Code). Skip any step in other guides that mentions XRPCode,
    MicroPython or the "Installation Verification Test".

## What you need

- [ ] An XRP kit. Both the **Beta** and the current **non-beta** kit work.
- [ ] 4 × AA batteries. Rechargeable NiMH cells work best.
- [ ] A **data** USB cable. A charge-only cable won't work.
    - Beta board: **Micro-USB**
    - Non-beta board: **USB-C**
- [ ] A laptop that can copy files to a USB drive (to install the firmware), with Bluetooth
- [ ] **WPILib 2027 or later** installed, for steps 6 and 7
- [ ] A Bluetooth browser for the system check:
    - **Chrome** or **Edge** on Windows, macOS, Linux, ChromeOS or Android
    - **Bluefy** on iPhone or iPad

You don't need any tools. Every part of the XRP snaps together.

## How the WPILib XRP setup works

Your WPILib robot program **runs on your laptop**, not on the robot. The XRP runs a small
firmware that receives motor and servo commands and sends back sensor readings over a
wireless link. You never deploy code to the robot; you press **Simulate Robot Code** in
WPILib VS Code, and the simulator talks to the real XRP.

That's why the firmware step matters. Without the WPILib firmware, WPILib can't talk to
the robot.
