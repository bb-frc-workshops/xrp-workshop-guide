# 6. Run the XRP Reference example

**XRP Reference** is WPILib's complete example program for the XRP. It includes:

- arcade drive with a gamepad or the keyboard
- servo arm control on two buttons
- two autonomous routines (distance-based and time-based) you pick from a dashboard
- a message printed when you press the board's **USER** button

It's a good first program, and a good starting point for your own code.

!!! warning "WPILib 2027 required"
    The Bluetooth firmware (v3) needs **WPILib 2027 or later**. Install it from the
    [WPILib releases page](https://github.com/wpilibsuite/allwpilib/releases) using the WPILib
    installer.

!!! tip "Using the workshop template?"
    If your facilitator gave you a template repository, skip **Create the project** and
    follow [Save your code with GitHub](github.md) to get your own copy. Then come back to
    [Connect to your robot](#connect-to-your-robot).

## Create the project

1. Open **WPILib VS Code**. Use the one the WPILib installer added, not a separate copy of
   VS Code.
2. Press ++ctrl+shift+p++ (++cmd+shift+p++ on a Mac) and run **WPILib: Create a new project**.
3. Fill in the project creator:
    - **Project type**: Example
    - **Language**: Java
    - **Example**: XRP Reference
    - **Base folder**: somewhere easy to find, such as `Documents/XRP`
    - **Project name**: for example `MyXRP`
    - **Team number**: any number. The XRP doesn't use it.
4. Click **Generate project** and open it in the current window when VS Code asks.
5. Wait for the first build to finish. The first one downloads dependencies and can take a
   few minutes.

## Connect to your robot

1. Turn the robot on, set it on a flat surface, and wait for the status LED to **stop
   blinking**.
2. Close the [system check](system-check.md) page if it's open. The robot only accepts one
   connection at a time.
3. In VS Code, press ++ctrl+shift+p++ and run **WPILib: Simulate Robot Code**. When asked,
   pick **Sim GUI**. The XRP extension is already turned on for XRP projects.
4. The simulator window opens. Open its **XRP Bluetooth** window (from the menu, if it isn't
   already showing):
    1. Click **Scan**.
    2. Select your robot's `WPIXRP-…` name. Robots that someone else is using show as
       **In use**.
    3. Click **Connect**.
    4. Click **Identify** and check that **your** robot's LED blinks.
    5. Optional: type up to 8 characters in **Computer label**, such as `Table 7`. Other people
       scanning will see your robot as "In use by Table 7".
5. Check the connection. In the simulator, the gyro values change when you rotate the robot by
   hand.

<!-- TODO: add a screenshot of the WPILib 2027 sim GUI's XRP Bluetooth window here. -->

## Drive in teleop

1. **Set up a joystick.** In the simulator's **System Joysticks** list, drag **Keyboard 0**
   (or your gamepad) into slot **0** of the **Joysticks** list.
2. In **Robot State**, click **Teleoperated**.
3. Drive:

    | Action | Keyboard 0 | Generic gamepad |
    |---|---|---|
    | Forward / back | ++w++ / ++s++ | Left stick up/down (axis 1) |
    | Turn | ++e++ / ++r++ | Axis 2 |
    | Arm to 45° (while held) | ++z++ (button 1) | Button 1 |
    | Arm to 90° (while held) | ++x++ (button 2) | Button 2 |

4. Press **USER** on the robot. The VS Code terminal shows `USER Button Pressed`.
5. Click **Disabled** to stop.

!!! note "Xbox controllers"
    The example turns with **axis 2**. On an Xbox controller that's the **left trigger**,
    so turning only goes one way. To use the right stick instead, change the `2` to `4` in
    `getArcadeDriveCommand()` in `RobotContainer.java`:

    ```java
    () -> -m_controller.getRawAxis(4)
    ```

## Run autonomous

1. Put the robot on the floor with about a metre of clear space.
2. Find the **SendableChooser** in the simulator under **NetworkTables → SmartDashboard**.
   You can open it as a widget. Pick **Auto Routine Distance** (the default) or
   **Auto Routine Time**.
3. In **Robot State**, click **Autonomous**.

The robot drives a short distance, turns 180°, drives back and turns again. The distance
routine uses the wheel encoders and the time routine uses a timer, so run both and compare
how accurately each one gets back to the start.

## When you're done

- Click **Disconnect** in the **XRP Bluetooth** window, or close the simulator, so other
  people (or the system check) can connect.
- Turn the robot off to save the batteries.

## A quick tour of the code

The example uses WPILib's **command-based** style. You build **subsystems** (pieces of
hardware) and **commands** (actions that use those subsystems).

| File | What it's for |
|---|---|
| `Robot.java` | The robot's modes: Disabled, Autonomous, Teleoperated and Utility. Each has an `init` method that runs once and a `periodic` method that runs every 20 ms. You rarely need to change it. |
| `RobotContainer.java` | Creates the subsystems, binds buttons to commands, sets default commands and builds the autonomous chooser. **Start here.** |
| `subsystems/` | One class per piece of hardware: `Drivetrain.java` and `Arm.java`. If you add a mechanism, give it a new subsystem here, such as `Lifter.java`. |
| `commands/` | Actions such as `ArcadeDrive`, `DriveDistance` and `TurnDegrees`, plus groups like `AutonomousDistance` that run several commands in sequence. |

A subsystem can only run **one command at a time**. When a new command needs the
drivetrain, the old one stops. When nothing else needs the drivetrain, its **default
command** (arcade drive) takes over again.

For a file-by-file walkthrough with exercises, see
[Inside the reference code](reference-code/index.md).

## Where to go next

- Work through [Inside the reference code](reference-code/index.md), a line-by-line tour of
  the example with [exercises](reference-code/exercises.md) to try.
- Read WPILib's [Programming the XRP](https://docs.wpilib.org/en/latest/docs/xrp-robot/programming-xrp.html)
  and [XRP hardware support](https://docs.wpilib.org/en/latest/docs/xrp-robot/hardware-support.html)
  pages.
- Browse more XRP examples in [bb-frc-workshops/xrp-examples](https://github.com/bb-frc-workshops/xrp-examples).
- Learn more about [command-based programming](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html).
- [Save your work to GitHub](github.md) so you can keep working on it after the workshop.
