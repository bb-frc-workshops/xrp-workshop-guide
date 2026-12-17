# 5. Run the system check

The **[XRP System Check](https://bb-frc-workshops.github.io/xrp-system-test/)** web page
connects to your robot over Bluetooth and tests every part of it: battery, gyro and
accelerometer, line sensors, rangefinder, user button, and each motor and encoder. You
don't need to install anything.

[Open the XRP System Check :material-open-in-new:](https://bb-frc-workshops.github.io/xrp-system-test/){ .md-button .md-button--primary }

## Before you start

- [ ] The robot has the **WPILib firmware v3.0 or newer** ([install it](firmware.md)).
- [ ] You're using a supported browser:
    - **Chrome** or **Edge** on Windows, macOS, Linux or ChromeOS
    - **Chrome** on Android
    - **Bluefy** on iPhone or iPad. Safari and Firefox don't support Web Bluetooth.
- [ ] Bluetooth is turned on for your laptop or phone.
- [ ] Fresh batteries are in, and the robot is switched **on**.
- [ ] The status LED has **stopped blinking**. Leave the robot flat and still while it
      calibrates.
- [ ] Nobody else is connected to your robot, for example from WPILib.

## Connect

1. Click **Connect**.
2. Pick your robot's `WPIXRP-…` name from the list. You'll find the name in
   `XRP-Status.txt`; see [Step 4 of the firmware install](firmware.md#step-4-check-the-install-and-find-your-robots-name).
3. The status pill changes to **Connected**, and the battery voltage appears at the top.
4. Click **Identify (blink)**. The status LED on **your** robot should blink. If a robot
   across the room blinks instead, disconnect and pick a different name.

## Run the quick check

1. **Lift the robot so its wheels are off the table.** Prop it on a roll of tape or a box.
2. Click **Run check** and follow the prompts. It asks you to press the user button and to
   hold the robot over light and dark surfaces.
3. Each step shows a pass or fail result.

You can stop the motors at any time with **STOP** or the **space bar**. The motors also stop
if you switch tabs or lose the connection.

### What "good" looks like

| Check | Expected result |
|---|---|
| Battery | About 5–6 V on fresh AA batteries. Much lower means tired batteries. |
| Accelerometer | About **1.00 g** total while the robot sits still. |
| Gyro | The heading stays almost still while the robot isn't moving. |
| Line sensors | Low (near 0 V) over **white**, high (near 5 V) over **black**. |
| Rangefinder | Changes as you move your hand in front of it, between 2 cm and 4 m. |
| User button | Lights up when you press **USER** on the board. |
| Left / right motor | Each wheel spins forward and backward, and its encoder counts **up** when the wheel turns forward. |

If a check fails, look it up on the [Troubleshooting](troubleshooting.md) page. The most
common causes are swapped motor ports, swapped sensor ports, and Trig/Echo swapped on the
rangefinder.

## Fit the servo arm

If you have the servo, fit the arm now (see [Optional sensors](sensors.md#fit-the-arm)).

!!! danger "Press straight on, never twist"
    The servo is powered during this step, so it's holding its position. Press the arm
    **straight down** onto the shaft. **Don't twist or turn it** to line it up, or you'll strip
    the servo's gears. If the angle is wrong, pull the arm straight off, move the slider, and
    press it on again.

1. Turn on **Enable**. In the **Servos** panel, slide **Servo 1** between 0 and 180 and
   watch which way the shaft turns.
2. Set **Servo 1** to **0°**.
3. Press the arm onto the servo shaft so it points to its **resting position**: down inside
   the robot at the end of its travel, as in the photo below.
4. Slowly move the slider up to 180°. The arm should swing up and over to the back of the
   robot and finish just below horizontal, without hitting anything. If it hits something,
   pull the arm off, return the slider to 0° and press the arm on again.
5. Turn **Enable** off.

<figure markdown="span">
  ![Servo arm at the end of its travel](https://xrpusersguide.readthedocs.io/en/latest/_images/mounted_servo_arm.png){ loading=lazy width="420" }
  <figcaption>The arm at one end of its travel. Photo: XRP User's Guide (WPI)</figcaption>
</figure>

## Try driving

Turn on **Enable** and use the **Drive** joystick, or hold **W A S D**, to drive the
robot around on the floor. If it drives the wrong way or spins in circles, see
[Troubleshooting](troubleshooting.md#robot-drives-backwards-or-in-circles).

## Disconnect

When you're done, **close the tab or disconnect**. The robot only accepts one connection at
a time, and WPILib can't connect until the page lets go.

:tada: Your XRP is built, flashed and tested. Next, [run the XRP Reference example](reference-example.md)
from WPILib.
