# 2. Build the robot

This page covers the core robot: the chassis, controller, battery pack, casters, wheels and
drive motors. The line follower, rangefinder and servo arm are on the
[next page](sensors.md).

It takes about 15 minutes and needs no tools.

!!! tip "Watch the video"
    SparkFun's assembly video shows every step below:
    [Beta kit](https://www.youtube.com/watch?v=JQyKhzlMSms) ·
    [non-beta kit](https://www.youtube.com/watch?v=vpV9_qn0hYs).
    Ignore the part at the end about XRPCode and the built-in test; you'll use the WPILib
    firmware and the [system check](system-check.md) instead.

!!! note "About the photos"
    Most photos here come from the official XRP User's Guide and show the **Beta** board.
    The steps are the same for the non-beta board. Where the two differ, the step says so.

## Check the kit

Lay out the parts and check you have:

- [ ] Chassis (one piece) and battery cover
- [ ] XRP control board
- [ ] 2 × drive motors with encoders, and 2 × motor cables
- [ ] 2 × wheels and 2 × O-rings (the tires)
- [ ] 2 × white nylon caster balls
- [ ] Battery holder (4 × AA) with a barrel plug
- [ ] Line follower (reflectance) sensor, its bracket and cable
- [ ] Ultrasonic rangefinder, its bracket and cable
- [ ] Servo, servo bracket, black arm and a bag of white servo horns

<figure markdown="span">
  ![Robot chassis](https://xrpusersguide.readthedocs.io/en/latest/_images/chassis.jpeg){ loading=lazy width="420" }
  <figcaption>The one-piece chassis. Photo: XRP User's Guide (WPI)</figcaption>
</figure>

## Step 1: Install the controller board

1. Peel off any tape covering the sensor connectors on the board.
2. Turn the board so the **barrel jack (battery connector) faces the back** of the robot.
3. Push the top corners of the board into the corner pockets.
4. Push the board **down and forward** until it snaps under the clips.

<div class="grid" markdown>

![Push the top corners of the controller into the pockets](https://xrpusersguide.readthedocs.io/en/latest/_images/inserting_controller_1.jpeg){ loading=lazy }

![Push the controller down and forward into the clips](https://xrpusersguide.readthedocs.io/en/latest/_images/inserting_controller_2.jpeg){ loading=lazy }

</div>

## Step 2: Install the battery pack

1. **First**, feed the battery cable through the hole in the chassis.
2. Press the pack against the retaining fingers, then push it down into place.
3. Line up the 2 tabs on the battery cover with the 2 slots and snap the cover on.

Don't plug the battery cable into the board yet.

<div class="grid" markdown>

![Battery cable fed through the hole](https://xrpusersguide.readthedocs.io/en/latest/_images/battery_pack_cable.jpeg){ loading=lazy }

![Battery pack inserted](https://xrpusersguide.readthedocs.io/en/latest/_images/battery_pack_inserted.jpeg){ loading=lazy }

![Battery cover tabs going into slots](https://xrpusersguide.readthedocs.io/en/latest/_images/battery_cover_pegs.jpeg){ loading=lazy }

</div>

## Step 3: Press in the casters

Press the two white nylon balls into the holes at the front of the chassis. They should
spin freely when you're done.

<figure markdown="span">
  ![Nylon casters inserted into the chassis](https://xrpusersguide.readthedocs.io/en/latest/_images/installing_casters.jpg){ loading=lazy width="420" }
</figure>

## Step 4: Put the wheels on the motors

1. Line up the **flat sides** of the motor shaft with the flats in the wheel hub. The raised
   part of the hub faces the motor.
2. Push the wheel on firmly.
3. Stretch an O-ring into the groove around each wheel.

<div class="grid" markdown>

![Motor shaft flats and wheel hub](https://xrpusersguide.readthedocs.io/en/latest/_images/wheel_and_motor.jpeg){ loading=lazy }

![Wheels mounted on motors](https://xrpusersguide.readthedocs.io/en/latest/_images/wheel_mounted.jpeg){ loading=lazy }

![O-ring tires on the wheels](https://xrpusersguide.readthedocs.io/en/latest/_images/tires_on_wheels.jpeg){ loading=lazy }

</div>

## Step 5: Connect the motor cables to the motors

Plug the **wider** connector of each motor cable into its motor. The connector is keyed
by offset pins, so it only fits one way. Don't force it.

<figure markdown="span">
  ![Cables plugged into the motors](https://xrpusersguide.readthedocs.io/en/latest/_images/cables_on_motors.jpeg){ loading=lazy width="420" }
</figure>

## Step 6: Mount the motors

1. Feed the motor cable up through the opening in the chassis.
2. Put the **cable end** of the motor in first.
3. Snap the wheel end down into place.

<div class="grid" markdown>

![Motor inserted cable end first](https://xrpusersguide.readthedocs.io/en/latest/_images/motor_half_installed.jpg){ loading=lazy }

![Motor fully seated](https://xrpusersguide.readthedocs.io/en/latest/_images/motor_fully_installed.jpg){ loading=lazy }

</div>

## Step 7: Plug the motors into the board

!!! danger "The most common build mistake"
    Plugging the motors into the wrong ports is the most common XRP build mistake. "Left"
    and "right" are as seen **from behind the robot, looking forward**. The casters are at
    the front.

- **Left** motor → **Motor L**
- **Right** motor → **Motor R**

<div class="grid" markdown>

![Left motor cable in Motor L](https://xrpusersguide.readthedocs.io/en/latest/_images/left_motor_cable.jpeg){ loading=lazy }

![Right motor cable in Motor R](https://xrpusersguide.readthedocs.io/en/latest/_images/right_motor_cable.jpeg){ loading=lazy }

</div>

## Step 8: Batteries in, quick power test

1. Put 4 AA batteries in the holder.
2. Plug the battery cable into the barrel jack on the board.
3. Flip the power switch on. A red power LED should light up.
4. Switch it off again.

<figure markdown="span">
  ![XRP power switch](https://docs.wpilib.org/en/stable/_images/xrp-power-switch.png){ loading=lazy width="420" }
  <figcaption>The power switch. Image: WPILib documentation, CC BY 4.0</figcaption>
</figure>

!!! danger "Hands off the servo arm when the robot is on"
    Once the servo is fitted ([next page](sensors.md#servo-arm)), **never move the arm by hand
    while the robot is on**. It strips the servo's gears.

!!! warning "USB keeps the board on"
    When USB is plugged in, the board stays powered even with the switch **off**. The
    motors still need the batteries.

The core robot is now built. Next: [add the sensors and servo arm](sensors.md), or skip
ahead to [install the firmware](firmware.md) if your workshop isn't using them.
