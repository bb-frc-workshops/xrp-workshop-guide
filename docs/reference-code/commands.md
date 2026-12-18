# Commands

A **command** is one action the robot takes, such as "drive 10 inches" or "turn 180°". Every
command in the example extends `Command` and fills in the same four methods. Once you
understand those four, you can read any command.

## The command lifecycle

```mermaid
stateDiagram-v2
    direction LR
    [*] --> initialize: scheduled
    initialize --> execute
    execute --> isFinished
    isFinished --> execute: false (wait 20 ms)
    isFinished --> end: true → end(false)
    execute --> end: cancelled or interrupted → end(true)
    end --> [*]
```

| Method | When it runs | Typical job |
|---|---|---|
| **Constructor** | Once, when the command object is **created**. For the example's commands, that's at program startup. | Save the settings (speed, distance), and declare **requirements** with `addRequirements()` |
| `initialize()` | Once, each time the command **starts** | Reset sensors and record the starting time |
| `execute()` | Every 20 ms while it runs | Set the motors |
| `isFinished()` | Every 20 ms, straight after `execute()` | Return `true` when the job is done |
| `end(interrupted)` | Once, when it stops | Stop the motors. `interrupted` is `true` if it was cancelled or another command took over. |

!!! warning "Constructor vs. `initialize()`"
    The constructor runs **once**. A command can be started many times, for example each time
    autonomous runs. Anything that has to happen **every time** the command starts, such as
    resetting the encoders or noting the start time, belongs in `initialize()`.

All five commands below call `addRequirements(drive)` in their constructor. That tells the
scheduler "this command uses the drivetrain". When a new command needs the drivetrain, the
scheduler **interrupts** whichever command is using it.

## ArcadeDrive

