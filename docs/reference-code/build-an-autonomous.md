# Build your own autonomous routine

This page takes you through writing an autonomous routine from scratch: plan it, write it, test
it, then tune it until it's accurate. The example routine is a short "mission", but the steps
work for any routine.

Before you start, read [Commands](commands.md) and [Autonomous routines](autonomous.md). This
page reuses the example's `DriveDistance` and `TurnDegrees` commands.

!!! tip "Save first"
    [Commit your code](../github.md) before you start, and again each time the routine
    works a little better.

## The mission

The robot starts on a tape line. It drives out, turns left, goes to a "target", waves its arm,
then comes back to the start.

```mermaid
flowchart LR
    S(["Start line<br/>facing forward"]) -->|"1. forward 24 in"| C["Corner"]
    C -->|"2. turn left 90°<br/>3. forward 12 in"| T["Target"]
    T -->|"4. wave the arm<br/>5. turn around 180°<br/>6. forward 12 in"| C2["Corner"]
    C2 -->|"7. turn right 90°<br/>8. forward 24 in"| E(["Back at the start line"])
```

## Step 1: Plan on paper

Write the routine as a list of simple moves **before** you write any code. Each move should
be one thing: drive straight, turn on the spot, move the arm, or wait.

| # | Move | Distance or angle |
|---|---|---|
| 1 | Drive forward | 24 in |
| 2 | Turn left | 90° |
| 3 | Drive forward | 12 in |
| 4 | Raise the arm, wait 1 s, lower it | 180°, then 0° |
| 5 | Turn around | 180° |
| 6 | Drive forward | 12 in |
| 7 | Turn right | 90° |
| 8 | Drive forward | 24 in |

!!! tip "Sketch it"
    Draw the path, with an arrow showing which way the robot faces after each move. Most
    mistakes in autonomous routines are a turn in the wrong direction, and they're much
    easier to spot on paper.

## Step 2: Match each move to a command

| Move | Command | Direction |
|---|---|---|
| Drive forward *d* inches | `new DriveDistance(0.5, d, drivetrain)` | Positive speed = forward. Negative speed = backward. |
| Turn left *a* degrees | `new TurnDegrees(0.5, a, drivetrain)` | Positive speed = left (counter-clockwise) |
| Turn right *a* degrees | `new TurnDegrees(-0.5, a, drivetrain)` | Negative speed = right (clockwise) |
| Move the arm | `new InstantCommand(() -> arm.setAngle(angle), arm)` | 0 to 180 |
| Wait *t* seconds | `new WaitCommand(t)` | |

