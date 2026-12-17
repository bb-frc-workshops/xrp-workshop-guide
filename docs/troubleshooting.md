# Troubleshooting

## Power and batteries

**Nothing lights up.**
:   Check that the battery plug is fully pushed into the barrel jack, the switch is **on**, and
    every battery faces the right way. Try fresh batteries.

**The robot works on USB but the motors don't move.**
:   The motors only run on battery power. USB powers the board but not the motors. Put in
    batteries and switch the robot on.

**Bluetooth keeps dropping, or the robot resets while driving.**
:   **Low batteries** cause most XRP connection problems. Put in fresh or freshly charged
    batteries. On the non-beta board, the **LOW VOLT** LED lights when the supply is too low.
    It isn't a battery gauge, though, so don't wait for it.

**The power switch doesn't turn the board off.**
:   That's expected while USB is plugged in. USB powers the board whatever the switch says.

## Installing firmware

**No `RPI-RP2` or `RP2350` drive appears.**
:   - Use a **data** USB cable. Many cables only carry power.
    - Unplug USB, hold the boot button, plug USB back in, then release the button.
    - Try a different USB port, adapter or hub.

**I copied the file but nothing happened.**
:   You probably used the wrong board's firmware. See [Identify your board](boards.md), then
    copy the other file.

**I can't find `XRP-Status.txt`.**
:   It's on the **`PICODISK`** drive, which appears when the robot is running the WPILib
    firmware and plugged into USB. If you see `RPI-RP2` or `RP2350` instead, the firmware
    isn't installed yet.

## Connecting

**My robot isn't in the Bluetooth list.**
:   - Wait until the status LED stops blinking.
    - Check `XRP-Status.txt` to confirm the firmware version starts with `3.`. Robots from
      earlier seasons may still have the old WiFi firmware. If so,
      [install v3](firmware.md).
    - Someone else may be connected to it, maybe from a forgotten browser tab or WPILib
      simulator. In WPILib's scan list, the robot shows as **In use**.
    - Press **RESET** on the robot.

**The system check says my browser isn't supported.**
:   Use Chrome or Edge on a laptop or Android, or Bluefy on iPhone or iPad. Safari and
    Firefox don't support Web Bluetooth.

**The system check connects but shows no data.**
:   The Bluetooth link negotiated a packet size too small for the robot's status messages.
    Disconnect, turn Bluetooth off and on, and connect again, or try another computer.

**WPILib won't connect, but the system check works.**
:   - Close the system check tab first. Only one computer or tab can be connected at a time.
    - Check you're using **WPILib 2027 or later**. Earlier versions can't talk to firmware v3.

## Motors and driving

### Robot drives backwards or in circles

- Check that the left motor is plugged into **Motor L** and the right motor into **Motor R**.
  Left and right are as seen from behind the robot, with the casters at the front.
- In your own code, the **right motor must be inverted**. The motors are mounted
  mirror-image. The WPILib XRP templates already do this:

    ```java
    m_rightMotor.setInverted(true);
    ```

**A wheel doesn't spin at all.**
:   Check both ends of that motor's cable. The motor end is keyed; push it in until it's fully
    seated.

**An encoder doesn't count, or counts the wrong way.**
:   Re-seat the motor cable at both ends. Both encoders should count **up** when the robot
    drives forward. If one counts down, the motors are probably in the wrong ports.

**The robot stops by itself after a moment.**
:   The firmware stops the motors if it hears nothing from the laptop for **0.5 seconds**.
    That usually means the Bluetooth link is struggling (check the batteries), or the laptop
    is busy or asleep.

## Gamepad and controls

**Nothing happens when I press buttons or move the sticks.**
:   - In the simulator, check the gamepad is in slot **0** of **Joysticks**. If it says
      **Unassigned**, drag it there from **System Joysticks**.
    - Check the robot is in **Teleoperated**, not **Disabled**.
    - Move the sticks and watch the **Joysticks** panel. If nothing lights up, unplug the
      gamepad and flip the **X / D** switch on the back of Logitech controllers. The switch
      changes how buttons and axes are numbered. Then plug it back in.

## Programming

**The code won't build.**
:   Read the first error in the VS Code **Problems** panel or terminal. It usually names the
    file and line. A missing `;` or `}` is the usual suspect.

**My motor or servo code does nothing.**
:   - Use `XRPMotor` and `XRPServo`. The regular `Spark`, `PWMSparkMax` and `Servo` classes
      don't work on the XRP.
    - Check the channel numbers: motors are 0–3 (left, right, motor 3, motor 4). Servos are
      **4** (Servo 1) and **5** (Servo 2); on the non-beta board, also 6 and 7.
    - Check the command actually runs: it's bound to a button, or set as a subsystem's default
      command in `RobotContainer`.
    - A command that should keep running, like a drive command, needs `isFinished()` to return
      `false`, as `ArcadeDrive` does.
    - `XRPServo.setAngle()` takes degrees from 0 to 180.

## Sensors

**The line sensor or rangefinder reads nothing, or reads backwards.**
:   - Check the **Line** cable is in **Line** and the rangefinder cable is in **Range** (Beta)
      or **DIST** (non-beta). It's easy to swap them.
    - On the rangefinder, check that **Trig is blue** and **Echo is yellow**.
    - When you move a cable, pull it by the plastic shell, not the wires.

**The rangefinder always reads the maximum (4 m).**
:   Nothing is in range, the target is closer than 2 cm, or Trig and Echo are swapped.
    Soft or angled surfaces also scatter sound and read as "far".

**The gyro heading drifts.**
:   The gyro calibrates for 3–5 seconds after power-on, while the status LED blinks quickly.
    If the robot moved during that time, put it flat and still and press **RESET**.

## Servo arm

**The servo doesn't move.**
:   Check that it's plugged into **Servo 1** with the **black wire on GND**, and that outputs
    are **enabled**.

**The servo buzzes, slips, or the arm flops around.**
:   The gears are probably stripped, usually because someone moved the arm by hand while
    the robot was on. Replace the servo. To avoid it, never move the arm by hand while the
    robot is powered.

**The arm hits the chassis.**
:   It was pressed on at the wrong angle. See [Fit the servo arm](system-check.md#fit-the-servo-arm).

## Still stuck?

Ask a facilitator. Have these ready:

- your board type (Beta or non-beta)
- the firmware version from `XRP-Status.txt`
- what the system check reports
