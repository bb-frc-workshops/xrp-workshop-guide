# RobotContainer.java

`RobotContainer` is where the robot is **put together**. It creates the subsystems, decides
which button starts which command, sets the drivetrain's default command and builds the
autonomous chooser. **When you want to change what the robot does, start here.**

## The fields: creating the hardware

```java
public class RobotContainer {
  private final Drivetrain drivetrain = new Drivetrain(); // (1)!
  private final XRPOnBoardIO onboardIO = new XRPOnBoardIO(); // (2)!
  private final Arm arm = new Arm();

  // Assumes a gamepad plugged into channel 0
  private final Joystick controller = new Joystick(0); // (3)!

  private final Selectable<Command> chooser = new Selectable<>(); // (4)!

  public RobotContainer() {
    configureButtonBindings();
  }
```

1. Each subsystem is created **exactly once**, here. Commands that need the drivetrain are
   passed this one object. Creating a second `Drivetrain` would try to claim the same motor
   channels twice, and the program would crash.
2. `XRPOnBoardIO` gives access to the **USER** button and the green LED on the board. It isn't
   a subsystem, because nothing needs to stop two commands from using it at once.
3. Port **0** is slot 0 of the simulator's **Joysticks** list, where you dragged
   **Keyboard 0** or your gamepad. The comment says "gamepad", but any joystick or the
   keyboard works.
4. `Selectable` is WPILib 2027's drop-down chooser. Earlier versions of WPILib call it
   `SendableChooser`. It holds a list of named commands and gives back the one the user
   picked.

## Button bindings

`configureButtonBindings()` connects **inputs** to **commands**. It runs once, at startup. It
doesn't check the buttons itself. Instead it gives the scheduler rules ("when this button is
pressed, run that command"), and the scheduler checks them every 20 ms.

```java
private void configureButtonBindings() {
  drivetrain.setDefaultCommand(getArcadeDriveCommand()); // (1)!

  Trigger userButton = new Trigger(onboardIO::getUserButtonPressed); // (2)!
  userButton
      .onTrue(new PrintCommand("USER Button Pressed")) // (3)!
      .onFalse(new PrintCommand("USER Button Released"));

  JoystickButton joystickAButton = new JoystickButton(controller, 1); // (4)!
  joystickAButton
      .onTrue(new InstantCommand(() -> arm.setAngle(45.0), arm)) // (5)!
      .onFalse(new InstantCommand(() -> arm.setAngle(0.0), arm));

  JoystickButton joystickBButton = new JoystickButton(controller, 2);
  joystickBButton
      .onTrue(new InstantCommand(() -> arm.setAngle(90.0), arm))
      .onFalse(new InstantCommand(() -> arm.setAngle(0.0), arm));

  chooser.addDefault("Auto Routine Distance", new AutonomousDistance(drivetrain)); // (6)!
  chooser.add("Auto Routine Time", new AutonomousTime(drivetrain));
  Tunables.publish("Auto Chooser", chooser); // (7)!
}
```

