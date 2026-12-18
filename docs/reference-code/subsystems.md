# Subsystems: Drivetrain and Arm

A **subsystem** is one piece of the robot's hardware, wrapped in a class. It **owns** that
hardware's motors and sensors, and gives the rest of the program simple methods such as
`arcadeDrive()` or `setAngle()`. Commands use those methods and never touch the hardware
directly.

Both subsystems in the example extend `SubsystemBase`, which registers them with the command
scheduler automatically.

## Drivetrain.java

### Constants: from motor turns to inches

```java
private static final double GEAR_RATIO =
    (30.0 / 14.0) * (28.0 / 16.0) * (36.0 / 9.0) * (26.0 / 8.0); // 48.75:1 (1)
private static final double COUNTS_PER_MOTOR_SHAFT_REV = 12.0; // (2)!
private static final double COUNTS_PER_REVOLUTION =
    COUNTS_PER_MOTOR_SHAFT_REV * GEAR_RATIO; // 585.0 (3)
private static final double WHEEL_DIAMETER_INCH = 2.3622; // 60 mm (4)
```

1. The gearbox has four pairs of gears. Multiplying their tooth ratios gives **48.75**: the
   motor shaft turns 48.75 times for each turn of the wheel. That's what makes a tiny fast
   motor strong enough to move the robot.
2. The encoder is on the **motor shaft**, before the gearbox. It gives 12 counts per motor
   turn.
3. 12 × 48.75 = **585 counts for one full turn of the wheel**.
4. The wheels are 60 mm across. The code works in **inches**, so every distance in this
   example is in inches.

`static final` means "one value, shared by the whole class, that never changes".
`UPPER_CASE` names are the convention for constants like these.

#### Worked example: how far is one count?

| Step | Calculation | Result |
|---|---|---|
| Wheel circumference | π × 2.3622 in | 7.421 in (188.5 mm) per wheel turn |
| Distance per count | 7.421 in ÷ 585 counts | **0.01269 in** (0.32 mm) per count |
| Counts in 10 inches | 10 ÷ 0.01269 | about **788 counts** |

So when `DriveDistance` drives 10 inches, it's really waiting for the encoders to count about
788 counts.

### The hardware

```java
private final XRPMotor leftMotor = new XRPMotor(0); // (1)!
private final XRPMotor rightMotor = new XRPMotor(1);

private final Encoder leftEncoder = new Encoder(4, 5); // (2)!
private final Encoder rightEncoder = new Encoder(6, 7);

private final DifferentialDrive diffDrive =
    new DifferentialDrive(leftMotor::setThrottle, rightMotor::setThrottle); // (3)!

private final XRPGyro gyro = new XRPGyro(); // (4)!
```

