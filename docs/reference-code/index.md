# Inside the XRP Reference code

These pages walk through the **XRP Reference** example one file at a time. They cover what
each part does, why it's written that way, and what you can safely change. Read them after
you've [run the example](../reference-example.md), with the project open in VS Code beside
you.

!!! abstract "How these pages work"
    - Code blocks show the real example code. Click the :material-plus-circle: markers in the
      code for notes on individual lines.
    - Each page ends with **Check your understanding** questions. The answers are hidden until
      you open them.
    - The **For facilitators** boxes list common mix-ups and things worth demonstrating
      live.
    - [Exercises](exercises.md) has tasks from "change a number" up to "write a new
      command", each with a hidden solution.

!!! note "Which version of the code is this?"
    These pages follow the Java example from **WPILib 2027.0.0-alpha-8**. Newer WPILib
    2027 builds change a few names. If your project doesn't match, use this table:

    | These pages | Newer WPILib 2027 builds |
    |---|---|
    | `RobotContainer.java` holds the subsystems, button bindings and auto chooser | There's no `RobotContainer.java`. The same code is at the top of `Robot.java`. |
    | `autonomousInit()`, `teleopInit()`, `autonomousExit()` … | `autonomousStart()`, `teleopStart()`, `autonomousEnd()` … |
    | `Encoder` | `QuadratureEncoder` |

    The robot behaves exactly the same in both versions.

## The big picture

Your program runs **on your laptop**, inside the WPILib simulator. The simulator sends
motor and servo commands to the XRP over Bluetooth, and the XRP sends back its sensor
readings. As far as your code knows, the XRP is ordinary robot hardware.

WPILib calls your code in a loop that runs **every 20 ms** (50 times a second). The
example uses WPILib's **command-based** style, so most of the work in each loop is done by the
**command scheduler**:

```mermaid
flowchart LR
    A["Every 20 ms:<br/>Robot.robotPeriodic()"] --> B["CommandScheduler.run()"]
    B --> C["1. Each subsystem's<br/>periodic()"]
    C --> D["2. Check buttons and<br/>triggers, and start any<br/>commands they ask for"]
    D --> E["3. Run execute() on every<br/>running command, then end<br/>the ones that are finished"]
    E --> F["4. Start default commands<br/>for idle subsystems"]
```

The example only uses a few ideas, and the rest of these pages build on them:

| Term | Meaning | In this example |
|---|---|---|
| **Subsystem** | A piece of hardware, with methods to control it and read its sensors. | `Drivetrain`, `Arm` |
| **Command** | An action that uses one or more subsystems. It starts, runs every loop, and ends. | `DriveDistance`, `TurnDegrees` and others |
| **Requirement** | The subsystems a command uses. Only one command at a time can use a subsystem. | `addRequirements(drivetrain)` |
| **Default command** | The command a subsystem runs when no other command needs it. | `ArcadeDrive` on the drivetrain |
| **Trigger** | A condition, such as a button being pressed, that starts a command. | The USER button and joystick buttons 1 and 2 |
| **Command group** | Several commands combined into one, for example run in order. | `AutonomousDistance`, `AutonomousTime` |

## How the files fit together

```mermaid
flowchart TD
    R["Robot.java<br/><i>robot modes and the loop</i>"] --> RC["RobotContainer.java<br/><i>creates everything and wires it up</i>"]
    RC --> DT["subsystems/Drivetrain.java"]
    RC --> ARM["subsystems/Arm.java"]
    RC --> AD["commands/ArcadeDrive.java<br/><i>default command</i>"]
    RC --> CH{{"Auto chooser"}}
    CH --> AUD["commands/AutonomousDistance.java"]
    CH --> AUT["commands/AutonomousTime.java"]
    AUD --> DD["DriveDistance"]
    AUD --> TD["TurnDegrees"]
    AUT --> DTm["DriveTime"]
    AUT --> TT["TurnTime"]
```

Read the files in this order:

| Page | Files | What you'll learn |
|---|---|---|
| [Robot.java](robot.md) | `Robot.java`, `Constants.java`, `Main.java` | Robot modes, the 20 ms loop, and where autonomous starts and stops |
| [RobotContainer.java](robot-container.md) | `RobotContainer.java` | Button bindings, lambdas, the default command and the auto chooser |
| [Subsystems](subsystems.md) | `Drivetrain.java`, `Arm.java` | Motors, encoders, the gyro, the servo, and the encoder maths |
| [Commands](commands.md) | `ArcadeDrive`, `DriveDistance`, `TurnDegrees`, `DriveTime`, `TurnTime` | The command lifecycle and how each command decides it's finished |
| [Autonomous routines](autonomous.md) | `AutonomousDistance`, `AutonomousTime` | Command groups, and why the two routines end up in different places |
| [Build your own autonomous](build-an-autonomous.md) | A new routine of your own | Planning, writing, testing and tuning a routine step by step |
| [Exercises](exercises.md) | All of them | Changes to make, from easy to challenging |

## Where the hardware shows up in code

| Hardware | Class in code | Channel | Used in |
|---|---|---|---|
| Left motor | `XRPMotor` | 0 | `Drivetrain` |
| Right motor | `XRPMotor` | 1 | `Drivetrain` |
| Left wheel encoder | `Encoder` | DIO 4 and 5 | `Drivetrain` |
| Right wheel encoder | `Encoder` | DIO 6 and 7 | `Drivetrain` |
| Gyro (IMU) | `XRPGyro` | (built in) | `Drivetrain`, but nothing in the example reads it |
| Servo arm on **Servo 1** | `XRPServo` | 4 | `Arm` |
| USER button and LED | `XRPOnBoardIO` | (built in) | `RobotContainer` |
| Rangefinder | `XRPRangefinder` | (built in) | Not used. See [Exercises](exercises.md#stop-before-a-wall). |
| Line sensors | `XRPReflectanceSensor` | (built in) | Not used. See [Exercises](exercises.md#follow-a-line). |

!!! info "For facilitators"
    - Before the session, ask everyone to run the example on their robot. Reading code is
      much easier once you've seen what it does.
    - The [Robot.java](robot.md) and [RobotContainer.java](robot-container.md) pages are
      the core. If time is short, cover those two and then jump to
      [Exercises](exercises.md).
    - The two diagrams above make a good whiteboard sketch to start a code-reading
      session.
    - If a group has a newer WPILib build, the code is the same but sits in different files.
      The version table above maps one to the other.