1. See [The default command](#the-default-command) below.
2. A `Trigger` turns any true/false condition into something that can start commands.
   `onboardIO::getUserButtonPressed` is a **method reference**: it hands over the method
   itself, so the trigger can call it every loop, not just once. See
   [Lambdas and method references](#lambdas-and-method-references).
3. `onTrue` runs a command once when the condition **changes** from false to true. It doesn't
   run it again while the button stays down. `onFalse` runs on the change back to false.
   `PrintCommand` prints to the VS Code terminal and finishes straight away.
4. `JoystickButton` is a ready-made `Trigger` for a numbered button. Button 1 is **Z** on
   Keyboard 0, and **A** on an Xbox controller.
5. `InstantCommand` runs one piece of code and finishes straight away. The last argument,
   `arm`, is the command's **requirement**. It means "this command uses the arm".
6. `addDefault` sets the choice that's selected when the program starts. Both routines are
   created **now**, at startup, and are reused every time autonomous runs.
7. Puts the chooser on the dashboard under the name **Auto Chooser**, so you can pick a routine
   in the simulator.

### How "hold to raise the arm" works

There's no command that says "hold the arm up while the button is held". The example builds
that behaviour from two bindings:

| Event | Binding that fires | Arm |
|---|---|---|
| Press button 1 | `onTrue` | Moves to 45° |
| Keep holding | (nothing. `onTrue` only fires on the change.) | Stays at 45°, because the servo holds its position |
| Release button 1 | `onFalse` | Moves back to 0° |

## The default command

```java
public Command getArcadeDriveCommand() {
  return new ArcadeDrive(
      drivetrain,
      () -> -controller.getRawAxis(1), // (1)!
      () -> -controller.getRawAxis(2)); // (2)!
}
```

1. Forward/back speed. **Axis 1** is the left stick's up/down (or **W**/**S** on
   Keyboard 0). Joysticks report pushing **up as negative**, so the minus sign makes "stick
   forward" mean "drive forward".
2. Turning. **Axis 2** is **E**/**R** on Keyboard 0. On an Xbox controller it's the left
   trigger, which only goes one way. The fix is in
   [Run the XRP Reference example](../reference-example.md#drive-in-teleop).

A subsystem's **default command** runs whenever no other command needs that subsystem. Here
it is `ArcadeDrive`, which never finishes. So:

- In teleop, nothing else uses the drivetrain, so you're always driving with the stick.
- In autonomous, the routine **requires** the drivetrain, so the scheduler stops `ArcadeDrive`.
  When the routine finishes or is cancelled, `ArcadeDrive` starts again automatically.

## The autonomous command

```java
public Command getAutonomousCommand() {
  return chooser.getSelected();
}
```

`Robot.autonomousInit()` calls this to find out which routine to run. It returns whichever
command is selected in the chooser at that moment.

## Lambdas and method references

The `->` and `::` syntax is the hardest part of this file for most people. Both are ways to
pass **code to run later** instead of a **value right now**.

```java
// A value: reads the stick ONCE, now. Always the same number.
double speed = -controller.getRawAxis(1);

// A lambda: a little function. Reads the stick EVERY time someone calls it.
Supplier<Double> speedSupplier = () -> -controller.getRawAxis(1);
speedSupplier.get(); // reads the stick now
speedSupplier.get(); // reads it again, and might give a different number
```

`ArcadeDrive` is created **once** at startup, but it needs a fresh joystick reading every
20 ms. That's why it takes lambdas (`Supplier<Double>`) and not plain numbers. Each time it
runs, it calls `.get()` to read the stick again.

| Syntax | Means | Example from this file |
|---|---|---|
| `() -> expression` | A function with no inputs that returns `expression` | `() -> -controller.getRawAxis(1)` |
| `() -> statement` | A function with no inputs that does `statement` | `() -> arm.setAngle(45.0)` |
| `object::method` | Shorthand for `() -> object.method()` | `onboardIO::getUserButtonPressed` |

## Check your understanding

??? question "What would happen if `getArcadeDriveCommand()` passed `-controller.getRawAxis(1)` (a number) instead of `() -> -controller.getRawAxis(1)` (a lambda)?"
    It wouldn't compile, because `ArcadeDrive` expects a `Supplier<Double>`. Suppose it did
    accept a number. The stick would be read **once**, at startup, when it's centred, and
    the robot would never move.

??? question "Why does the robot stop driving with the stick during autonomous, even if you push the stick?"
    The autonomous routine requires the drivetrain. Only one command can use a subsystem at
    a time, so the scheduler stops `ArcadeDrive` while the routine runs.

??? question "You hold button 1, then also press button 2. Where does the arm end up? What about when you release button 1?"
    Pressing button 2 moves the arm to 90°. Releasing button 1 fires its `onFalse`, which
    moves the arm to **0°**, even though you're still holding button 2. Each binding only
    reacts to its own button changing.

??? question "Why does the drive command use `controller.getRawAxis(1)` with a minus sign?"
    Joysticks report pushing the stick **away from you** (up) as a **negative** number. The
    drivetrain treats positive as forward, so the sign is flipped.

!!! info "For facilitators"
    - Lambdas are the biggest stumbling block. The "value vs. lambda" example above works
      well on a whiteboard. Ask: "When does this line run? When does the code *inside*
      the lambda run?"
    - Point out that `configureButtonBindings()` runs **once**. Students often expect it to
      run in a loop.
    - The question about holding button 1 then button 2 is a good live demo. It shows that
      bindings are independent and can fight over a subsystem.
    - If students add a command and it doesn't run, check that they actually bound it to a
      button or added it to the chooser. Creating a command object doesn't run it.