1. Channel 0 is the motor plugged into **Motor L**, and channel 1 is **Motor R**. If the
   robot spins in circles when you push forward, the motor cables are probably swapped (see
   [Troubleshooting](../troubleshooting.md#robot-drives-backwards-or-in-circles)).
2. Each encoder uses two signal channels, A and B. Comparing the two tells the encoder which
   way the wheel is turning. On the XRP these channels are fixed: 4/5 for the left wheel and
   6/7 for the right.
3. `DifferentialDrive` turns "speed and turn" into left and right motor outputs. It's given
   **method references** to each motor's `setThrottle`, so it can set the motors itself.
4. The gyro measures how far the robot has rotated. The drivetrain makes it available, but
   **nothing in the example uses it**. The turns rely on the encoders instead. Using the gyro
   is an [exercise](exercises.md#turn-with-the-gyro).

### The constructor

```java
public Drivetrain() {
  rightMotor.setInverted(true); // (1)!

  leftEncoder.setDistancePerPulse((Math.PI * WHEEL_DIAMETER_INCH) / COUNTS_PER_REVOLUTION); // (2)!
  rightEncoder.setDistancePerPulse((Math.PI * WHEEL_DIAMETER_INCH) / COUNTS_PER_REVOLUTION);
  resetEncoders();
}
```

1. The two motors face opposite directions, so the same signal spins them opposite ways.
   Inverting the right motor makes a positive throttle drive **both** wheels forward.
2. This is the "distance per count" from the table above. After this, `getDistance()` returns
   **inches**, not raw counts.

### Methods

| Method | What it does |
|---|---|
| `arcadeDrive(xaxisVelocity, zaxisRotate)` | Drives with a forward speed and a turn rate, each from −1 to 1. See below. |
| `resetEncoders()` | Sets both encoder distances back to 0. |
| `getLeftEncoderCount()` / `getRightEncoderCount()` | Raw encoder counts |
| `getLeftDistanceInch()` / `getRightDistanceInch()` | Distance each wheel has travelled, in inches, since the last reset |
| `getAverageDistanceInch()` | The average of the two. Positive when driving forward, negative when driving backward. |
| `getGyroAngleX()` / `Y()` / `Z()` | Rotation around each axis, in degrees. **Z** is the robot's heading. |
| `resetGyro()` | Sets all three gyro angles back to 0 |
| `periodic()` | Runs every 20 ms. Empty in the example, but a good place to send sensor values to the dashboard. |

### What arcadeDrive really does

`Drivetrain.arcadeDrive()` passes its inputs to WPILib's `DifferentialDrive.arcadeDrive()`,
which does three things to them:

1. **Deadband.** It ignores tiny inputs below 0.02, so a stick that's not quite centred doesn't
   make the robot creep.
2. **Squaring.** It squares each input but keeps its sign, so 0.5 becomes 0.25 and −0.5
   becomes −0.25. This gives finer control at low speeds while still allowing full speed.
3. **Mixing.** Left = speed − turn, right = speed + turn. If either one goes past 1, both are
   scaled down together.

Positive turn values turn the robot **counter-clockwise** (to the left).

| You pass `(speed, turn)` | After squaring | Left motor | Right motor | Robot |
|---|---|---|---|---|
| (1.0, 0) | (1.0, 0) | 1.0 | 1.0 | Full speed forward |
| (0.5, 0) | (0.25, 0) | 0.25 | 0.25 | **Quarter** speed forward |
| (−0.5, 0) | (−0.25, 0) | −0.25 | −0.25 | Quarter speed backward |
| (0, 0.5) | (0, 0.25) | −0.25 | 0.25 | Spins counter-clockwise on the spot |
| (0, −0.5) | (0, −0.25) | 0.25 | −0.25 | Spins clockwise on the spot |
| (0.5, 0.5) | (0.25, 0.25) | 0 | 0.25 | Turns left around the left wheel |

!!! tip "That's why autonomous looks slow"
    The autonomous commands pass a speed of 0.5. After squaring, the motors only get
    **25%**.

## Arm.java

```java
public class Arm extends SubsystemBase {
  private final XRPServo armServo;

  public Arm() {
    armServo = new XRPServo(4); // (1)!
  }

  @Override
  public void periodic() {}

  public void setAngle(double angleDeg) { // (2)!
    armServo.setAngle(angleDeg);
  }
}
```

1. Channel **4** is the port labelled **Servo 1** on the board. Channels 5, 6 and 7 are Servo 2
   to 4.
2. Moves the servo to an angle from **0 to 180** degrees. The servo has its own position
   sensor and motor inside it. Once you set an angle, it moves there and **holds** that
   position until you set a new one.

The arm is the simplest possible subsystem: one device and one method. It's still worth
making it a subsystem, so that two commands can't both move the arm at the same time.

!!! danger "Don't move the arm by hand while the robot is on"
    A powered servo fights back to hold its angle. Forcing it strips its gears.

## Check your understanding

??? question "The robot drives 10 inches. Roughly how many encoder counts is that, and how many turns of the wheel?"
    About **788 counts**, which is 10 ÷ 7.421 ≈ **1.35 wheel turns**.

??? question "Why does `getAverageDistanceInch()` come out close to zero when the robot spins on the spot?"
    The wheels turn in opposite directions, so one distance is positive and the other negative.
    They cancel out. That's why `TurnDegrees` uses the **absolute value** of each wheel's
    distance. See [Commands](commands.md#turndegrees).

??? question "What would happen if you removed `rightMotor.setInverted(true)`?"
    Pushing the stick forward would make the wheels turn in opposite directions, and the robot
    would spin on the spot instead of driving forward.

??? question "Why is the arm a subsystem when it's just one servo?"
    A subsystem guarantees that only one command uses it at a time. If two commands tried to
    move the arm, the newer one would interrupt the older one instead of both fighting over the
    servo.

!!! info "For facilitators"
    - The encoder maths is a good place for students who like numbers. Have them check
      the 788-count figure by printing `getLeftEncoderCount()` after a `DriveDistance`.
    - Many students assume `arcadeDrive(0.5, 0)` means half speed. Show the squaring table.
      It explains why the autonomous routines are slow and why the robot barely moves with the
      stick only slightly pushed.
    - If a robot drives backward when you push forward, or spins in circles, first suspect
      the hardware: motor cables in the wrong ports. Fix the wiring before changing
      `setInverted` in code.