Drives with live joystick input. It's the drivetrain's
[default command](robot-container.md#the-default-command).

```java
public ArcadeDrive(
    Drivetrain drivetrain,
    Supplier<Double> xaxisVelocitySupplier, // (1)!
    Supplier<Double> zaxisRotateSupplier) {
  this.drivetrain = drivetrain;
  this.xaxisVelocitySupplier = xaxisVelocitySupplier;
  this.zaxisRotateSupplier = zaxisRotateSupplier;
  addRequirements(drivetrain);
}

@Override
public void initialize() {}

@Override
public void execute() {
  drivetrain.arcadeDrive(xaxisVelocitySupplier.get(), zaxisRotateSupplier.get()); // (2)!
}

@Override
public void end(boolean interrupted) {}

@Override
public boolean isFinished() {
  return false; // (3)!
}
```

1. A `Supplier<Double>` is a lambda that returns a number when you call `.get()`. See
   [Lambdas and method references](robot-container.md#lambdas-and-method-references).
2. Reads the joystick **again** every 20 ms and sends it to the drivetrain.
3. **Never finishes.** It only stops when another command, such as an autonomous routine,
   needs the drivetrain. That's normal for a default command.

## DriveDistance

Drives straight until the wheels have travelled a set distance.

```java
public DriveDistance(double velocity, double inches, Drivetrain drive) {
  distance = inches;
  this.velocity = velocity; // (1)!
  this.drive = drive;
  addRequirements(drive);
}

@Override
public void initialize() {
  drive.arcadeDrive(0, 0);
  drive.resetEncoders(); // (2)!
}

@Override
public void execute() {
  drive.arcadeDrive(velocity, 0); // (3)!
}

@Override
public void end(boolean interrupted) {
  drive.arcadeDrive(0, 0); // (4)!
}

@Override
public boolean isFinished() {
  return Math.abs(drive.getAverageDistanceInch()) >= distance; // (5)!
}
```

1. The **sign** of `velocity` sets the direction: positive is forward, negative is backward.
   `inches` should always be positive.
2. Resets the encoders to 0 so the distance is measured from **here**, not from wherever the
   robot was before.
3. Straight ahead, no turning. Remember that `arcadeDrive` squares its input, so 0.5 really
   means 25%.
4. Always stop the motors in `end()`. It runs whether the command finished normally or was
   cancelled.
5. `Math.abs` makes this work in both directions. Driving backward gives a negative
   distance, and the absolute value turns it positive so it can be compared with `inches`.

!!! note "It always goes a little too far"
    `isFinished()` is only checked every 20 ms. When it returns `true`, the robot is already
    at or past the target, and it keeps rolling briefly after the motors stop. Driving faster
    means more overshoot.

## TurnDegrees

Spins on the spot until the wheels have travelled the distance that matches the requested angle.

```java
@Override
public void initialize() {
  drive.arcadeDrive(0, 0);
  drive.resetEncoders();
}

@Override
public void execute() {
  drive.arcadeDrive(0, velocity); // (1)!
}

@Override
public void end(boolean interrupted) {
  drive.arcadeDrive(0, 0);
}

@Override
public boolean isFinished() {
  double inchPerDegree = Math.PI * 6.102 / 360; // (2)!
  return getAverageTurningDistance() >= (inchPerDegree * degrees);
}

private double getAverageTurningDistance() {
  double leftDistance = Math.abs(drive.getLeftDistanceInch()); // (3)!
  double rightDistance = Math.abs(drive.getRightDistanceInch());
  return (leftDistance + rightDistance) / 2.0;
}
```

1. No forward speed, only turn. Positive `velocity` turns counter-clockwise and negative turns
   clockwise.
2. See the maths below.
3. When spinning, one wheel goes forward and the other backward. Taking the absolute value of
   **each** wheel before averaging stops the two from cancelling out.

### The turning maths

When the robot spins on the spot, each wheel travels around a circle. The circle's diameter is
the distance between the two wheels, called the **track width**. The comment in the code
puts it at **6.102 inches** (155 mm) for the standard XRP chassis.

| Step | Calculation | Result |
|---|---|---|
| Distance for a full 360° spin | π × 6.102 in | 19.17 in per wheel |
| Distance per degree | 19.17 ÷ 360 | 0.05325 in per degree |
| Distance for 180° | 0.05325 × 180 | **9.58 in** per wheel, about 1.3 wheel turns |

!!! note "Encoders measure the wheels, not the robot"
    If a wheel slips on a smooth floor, the encoders still count, so the robot turns less than
    the code thinks. The gyro measures the robot's actual rotation. Changing `TurnDegrees` to
    use it is one of the [exercises](exercises.md#turn-with-the-gyro).

## DriveTime and TurnTime

These two do the same jobs as `DriveDistance` and `TurnDegrees`, but stop after a **time** instead
of a distance. They don't use any sensors.

```java
public DriveTime(double velocity, double time, Drivetrain drive) {
  this.velocity = velocity;
  duration = time * 1000; // (1)!
  this.drive = drive;
  addRequirements(drive);
}

@Override
public void initialize() {
  startTime = System.currentTimeMillis(); // (2)!
  drive.arcadeDrive(0, 0);
}

@Override
public void execute() {
  drive.arcadeDrive(velocity, 0); // (3)!
}

@Override
public void end(boolean interrupted) {
  drive.arcadeDrive(0, 0);
}

@Override
public boolean isFinished() {
  return (System.currentTimeMillis() - startTime) >= duration; // (4)!
}
```

1. `time` is in **seconds**, but the clock counts **milliseconds**, so the constructor converts
   once.
2. Records the time this run started. It's in `initialize()`, not the constructor, so it's
   correct each time the command runs.
3. `TurnTime` is the same, except this line is `drive.arcadeDrive(0, rotationalVelocity)`.
4. Elapsed time = now − start time. The command finishes once that reaches the duration.

How far the robot gets depends on **how fast it happens to be going**. That changes with
battery charge, floor surface and the friction in each gearbox. Run `AutonomousTime` on fresh
batteries and then on tired ones and compare.

## Distance-based vs. time-based

| | `DriveDistance` / `TurnDegrees` | `DriveTime` / `TurnTime` |
|---|---|---|
| Stops when… | The encoders reach a distance | A timer runs out |
| Affected by battery level | Barely. A weak battery just takes longer to get there. | Yes. A weak battery travels less in the same time. |
| Affected by wheel slip | Yes | Yes |
| Needs sensors | Encoders | None |
| Good for | Repeatable moves | Quick tests, or mechanisms with no sensor |

## Check your understanding

??? question "What happens if you create `new DriveDistance(0.5, -10, drivetrain)` (negative inches)?"
    `isFinished()` compares a distance that's never negative with −10, so it's `true`
    straight away. The command ends on its first loop and the robot doesn't move. To drive
    backward, make the **velocity** negative instead.

??? question "Why does `DriveTime` record `startTime` in `initialize()` and not in the constructor?"
    The constructor runs once, at program startup. If the start time were recorded there, the
    second time you ran autonomous the "elapsed time" would already be huge, and the command
    would end immediately.

??? question "Why does `TurnDegrees` take `Math.abs()` of each wheel before averaging, when `DriveDistance` takes `Math.abs()` of the average?"
    When driving straight, both wheels move the same way, so averaging first is fine. When
    spinning, the wheels move in opposite directions and their signed average is about zero.
    You have to take the absolute value of each one first.

??? question "`ArcadeDrive.end()` is empty, but `DriveDistance.end()` stops the motors. Why the difference?"
    When `ArcadeDrive` is interrupted, the command taking over is about to set the motors
    itself. `DriveDistance` ends at the end of a move, and something has to stop the robot. If
    nothing else needs the drivetrain, `ArcadeDrive` takes over again on the next loop anyway.

!!! info "For facilitators"
    - Draw the lifecycle diagram on the board and trace `DriveDistance` through it with real
      numbers: reset to 0, drive at 0.5, check after each 20 ms, done at about 788 counts.
    - The most common bug in student-written commands is **forgetting `addRequirements()`**.
      The command then runs **at the same time as** `ArcadeDrive`, and the two fight over the
      motors. The usual symptom is a robot that stutters or barely moves.
    - The second most common bug is resetting sensors or recording times in the
      **constructor**. It works the first time and fails after that.
