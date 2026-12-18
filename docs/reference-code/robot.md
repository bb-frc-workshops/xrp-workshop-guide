# Robot.java

`Robot.java` is where WPILib hands control to your program. It defines what happens in each
**robot mode**. In a command-based program like this one it stays short, because the real work
happens in subsystems and commands.

!!! tip "You rarely need to edit this file"
    Most changes belong in [RobotContainer.java](robot-container.md), subsystems or
    commands. The two places in `Robot.java` you might change are `autonomousInit()` and
    `autonomousExit()`.

## Robot modes

The robot is always in one of four modes. You pick the mode in the simulator's
**Robot State** panel.

| Mode | What it's for | Motors |
|---|---|---|
| **Disabled** | Safe state. The program starts in this mode. | Off |
| **Autonomous** | The robot drives itself using a pre-written routine. | On |
| **Teleoperated** | A person drives with a joystick or keyboard. | On |
| **Utility** | Testing and tuning. Earlier versions of WPILib call it **Test** mode. | On |

For each mode, `Robot` extends `TimedRobot`, which calls three methods:

- `…Init()` runs **once** when the mode starts.
- `…Periodic()` runs **every 20 ms** while the robot is in that mode.
- `…Exit()` runs **once** when the robot leaves that mode.

`robotPeriodic()` runs every 20 ms **in every mode**, after the mode's own `…Periodic()`.

## The code

Imports and the `package` line are left out here and in the code on the other pages.

```java
public class Robot extends TimedRobot {
  private Command autonomousCommand; // (1)!

  private final RobotContainer robotContainer;

  public Robot() {
    robotContainer = new RobotContainer(); // (2)!
  }

  @Override
  public void robotPeriodic() {
    CommandScheduler.getInstance().run(); // (3)!
  }

  @Override
  public void disabledInit() {}

  @Override
  public void disabledPeriodic() {}

  @Override
  public void autonomousInit() {
    autonomousCommand = robotContainer.getAutonomousCommand(); // (4)!

    if (autonomousCommand != null) {
      CommandScheduler.getInstance().schedule(autonomousCommand); // (5)!
    }
  }

  @Override
  public void autonomousPeriodic() {}

  @Override
  public void autonomousExit() {
    if (autonomousCommand != null) {
      autonomousCommand.cancel(); // (6)!
    }
  }

  @Override
  public void teleopInit() {} // (7)!

  @Override
  public void teleopPeriodic() {}

  @Override
  public void utilityInit() {
    CommandScheduler.getInstance().cancelAll(); // (8)!
  }

  @Override
  public void utilityPeriodic() {}

  @Override
  public void simulationInit() {}

  @Override
  public void simulationPeriodic() {} // (9)!
}
```

1. Remembers which autonomous routine is running, so `autonomousExit()` can stop it later.
2. The constructor runs once, when the program starts. It creates the `RobotContainer`, which
   creates the subsystems, binds the buttons and sets up the auto chooser.
3. **This is the most important line in the program.** Every 20 ms the command scheduler checks
   the buttons, runs the active commands and ends the finished ones. If you delete this line,
   nothing in the command-based program runs.
4. Asks `RobotContainer` which routine is picked in the auto chooser. It reads the chooser
   **once**, at the moment autonomous starts. Changing the chooser during autonomous does
   nothing until the next time autonomous starts.
5. Scheduling a command doesn't run it straight away. It tells the scheduler to start it on the
   next loop.
6. Stops the routine when you leave autonomous, even if it hasn't finished. The running
   command's `end()` method is still called, so the motors stop.
7. Empty, but driving still works in teleop. The drivetrain's **default command**
   (`ArcadeDrive`) starts whenever the drivetrain is free. See
   [RobotContainer.java](robot-container.md#the-default-command).
8. Stops every running command when Utility mode starts, so nothing left over from another mode
   keeps moving the robot.
9. The `simulation…` methods run because the program runs in the simulator, which is always
   the case with the XRP. The example doesn't use them.

### What happens when you click through the modes

| You click… | What runs |
|---|---|
| (program starts) | `Robot()` constructor → `RobotContainer()` → `disabledInit()` |
| **Autonomous** | `disabledExit()` → `autonomousInit()` schedules the chosen routine |
| **Disabled** | `autonomousExit()` cancels the routine. The scheduler also stops all other commands. |
| **Teleoperated** | `teleopInit()`, and the scheduler starts `ArcadeDrive` as the drivetrain's default command |

!!! note "Why the USER button still prints when the robot is disabled"
    When the robot is disabled, the scheduler cancels commands and won't start new ones.
    The exception is commands that say they **run when disabled**. `PrintCommand` is one
    of them, so pressing **USER** prints a message even in Disabled mode.

## Constants.java

```java
public final class Constants {
  public static class OperatorConstants {
    public static final int DRIVER_CONTROLLER_PORT = 0;
  }
}
```

`Constants.java` is a place for numbers that don't change, such as port numbers. Giving a
number a name makes code easier to read and lets you change it in one place.

The example **defines `DRIVER_CONTROLLER_PORT` but never uses it**. `RobotContainer` writes
`new Joystick(0)` instead. Using the constant is one of the
[exercises](exercises.md#use-the-controller-port-constant).

## Main.java

The generated project also has a `Main.java`. It just starts the robot program:

```java
public static void main(String... args) {
  RobotBase.startRobot(Robot::new);
}
```

Don't edit it unless you rename the `Robot` class.

## Check your understanding

??? question "`teleopInit()` and `teleopPeriodic()` are empty. Why does the robot still drive in teleop?"
    The drivetrain has a **default command**, `ArcadeDrive`, set in `RobotContainer`. The
    scheduler starts it whenever no other command is using the drivetrain. The scheduler runs
    from `robotPeriodic()`, which runs in every mode.

??? question "What would happen if you deleted the line in `robotPeriodic()`?"
    Nothing would run. Buttons wouldn't do anything, the robot wouldn't drive in teleop, and
    autonomous would be scheduled but never actually run.

??? question "You switch to Teleoperated halfway through the autonomous routine. What happens?"
    `autonomousExit()` cancels the routine. The command that was running gets its `end()`
    called, which stops the motors. When teleop starts, `ArcadeDrive` takes over the free
    drivetrain.

??? question "You pick **Auto Routine Time** in the chooser *while* the distance routine is running. Which routine runs?"
    The distance routine keeps running. The chooser is read only once, in `autonomousInit()`.
    Your new choice is used the next time you start autonomous.

!!! info "For facilitators"
    - Students often think `autonomousPeriodic()` is where autonomous code goes. Make the
      point that in command-based code the **scheduler** runs everything, and the
      `…Periodic()` methods are usually left empty.
    - A quick demo: comment out the line in `robotPeriodic()`, run the program, and show that
      nothing responds.
    - Comment out the `cancel()` in `autonomousExit()`, then switch from Autonomous to
      Teleoperated mid-routine. The routine keeps going, because it still owns the
      drivetrain, until it finishes. Then arcade drive takes over.
