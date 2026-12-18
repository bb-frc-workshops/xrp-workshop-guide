# Exercises

These exercises start with "change a number" and build up to writing your own commands.
Each one has a hint and a solution. **Try it yourself before opening them.**

!!! tip "Before you start"
    - [Save your code with GitHub](../github.md) first, and **commit after each exercise
      that works**. If you break something, you can go back.
    - After each change, run **WPILib: Simulate Robot Code** again to test it.
    - If VS Code underlines a class name in red, hover over it and choose **Quick Fix… →
      Import**. Most errors in new files are a missing `import`.
    - Lift the wheels off the table (or have clear floor space) before you test a driving
      change.

| Level | Exercise | You'll practise |
|---|---|---|
| :material-numeric-1-circle: Warm-up | [Change the arm angles](#change-the-arm-angles) | Finding and changing values |
| :material-numeric-1-circle: Warm-up | [Use the controller port constant](#use-the-controller-port-constant) | Constants |
| :material-numeric-1-circle: Warm-up | [Drive the other way](#drive-the-other-way) | Signs and directions |
| :material-numeric-2-circle: Build on it | [Light the LED with the USER button](#light-the-led-with-the-user-button) | Triggers and `InstantCommand` |
| :material-numeric-2-circle: Build on it | [Add a slow-mode button](#add-a-slow-mode-button) | Lambdas |
| :material-numeric-2-circle: Build on it | [Show sensor values](#show-sensor-values) | `periodic()` and telemetry |
| :material-numeric-2-circle: Build on it | [Drive a square](#drive-a-square) | Command groups and the chooser |
| :material-numeric-2-circle: Build on it | [Wave the arm after driving](#wave-the-arm-after-driving) | Groups that use two subsystems |
| :material-numeric-3-circle: Challenge | [Turn with the gyro](#turn-with-the-gyro) | Writing a command |
| :material-numeric-3-circle: Challenge | [Stop before a wall](#stop-before-a-wall) | Adding a sensor to a subsystem |
| :material-numeric-3-circle: Challenge | [Follow a line](#follow-a-line) | Feedback control |

## :material-numeric-1-circle: Warm-up

### Change the arm angles

Make button 1 move the arm to **30°** and button 2 move it to **180°**.

??? tip "Hint"
    The angles are in `configureButtonBindings()` in `RobotContainer.java`.

??? success "Solution"
    ```java
    joystickAButton
        .onTrue(new InstantCommand(() -> arm.setAngle(30.0), arm))
        .onFalse(new InstantCommand(() -> arm.setAngle(0.0), arm));

    joystickBButton
        .onTrue(new InstantCommand(() -> arm.setAngle(180.0), arm))
        .onFalse(new InstantCommand(() -> arm.setAngle(0.0), arm));
    ```

    The servo only goes from 0 to 180. Check that the arm doesn't hit anything at 180° (see
    [Fit the servo arm](../system-check.md#fit-the-servo-arm)).

### Use the controller port constant

`Constants.java` defines `DRIVER_CONTROLLER_PORT`, but `RobotContainer` doesn't use it. Make it
use the constant.

??? tip "Hint"
    Find `new Joystick(0)`. `Constants` is in the same package as `RobotContainer`, so you
    don't need an import.

??? success "Solution"
    ```java
    private final Joystick controller =
        new Joystick(Constants.OperatorConstants.DRIVER_CONTROLLER_PORT);
    ```

    The robot behaves exactly the same. The difference is that the port number now has a name
    and lives in one place.

### Drive the other way

Make `AutonomousDistance` drive in the **opposite** direction (the way the robot goes when you
push the stick forward), but still turn around and come back.

??? tip "Hint"
    Only the `DriveDistance` lines need to change. Which part sets the direction: the
    speed or the distance? See [DriveDistance](commands.md#drivedistance).

??? success "Solution"
    ```java
    addCommands(
        new DriveDistance(0.5, 10, drivetrain),
        new TurnDegrees(-0.5, 180, drivetrain),
        new DriveDistance(0.5, 10, drivetrain),
        new TurnDegrees(0.5, 180, drivetrain));
    ```

    The **sign of the speed** sets the direction. If you had made the distance negative
    instead (`-10`), the command would finish immediately and the robot wouldn't drive.

## :material-numeric-2-circle: Build on it

### Light the LED with the USER button

Turn the board's LED **on** while the USER button is held, and **off** when it's released.
Keep the existing print messages.

??? tip "Hint"
    `XRPOnBoardIO` has a `setLed(boolean)` method. You can attach more than one binding to the
    same `Trigger`. The LED isn't a subsystem, so the command needs no requirement.

??? success "Solution"
    In `configureButtonBindings()`, after the existing `userButton` bindings:

    ```java
    userButton
        .onTrue(new InstantCommand(() -> onboardIO.setLed(true)).ignoringDisable(true))
        .onFalse(new InstantCommand(() -> onboardIO.setLed(false)).ignoringDisable(true));
    ```

    Without `.ignoringDisable(true)` the LED only works while the robot is **enabled**,
    because commands don't run when the robot is disabled. `PrintCommand` already runs when
    disabled, which is why the messages print in any mode.

### Add a slow-mode button

While **button 3** is held, drive at half the stick input for careful driving.

??? tip "Hint"
    Change the lambdas in `getArcadeDriveCommand()`. `controller.getRawButton(3)` returns
    `true` while button 3 is held. The `?:` operator picks between two values:
    `condition ? valueIfTrue : valueIfFalse`.

??? success "Solution"
    ```java
    public Command getArcadeDriveCommand() {
      return new ArcadeDrive(
          drivetrain,
          () -> -controller.getRawAxis(1) * (controller.getRawButton(3) ? 0.5 : 1.0),
          () -> -controller.getRawAxis(2) * (controller.getRawButton(3) ? 0.5 : 1.0));
    }
    ```

    This works because the lambda runs **every 20 ms**, so it checks the button each time.
    Remember that `arcadeDrive` squares its inputs: half the stick input gives **a quarter**
    of the motor output.

    The simulator's **Joysticks** window shows which button number lights up when you press a
    key or gamepad button.

### Show sensor values

Send the left and right wheel distances and the gyro heading to the dashboard, so you can watch
them change while you drive.

??? tip "Hint"
    Use the drivetrain's empty `periodic()` method, which runs every 20 ms. WPILib 2027's
    `Telemetry.log(name, value)` sends a value to the dashboard.

??? success "Solution"
    In `Drivetrain.java`, add `import org.wpilib.telemetry.Telemetry;` and change `periodic()`:

    ```java
    @Override
    public void periodic() {
      Telemetry.log("Left Distance (in)", getLeftDistanceInch());
      Telemetry.log("Right Distance (in)", getRightDistanceInch());
      Telemetry.log("Heading (deg)", getGyroAngleZ());
    }
    ```

    Look for the values in the simulator's **NetworkTables** window. Push the robot by hand
    and check that the distances increase going forward and the heading changes when it
    turns.

### Drive a square

Write a new autonomous routine, `AutonomousSquare`, that drives a square with **20-inch** sides.
Add it to the chooser.

??? tip "Hint"
    Copy `AutonomousDistance.java` to a new file in `commands/` and rename the class. A
    square is four lots of "drive a side, turn 90°", all turning the **same** way. You can
    call `addCommands` in a `for` loop. Add **one** line to `RobotContainer` to put it in the
    chooser.

??? success "Solution"
    `commands/AutonomousSquare.java`:

    ```java
    public class AutonomousSquare extends SequentialCommandGroup {
      public AutonomousSquare(Drivetrain drivetrain) {
        for (int i = 0; i < 4; i++) {
          addCommands(
              new DriveDistance(0.5, 20, drivetrain),
              new TurnDegrees(0.5, 90, drivetrain));
        }
      }
    }
    ```

    In `RobotContainer.configureButtonBindings()`:

    ```java
    chooser.add("Square", new AutonomousSquare(drivetrain));
    ```

    Watch how far from the starting corner the robot finishes. The error from each turn adds
    up over the four sides.

### Wave the arm after driving

Write a routine that drives forward 10 inches, raises the arm to 180°, waits half a second,
then lowers it.

??? tip "Hint"
    The routine needs the `Arm` as well as the `Drivetrain`, so pass both into its
    constructor. Use `InstantCommand` to move the arm, the same way `RobotContainer` does.
    `new WaitCommand(0.5)` waits half a second.

??? success "Solution"
    `commands/AutonomousWave.java`:

    ```java
    public class AutonomousWave extends SequentialCommandGroup {
      public AutonomousWave(Drivetrain drivetrain, Arm arm) {
        addCommands(
            new DriveDistance(0.5, 10, drivetrain),
            new InstantCommand(() -> arm.setAngle(180.0), arm),
            new WaitCommand(0.5),
            new InstantCommand(() -> arm.setAngle(0.0), arm));
      }
    }
    ```

    In `RobotContainer`:

    ```java
    chooser.add("Drive and wave", new AutonomousWave(drivetrain, arm));
    ```

    The group now requires **both** subsystems, so the arm buttons won't work while it runs.
    Pressing one would interrupt the whole routine.

## :material-numeric-3-circle: Challenge

### Turn with the gyro

`TurnDegrees` measures the turn with the wheel encoders, which are fooled by wheel slip. Write
`TurnDegreesGyro`, which measures the turn with the gyro instead. Use it in a copy of
`AutonomousDistance` and compare how accurately each version comes back to the start.

??? tip "Hint"
    Start from a copy of `TurnDegrees.java`. Reset the **gyro** instead of the encoders in
    `initialize()`, and finish when the size of `drive.getGyroAngleZ()` reaches the target.
    Use `Math.abs()` so it works whichever way the robot turns.

??? success "Solution"
    `commands/TurnDegreesGyro.java`:

    ```java
    public class TurnDegreesGyro extends Command {
      private final Drivetrain drive;
      private final double degrees;
      private final double velocity;

      public TurnDegreesGyro(double velocity, double degrees, Drivetrain drive) {
        this.velocity = velocity;
        this.degrees = degrees;
        this.drive = drive;
        addRequirements(drive);
      }

      @Override
      public void initialize() {
        drive.arcadeDrive(0, 0);
        drive.resetGyro();
      }

      @Override
      public void execute() {
        drive.arcadeDrive(0, velocity);
      }

      @Override
      public void end(boolean interrupted) {
        drive.arcadeDrive(0, 0);
      }

      @Override
      public boolean isFinished() {
        return Math.abs(drive.getGyroAngleZ()) >= degrees;
      }
    }
    ```

    The robot still overshoots slightly, because it keeps rotating after the motors stop. To
    compensate, try stopping a few degrees early (`>= degrees - 5`). Better still, slow
    down as you get close. That's the idea behind a **PID controller**, the next step after
    this.

### Stop before a wall

Write `DriveUntilWall`, which drives forward until the rangefinder sees something closer
than **0.2 m** (20 cm). You need the ultrasonic rangefinder fitted ([Optional sensors](../sensors.md)).

??? tip "Hint"
    Give `Drivetrain` an `XRPRangefinder` and a method that returns its reading.
    `XRPRangefinder.getDistance()` returns **metres**. The command is like `DriveDistance`,
    but `isFinished()` checks the range instead of the encoders.

??? success "Solution"
    In `Drivetrain.java`, add `import org.wpilib.xrp.XRPRangefinder;` and:

    ```java
    private final XRPRangefinder rangefinder = new XRPRangefinder();

    public double getRangeMeters() {
      return rangefinder.getDistance();
    }
    ```

    `commands/DriveUntilWall.java`:

    ```java
    public class DriveUntilWall extends Command {
      private final Drivetrain drive;
      private final double velocity;
      private final double stopMeters;

      public DriveUntilWall(double velocity, double stopMeters, Drivetrain drive) {
        this.velocity = velocity;
        this.stopMeters = stopMeters;
        this.drive = drive;
        addRequirements(drive);
      }

      @Override
      public void execute() {
        drive.arcadeDrive(velocity, 0);
      }

      @Override
      public void end(boolean interrupted) {
        drive.arcadeDrive(0, 0);
      }

      @Override
      public boolean isFinished() {
        return drive.getRangeMeters() < stopMeters;
      }
    }
    ```

    In `RobotContainer`:

    ```java
    chooser.add("Drive until wall", new DriveUntilWall(0.5, 0.2, drivetrain));
    ```

    If the robot doesn't move at all, show `getRangeMeters()` on the dashboard (see
    [Show sensor values](#show-sensor-values)). An unplugged rangefinder, or Trig and Echo
    swapped, gives a reading near 0, so the command finishes straight away.

### Follow a line

Write `FollowLine`, which follows a black line on a white surface using the two line sensors.
You need the line follower fitted and some black electrical tape on a light floor.

??? tip "Hint"
    `XRPReflectanceSensor` has `getLeftReflectanceValue()` and `getRightReflectanceValue()`.
    Each is about **0 over white** and about **1 over black**. If the **left** sensor sees more
    black than the right, the line is to the left, so turn left (a **positive** turn value).
    Turn by an amount **proportional** to the difference.

??? success "Solution"
    In `Drivetrain.java`, add `import org.wpilib.xrp.XRPReflectanceSensor;` and:

    ```java
    private final XRPReflectanceSensor reflectance = new XRPReflectanceSensor();

    public double getLeftReflectance() {
      return reflectance.getLeftReflectanceValue();
    }

    public double getRightReflectance() {
      return reflectance.getRightReflectanceValue();
    }
    ```

    `commands/FollowLine.java`:

    ```java
    public class FollowLine extends Command {
      private static final double SPEED = 0.6;
      private static final double TURN_GAIN = 1.5; // tune this

      private final Drivetrain drive;

      public FollowLine(Drivetrain drive) {
        this.drive = drive;
        addRequirements(drive);
      }

      @Override
      public void execute() {
        double error = drive.getLeftReflectance() - drive.getRightReflectance();
        drive.arcadeDrive(SPEED, error * TURN_GAIN);
      }

      @Override
      public void end(boolean interrupted) {
        drive.arcadeDrive(0, 0);
      }

      @Override
      public boolean isFinished() {
        return false; // runs until autonomous ends
      }
    }
    ```

    Add it to the chooser with `chooser.add("Follow line", new FollowLine(drivetrain));`.

    Tune `TURN_GAIN`. If the robot drifts off the line on curves, raise it. If it wobbles
    from side to side, lower it. If it turns **away** from the line, the sign is wrong: swap
    left and right in the `error` line. This is a **proportional controller**, the "P" in PID.

!!! info "For facilitators"
    - **Suggested paths.** For a short session, do the three warm-ups and
      [Drive a square](#drive-a-square). Groups that finish early can go on to the
      challenges. [Turn with the gyro](#turn-with-the-gyro) fits well after
      [Autonomous routines](autonomous.md), when students have just seen the turns go wrong.
    - **The usual errors**, in rough order of how often they come up:
        1. A missing `import`. Hovering and choosing Quick Fix sorts it out.
        2. A new routine that never shows up, because it wasn't added to the chooser.
        3. A new command without `addRequirements(drive)`, which fights `ArcadeDrive`. The
           robot stutters or barely moves.
        4. A negative distance passed to `DriveDistance`. The command ends immediately.
        5. The chooser still set to the old routine. Check it before clicking Autonomous.
    - The challenge solutions are one way to do it, not the only way. Encourage groups to
      compare their versions.
