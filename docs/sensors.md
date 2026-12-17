# 3. Optional sensors

The XRP kit includes three add-ons. They're optional, but WPILib's XRP examples use all
of them:

| Add-on | Plugs into | WPILib class | WPILib channel |
|---|---|---|---|
| [Line follower](#line-follower-reflectance-sensor) | **Line** | `XRPReflectanceSensor` | Analog 0 (left), 1 (right) |
| [Ultrasonic rangefinder](#ultrasonic-rangefinder) | **Range** (Beta) / **DIST** (non-beta) | `XRPRangefinder` | Analog 2 |
| [Servo arm](#servo-arm) | **Servo 1** | `XRPServo` | 4 |

!!! danger "The firmware expects these exact ports"
    The WPILib firmware reads the line sensor **only** from the **Line** port and the
    rangefinder **only** from the **Range**/**DIST** port. If you swap them, both sensors
    read nonsense.

!!! tip "Pull connectors by the plastic shell"
    If you plug a sensor cable into the wrong port, pull it out by the plastic connector,
    not the wires. The crimped wires come out of the shell easily.

## Line follower (reflectance) sensor

The line follower has two infrared sensors that look down at the floor. Each reads
**0 V over white** and **5 V over black**. WPILib turns that into 0.0 (white) to 1.0 (black).

### Wire the sensor

Attach the cable to the sensor, matching the wire order in the photo. On the non-beta
kit the adapter wires are **red = 3.3 V, blue = S1, yellow = S2, black = GND**.

<div class="grid" markdown>

![Wire order on the reflectance sensor](https://xrpusersguide.readthedocs.io/en/latest/_images/reflectance_wiring.jpeg){ loading=lazy }

![Reflectance sensor with wires attached](https://xrpusersguide.readthedocs.io/en/latest/_images/reflectance_with_wires.jpeg){ loading=lazy }

</div>

### Mount it

1. Fit the rangefinder bracket to the front of the chassis first. It sits **above** the
   line sensor (see [Ultrasonic rangefinder](#ultrasonic-rangefinder)).
2. Push the **ball end** of the reflectance bracket into the slot in the front rail.
3. Seat the sensor in its bracket, facing down. Check the side view photo.

<div class="grid" markdown>

![Reflectance sensor on the chassis](https://xrpusersguide.readthedocs.io/en/latest/_images/reflectance_sensor_on_chassis.jpg){ loading=lazy }

![Reflectance sensor in its bracket](https://xrpusersguide.readthedocs.io/en/latest/_images/reflectance_in_bracket.jpg){ loading=lazy }

![Side view of the reflectance sensor in its bracket](https://xrpusersguide.readthedocs.io/en/latest/_images/reflectance_side_view.jpg){ loading=lazy }

</div>

### Connect it

Plug the cable into the port labelled **Line**. Leave a little slack in the cable.

<figure markdown="span">
  ![Line follower cable in the Line port](https://xrpusersguide.readthedocs.io/en/latest/_images/line_connector.jpeg){ loading=lazy width="420" }
</figure>

## Ultrasonic rangefinder

The rangefinder is an HC-SR04-style sonar ("the eyes"). It measures **2 cm to 4 m**.
Anything closer or farther than that reads as the maximum distance.

### Wire the sensor

The sensor has four pins. Match the wire colors exactly:

| Sensor pin | Wire color |
|---|---|
| **Vcc** | Red |
| **Trig** | Blue |
| **Echo** | Yellow |
| **Gnd** | Black |

!!! warning "Swapping Trig and Echo is the most common rangefinder mistake"
    If **Trig** and **Echo** are swapped, nothing breaks, but the sensor never returns a
    reading. Check them twice.

### Mount it

1. Snap the rangefinder bracket onto the front of the chassis, above the line sensor.
2. Push the sensor into the bracket with the two round transducers facing forward.

<div class="grid" markdown>

![Rangefinder bracket on the chassis](https://xrpusersguide.readthedocs.io/en/latest/_images/rangefinder_bracket_on_chassis.jpg){ loading=lazy }

![Rangefinder mounted on the bracket](https://xrpusersguide.readthedocs.io/en/latest/_images/rangefinder_on_chassis.jpeg){ loading=lazy }

</div>

### Connect it

Plug the cable into the rangefinder port. It's labelled **Range** on the Beta board and
**DIST** on the non-beta board. Leave a little slack in the cable.

<figure markdown="span">
  ![Rangefinder cable in the Range port](https://xrpusersguide.readthedocs.io/en/latest/_images/range_connector.jpeg){ loading=lazy width="420" }
  <figcaption>The rangefinder cable in the Range port (Beta board)</figcaption>
</figure>

## Servo arm

The servo drives the black arm on the back of the robot. It turns through about 180°.

!!! danger "Never move the arm by hand while the robot is on"
    When the robot is powered on, the servo actively holds its position. If you push, twist
    or bump the arm, the servo fights back, and its small plastic gears **will strip**. A
    stripped servo can't be fixed; it has to be replaced.

    - **Switch the robot off** (and unplug USB) before you touch the arm.
    - To move the arm while the robot is on, use code or the system check, not your hand.
    - Don't carry the robot by the arm.

### Mount the servo

1. Push the **ball end** of the servo bracket into the **upper** slot of the back rail.
2. Snap the bottom of the bracket over the bottom of the rail.
3. Snap the servo into the bracket.
4. Plug the servo cable into **Servo 1**, with the **black wire on GND**.

<div class="grid" markdown>

![Ball end of the servo bracket in the back rail](https://xrpusersguide.readthedocs.io/en/latest/_images/ball_end_of_servo.jpg){ loading=lazy }

![Servo bracket snapped over the rail](https://xrpusersguide.readthedocs.io/en/latest/_images/top_servo_bracket.jpg){ loading=lazy }

![Servo in its bracket](https://xrpusersguide.readthedocs.io/en/latest/_images/servo_on_bracket.jpg){ loading=lazy }

![Servo cable in the controller](https://xrpusersguide.readthedocs.io/en/latest/_images/servo_cable_installed.jpg){ loading=lazy }

</div>

!!! note "Servo 1, not Servo 2"
    Some SparkFun pages say to use Servo 2. Use **Servo 1**, because WPILib's XRP examples
    use `new XRPServo(4)`, which is Servo 1.

### Fit the arm

1. From the bag of white servo horns, pick the one with a shaft hole at one end and a short
   arm at the other.
2. Push the horn into the slot at the end of the black arm. Check that the mounting flange
   faces the way it does in the photo.
3. **Leave the arm off the servo for now.** You'll press it on during the
   [system check](system-check.md#fit-the-servo-arm), once you can move the servo to a known
   position.

<figure markdown="span">
  ![Servo horn installed in the arm](https://xrpusersguide.readthedocs.io/en/latest/_images/servo_horn_install.jpeg){ loading=lazy width="420" }
</figure>

??? question "Why wait to fit the arm?"
    The servo only turns about 180°. If you press the arm on at a random angle, it can end up
    pointing into the chassis at one end of its travel. Pressing it on after you set the servo
    to a known angle avoids that.

## Using the sensors in WPILib

The WPILib XRP templates already create these objects:

```java
XRPReflectanceSensor reflectance = new XRPReflectanceSensor();
double left = reflectance.getLeftReflectanceValue();   // 0.0 white .. 1.0 black

XRPRangefinder rangefinder = new XRPRangefinder();
double meters = rangefinder.getDistanceMeters();       // 0.02 .. 4.0

XRPServo arm = new XRPServo(4);                         // Servo 1
arm.setAngle(90);
```

See the WPILib [XRP hardware support](https://docs.wpilib.org/en/stable/docs/xrp-robot/hardware-support.html)
page for the full list.