Distances and angles are **always positive**. The sign of the **speed** sets the direction.
A negative distance makes the command finish immediately (see
[DriveDistance](commands.md#drivedistance)).

## Step 3: Write the routine

Create a new file, `commands/AutonomousMission.java`. Right-click the `commands` folder in VS
Code, choose **New File**, and give it that name.

```java
import org.wpilib.command2.InstantCommand;
import org.wpilib.command2.SequentialCommandGroup;
import org.wpilib.command2.WaitCommand;

public class AutonomousMission extends SequentialCommandGroup { // (1)!
  public AutonomousMission(Drivetrain drivetrain, Arm arm) { // (2)!
    addCommands(
        // Out to the target
        new DriveDistance(0.5, 24, drivetrain),
        new TurnDegrees(0.5, 90, drivetrain), // left
        new DriveDistance(0.5, 12, drivetrain),

        // Wave the arm
        new InstantCommand(() -> arm.setAngle(180.0), arm),
        new WaitCommand(1.0), // (3)!
        new InstantCommand(() -> arm.setAngle(0.0), arm),

        // Back to the start
        new TurnDegrees(0.5, 180, drivetrain),
        new DriveDistance(0.5, 12, drivetrain),
        new TurnDegrees(-0.5, 90, drivetrain), // right
        new DriveDistance(0.5, 24, drivetrain));
  }
}
```

1. A `SequentialCommandGroup` runs its commands one after another. Each move from your plan
   becomes one line.
2. The routine uses the arm as well as the drivetrain, so it takes both as parameters.
   `AutonomousDistance` only takes the drivetrain.
3. `InstantCommand` finishes straight away, without waiting for the servo to get there. The
   wait gives the arm time to move up before it's sent back down.

The file also needs a `package` line and imports for `Drivetrain` and `Arm`. Copy the
`package` line from `AutonomousDistance.java`. For any class name that's underlined in red,
hover over it and choose **Quick Fix… → Import**.

The comments (`// Out to the target`, `// left`) are worth keeping. They make it easy to match
the code to your plan.

## Step 4: Add it to the chooser

In `RobotContainer.configureButtonBindings()`, add a line with the other chooser options:

```java
chooser.add("Mission", new AutonomousMission(drivetrain, arm));
```

To make it the routine that's picked when the program starts, use `addDefault` for it, and
change the old `addDefault` line to `add`. There should be only one `addDefault`.

## Step 5: Test it safely

1. Find a clear area of floor, about 1 m × 1 m, and mark a start line with tape.
2. Start the simulator and connect to the robot ([how](../reference-example.md#connect-to-your-robot)).
3. Pick **Mission** in the auto chooser.
4. Line the robot up on the start line, and click **Autonomous**.
5. Be ready to click **Disabled** if it heads somewhere it shouldn't.

If it does something unexpected, check [When it doesn't work](#when-it-doesnt-work) below.

!!! tip "See which step is running"
    Put a `PrintCommand` between steps. It prints to the VS Code terminal as that point in
    the routine is reached:

    ```java
    new DriveDistance(0.5, 24, drivetrain),
    new PrintCommand("Reached corner"),
    new TurnDegrees(0.5, 90, drivetrain),
    ```

## Step 6: Measure and tune

The first run is almost never exactly right. The robot overshoots each move a little, wheels
slip, and the small errors add up. Tuning means measuring what the robot **actually** does and
adjusting the numbers.

### Tune one move at a time

Don't tune the whole routine at once. Make a short test routine with just the move you're
tuning, add it to the chooser, and run it several times:

```java
chooser.add("Test: turn 90", new TurnDegrees(0.5, 90, drivetrain));
```

Record what happens. Run each test **three times** and use the average, because the robot
won't do exactly the same thing every time.

| Command | Asked for | Run 1 | Run 2 | Run 3 | Average |
|---|---|---|---|---|---|
| `DriveDistance` | 24 in | | | | |
| `TurnDegrees` | 90° | | | | |
| `TurnDegrees` | 180° | | | | |

To measure turns, use a protractor, a tape line to line up against, or the gyro heading from
the [Show sensor values](exercises.md#show-sensor-values) exercise.

### Adjust the numbers

If the average is off, change the number you ask for:

- **It goes too far.** Ask for less. If you ask for 24 in and it goes 25.5 in, try 22.5 in
  and measure again.
- **It turns too far.** Same idea. If 90° gives 98°, try 82° and measure again.
- **It's inconsistent from run to run.** Changing the number won't fix that. Slow the move
  down (try a speed of `0.4`), check the batteries, and try a different floor surface.

Once each move is right on its own, run the whole mission again.

!!! note "Your numbers belong to your robot"
    Tuned values depend on the robot, the floor and the batteries. A routine tuned on carpet
    will be off on a smooth table. Re-check your tuning when you change surfaces or put in
    fresh batteries.

## Step 7: Make it more reliable

### Add timeouts

If the robot hits something and its wheels can't turn, `DriveDistance` never reaches its
distance. The routine gets stuck, with the motors pushing, until autonomous ends.
`withTimeout` ends a command after a set time, whether or not it has finished:

```java
new DriveDistance(0.5, 24, drivetrain).withTimeout(4.0),
```

Time a normal run of each step first, then pick a timeout comfortably longer than that.

### Turn with the gyro

Encoder-based turns are the biggest source of error, because the wheels slip as the robot
spins. The [Turn with the gyro](exercises.md#turn-with-the-gyro) exercise builds a
`TurnDegreesGyro` command. Use it in place of `TurnDegrees` and compare the results.

### Slow down

Slower moves overshoot less. A speed of `0.5` is already only 25% power, because
[`arcadeDrive` squares its inputs](subsystems.md#what-arcadedrive-really-does). Go down in
small steps: below a certain speed the motors can't overcome friction, and the robot stalls.

## Going further: doing things at the same time

So far every step waits for the one before it to finish. Command groups can also run commands
**at the same time**. Each command runs the same way it would on its own. The difference is
when the group as a whole ends:

| Group | Ends when… | Example use | Shortcut |
|---|---|---|---|
| Sequential | The **last** command finishes | Everything above | `a.andThen(b)` |
| Parallel | **All** commands have finished | Raise the arm while driving | `a.alongWith(b)` |
| Race | **Any one** command finishes | Drive, but give up after 4 s | `a.raceWith(b)`, or `a.withTimeout(4.0)` |
| Deadline | The **first** command finishes, and the others are stopped | Turn while waving the arm, stopping the wave when the turn ends | `a.deadlineFor(b)` |

For example, raise the arm **while** driving back, instead of before:

```java
new DriveDistance(0.5, 24, drivetrain)
    .alongWith(new InstantCommand(() -> arm.setAngle(90.0), arm)),
```

!!! warning "Two commands at the same time can't share a subsystem"
    Commands that run in parallel must use **different** subsystems: here, one uses the
    drivetrain and the other the arm. Two drivetrain commands at once would fight over the
    motors, and WPILib stops the program with an error if you try to build that group.

### A shorter way to write it

WPILib also has a `Commands` class with short "factory" methods. You can build a routine in a
method in `RobotContainer`, without making a new file:

```java
public Command getShortMissionCommand() {
  return Commands.sequence(
      new DriveDistance(0.5, 24, drivetrain),
      Commands.runOnce(() -> arm.setAngle(180.0), arm),
      Commands.waitSeconds(1.0),
      Commands.runOnce(() -> arm.setAngle(0.0), arm),
      new DriveDistance(-0.5, 24, drivetrain));
}
```

```java
chooser.add("Short mission", getShortMissionCommand());
```

`Commands.runOnce` works like `new InstantCommand`, and `Commands.waitSeconds` like
`new WaitCommand`. Both styles do the same thing. A separate class is easier to find and
reuse, and a method is quicker for small routines.

## When it doesn't work

| What happens | Likely cause | Fix |
|---|---|---|
| The routine isn't in the chooser | It isn't added, or the program wasn't restarted | Add `chooser.add(...)` in `RobotContainer` and run **Simulate Robot Code** again |
| A different routine runs | The chooser is still on another option | Pick yours before clicking **Autonomous** |
| The robot doesn't move at all | Not connected, batteries flat, or a negative distance in the first step | Check the connection and batteries. Make distances positive. |
| One step is skipped | That step has a negative distance or angle | Make it positive, and use the **speed** sign for direction |
| A turn goes the wrong way | The speed sign is wrong | Positive = left, negative = right |
| The robot stops partway and never continues | A step can't finish, for example the robot is stuck against something | Add `.withTimeout(...)`, and check the path is clear |
| The routine stops early every time | Autonomous was disabled, or a button press interrupted it | Leave the robot in Autonomous, and don't press arm buttons if the routine uses the arm |
| The arm doesn't move, or moves too late | There's no `WaitCommand` after moving it | Add a wait so the servo has time to get there |
| Error at startup: "Multiple commands in a parallel composition cannot require the same subsystems" | Two commands in a parallel group use the same subsystem | Run them one after the other instead |

!!! info "For facilitators"
    - **Make it a challenge.** Tape a simple course on the floor, such as a box to park in or
      a cup to touch with the arm, and give teams a fixed number of attempts. Measuring and
      tuning becomes the point of the activity.
    - Insist on **Step 1** (the paper plan) before anyone touches code. Teams that skip it
      spend their time chasing turns in the wrong direction.
    - Encourage teams to **tune one move at a time**. The most common time sink is
      re-running the whole routine after each small change.
    - Fresh batteries make tuning consistent. A team whose robot "stopped being accurate"
      halfway through the session usually has tired batteries.
    - The [Exercises](exercises.md) page has more routine ideas: a square, stopping at a wall
      and following a line.
