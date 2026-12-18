# Autonomous routines

The two autonomous routines don't add any new driving code. They **combine** the commands
from the [previous page](commands.md) into a sequence.

## Command groups

```java
public class AutonomousDistance extends SequentialCommandGroup { // (1)!
  public AutonomousDistance(Drivetrain drivetrain) {
    addCommands( // (2)!
        new DriveDistance(-0.5, 10, drivetrain),
        new TurnDegrees(-0.5, 180, drivetrain),
        new DriveDistance(-0.5, 10, drivetrain),
        new TurnDegrees(0.5, 180, drivetrain));
  }
}
```

1. A `SequentialCommandGroup` is itself a command. It runs the commands inside it **one at a
   time, in order**. Each one starts when the one before it finishes, and the group finishes
   after the last one.
2. The group's requirements are all of its commands' requirements put together, here just the
   drivetrain. While the group runs, `ArcadeDrive` stays off for the **whole** routine, not
   just during each step.

Because a group is a command, you can put groups inside other groups, schedule them, bind them
to buttons, or add them to the chooser, just like any other command.

## What AutonomousDistance does, step by step

| Step | Command | Motors (after [squaring](subsystems.md#what-arcadedrive-really-does)) | Ends when |
|---|---|---|---|
| 1 | `DriveDistance(-0.5, 10)` | Both −0.25: **backward** | The wheels have averaged 10 in (about 788 counts) |
| 2 | `TurnDegrees(-0.5, 180)` | Left +0.25, right −0.25: **clockwise** | Each wheel has averaged 9.58 in |
| 3 | `DriveDistance(-0.5, 10)` | Both −0.25: backward | 10 in more |
| 4 | `TurnDegrees(0.5, 180)` | Left −0.25, right +0.25: **counter-clockwise** | 9.58 in more |

The robot goes out, turns around, comes back and turns around again, so it should end up
roughly where it started, facing the same way. The two turns go in **opposite** directions,
so the robot "unwinds" instead of spinning a full 360°.

!!! question "Which end of the robot leads?"
    Every speed in this routine is **negative**. That's the same direction the robot goes
    when you pull the joystick **back**. Run the routine and watch which end of the robot
    leads. Making it drive the other way is one of the
    [exercises](exercises.md#drive-the-other-way).

## What AutonomousTime does

```java
public AutonomousTime(Drivetrain drivetrain) {
  addCommands(
      new DriveTime(-0.6, 2.0, drivetrain),
      new TurnTime(-0.5, 1.3, drivetrain),
      new DriveTime(-0.6, 2.0, drivetrain),
      new TurnTime(0.5, 1.3, drivetrain));
}
```

| Step | Command | Motors (after squaring) | Ends when |
|---|---|---|---|
| 1 | `DriveTime(-0.6, 2.0)` | Both −0.36: backward | 2.0 s have passed |
| 2 | `TurnTime(-0.5, 1.3)` | Left +0.25, right −0.25: clockwise | 1.3 s have passed |
| 3 | `DriveTime(-0.6, 2.0)` | Both −0.36: backward | 2.0 s have passed |
| 4 | `TurnTime(0.5, 1.3)` | Left −0.25, right +0.25: counter-clockwise | 1.3 s have passed |

It's the same shape as the distance routine, but nothing in it measures where the robot
actually is. The 1.3 s turn is meant to be about a half turn, but nothing checks that it
is.

## Why the two routines end up in different places

Run both routines a few times and mark where the robot stops. You should see:

- **The distance routine is more repeatable.** The drives are a fixed distance whatever the
  battery level.
- **The time routine changes with battery level.** On tired batteries the motors spin more
  slowly, so the robot covers less ground and turns less in the same time.
- **Neither is perfect.** Both overshoot slightly, because the end condition is only checked
  every 20 ms and the robot rolls on a little. Wheels slip on smooth floors, and the encoders
  can't see that.

These small errors add up from step to step. If the first turn is 170° instead of 180°, the
return leg heads off at an angle and the robot ends up well away from where it started.

## How the chooser picks a routine

```java
// RobotContainer
chooser.addDefault("Auto Routine Distance", new AutonomousDistance(drivetrain));
chooser.add("Auto Routine Time", new AutonomousTime(drivetrain));
Tunables.publish("Auto Chooser", chooser);

// Robot.autonomousInit()
autonomousCommand = robotContainer.getAutonomousCommand(); // chooser.getSelected()
CommandScheduler.getInstance().schedule(autonomousCommand);
```

To add your own routine: write a new command group, add **one** `chooser.add(...)` line in
`RobotContainer`, and it shows up in the drop-down. You don't need to change `Robot.java`.
[Build your own autonomous](build-an-autonomous.md) walks through this step by step.

## Check your understanding

??? question "How would you make the robot drive a 20-inch square?"
    Four pairs of `DriveDistance(…, 20, …)` and `TurnDegrees(…, 90, …)`, all turning the same
    way. See the [square exercise](exercises.md#drive-a-square).

??? question "During step 2 of `AutonomousDistance`, can you drive with the joystick?"
    No. The whole group requires the drivetrain for the entire routine, so `ArcadeDrive`
    can't run until the group finishes or is cancelled.

??? question "Why doesn't `AutonomousDistance` need its own `initialize()`, `execute()` and `isFinished()`?"
    `SequentialCommandGroup` already has them. They start each inner command in turn and
    finish when the last one does. The subclass only has to say *which* commands to run.

??? question "In `AutonomousTime`, why is the turn time 1.3 s and not some value worked out from the robot's size?"
    A time-based turn has no sensor feedback, so the only way to get the right value is to try
    it and adjust. It's only right for one robot, on one floor, with one battery level.

!!! info "For facilitators"
    - A good group activity: tape a start line on the floor, run each routine three times,
      and mark the end positions. The spread of the marks makes the difference between the
      routines easy to see.
    - Ask: "What would make the turns more accurate?" This leads to the gyro, and to the
      [gyro exercise](exercises.md#turn-with-the-gyro).
    - Students often try to put a `while` loop or `Thread.sleep()` in a command to "wait".
      Point them to `isFinished()`. A command that blocks freezes the whole program: no
      other commands, buttons or sensor updates run until it returns.
