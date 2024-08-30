The prerequisites for this stage are:

- ankles (2×) from [[2) 3D printing]]
- Cable sleeves + heatshrink wrap (6×) from the [[Bill of materials]]
- Comms cables (7×) from [[Cables]]
- femurs (2×) from [[2) 3D printing]]
- horns (4×) from [[2) 3D printing]]
- knees (2×) from [[2) 3D printing]]
- M3x8 screws (50×) from the [[Bill of materials]]
- M3x10 screws (12×) from the [[Bill of materials]]
- moteus developer kits (2×) configured in [[4) Electronics testing]]
- pi3hat tested in [[4) Electronics testing]]
- Power cables (6×) from [[Cables]]
- power dist board tested in [[4) Electronics testing]]
- qdd100's (4×) for knees and hips configured in [[4) Electronics testing]]
- Raspberry Pi (1×) configured in [[3) Raspberry Pi setup]] and tested in [[4) Electronics testing]]
- tibias (2×) from [[2) 3D printing]]
- wheel hex couplers (2×) from the [[Bill of materials]]
- wheel hubs (2×) from [[2) 3D printing]]
- wheels (2×) from the [[Bill of materials]]

## 6.1) Head plate

<a href="https://github.com/upkie/upkie/assets/1189580/029f02eb-0b77-4c1c-9b17-b7082dd91d74">
<img src="https://github.com/upkie/upkie/assets/1189580/029f02eb-0b77-4c1c-9b17-b7082dd91d74" height="150" align="right">
</a>

- Mount the Raspberry Pi to the plate using the four M2 hex spacers. USB ports should be on the side of the “USB” printed text.
- Mount the pi3hat on top of the Pi using the four M2 screws that come with it.
- Mount the head to the left and right plates so that the USB side is to the robot's right (eyes are front, battery is back).

Pay extra care to the last point. If the head is mounted the opposite way, you will have (1) a hard time plugging in XT-30 power cables and (2) to update the IMU frame orientation in the robot's URDF, a.k.a., more trouble than necessary ;-)

- Optionally, 3D print the [handle](https://github.com/upkie/parts/tree/8e539b825affe10ad872741564bdc1c19f4df965/add-ons/handle) and screw it to the head plate using four M3x8 screws (this can always be done at any later stage).

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.2) Buttocks plate

Screw the power dist board to the buttocks plate using four M2.5x6 screws.

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.3) Face plate

<a href="https://github.com/upkie/upkie/assets/1189580/66d5e5ed-08d2-4b8f-8266-8467a44423dd">
<img src="https://github.com/upkie/upkie/assets/1189580/66d5e5ed-08d2-4b8f-8266-8467a44423dd" height="200" align="right">
</a>

<a href="https://github.com/upkie/upkie/assets/1189580/23722a27-2e4d-49dd-96bd-ee97099a51be">
<img src="https://github.com/upkie/upkie/assets/1189580/23722a27-2e4d-49dd-96bd-ee97099a51be" height="200" align="right">
</a>

Screw the battery connector to the face plate using six M3x8 screws.

The face plate is symmetric, but once the battery connector is attached to it the resulting assembly is not symmetric any more. The "tip" of the battery connector should point to the left side of the robot, that is, the battery connector is slightly offset to the left of the face plate. We will come back to this when assembling all plates together in the following steps.

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.4) Assemble the face, buttocks and side plates

<a href="https://github.com/upkie/upkie/assets/1189580/d0b932ab-dee5-4bc3-a92d-86b92d10ae0b">
<img src="https://github.com/upkie/upkie/assets/1189580/d0b932ab-dee5-4bc3-a92d-86b92d10ae0b" height="150" align="right">
</a>

To assemble the torso, it is best to orient oneself with respect to the face plate. From there, the left/right and front/back sides of the robot will become clearer:

- Screw the face plate to the buttocks plate using M3x8 screws
- Make sure the XT90 side of the power dist board is to the left of the robot (see the figures from this step and from the face-plate step)
- Screw the left and right plates to the face and buttocks plates using M3x8 screws

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.5) Assemble the head plate

<a href="https://github.com/upkie/upkie/assets/1189580/929ac974-6ab1-4028-bc45-3ce6b2b76891">
<img src="https://github.com/upkie/upkie/assets/1189580/929ac974-6ab1-4028-bc45-3ce6b2b76891" height="150" align="right">
</a>

Now that we know which sides are left and right, we can 

- Screw the head plate to the face, left and right plates
- Make sure USB side of the head plate is to the left of the robot
- Make sure the XT30 side of the head plate is to the right of the robot

The orientation of the head plate is important for both hardware (cable lengths are fit to this orientation, too short for the other one) and software (the IMU is attached to the head plate).

- Screw the two stiffeners to the front plate using M3x8 screws
- (Leave out the internal covers for now)
- Screw the two internal covers using the ten M2.5 screws
- Plug the battery to the connector, it should make a satisfying click

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.6) Assemble the ankles

Follow these steps for each ankle:

1. Remove the [moteus r4 devkit bracket](https://mjbots.com/products/moteus-devkit-bracket) (holding both the mj5208 and its moteus board) from its 3D-printed black devkit frame using an Allen screwdriver.
    - Do not disassemble the mj5208 or the moteus from the bracket.
2. Screw the mj5208 motor to the wheel hub
    - On the motor, need to use the 3 "external" screws (triangle-patttern) and not the 2 "internal" screw holes opposite the center
    - Use M3x8 screws
3. Screw the "ankle" 3D printed part to the devkit bracket
    - PCB should fit inside
4. Insert the hub side of the wheel hex coupler on the top cylinder of the wheel hub
    - May need to go through the plastic a bit to carve the thread
    - If too much plastic inside the hole (3D printed) then need to use a smaller screwdriver to remove any blocking plastic
    - Afterwards, use the screw to carve the thread, may need to put some force
    - May need to unscrew/screw again to be sure the motor and the wheel hub are the closest possible (smallest gap possible, same for each screw so that motor and wheel hub are aligned)
5. Insert the pin in the tiny hole to lock these two parts together
6. Insert the wheel hub inside the wheel
    - This part is tricky: carefully align the hexagonal shape of the coupler matches the hexagonal hole inside the wheel rims
    - If both are aligned, it clicks and the wheel hub is entirely inside the tyre
    - Otherwise the hub will protrude a bit on the other side: it this happens, remove the wheel hub by pushing gently (or carefully hammering) from the other side
7. Use the 17 mm hex wrench to screw the last bit of the wheel hex coupler, locking the wheel to the wheel hub

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.7) Leg assembly

1. Insert comms and power cables inside a cable sleeve (2 times)
    - Snake motion seems easier/more satisfying :-)
    - Cut about 3-4 cm of heatshrink wrap (2 times per cable set), put them at the end of the cable, maybe a few centimeters before the connectors and heat them
    - Be careful not to heat the cable sleeve (it may melt)
    - Put some removeable tape on one end of each cable set
2. Screw the tibia to the ankle
3. Insert the cables inside the tibia/femur
    - Use the hole in the middle to insert
    - Use some removeable tape to bind the connectors and the heatshrinked wrap, make a pointed "nose" to help insert the cables
4. Connect the tibia's connectors to the motor of the wheel
5. Screw the qdd100 hip motor to the main body
6. Attach the qdd100 hip motor to its corresponding horn (T-shaped part)
    - Use three M3x10 screws
    - Insert the femur with its cable inside the T part
    - Connect the connectors to the motor (let some slack so that the motor can turn)
7. Attach the qdd100 knee motor to its corresponding horn
    - Aim for the three smaller holes on the motor (not the three bigger ones)
    - Use three M3x10 screws
8. Attach the (larger, rounded) knee stator to the other side of the motor
9. Insert the tibia inside the knee stator
    - Use M3x8 screws to attach the two parts
    - Connect cables (data, then power) to the motor

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.8) Final assembly

1. Connect the **left**-hip qdd100 CAN to the pi3hat **JC1** CAN using a comms cable
    - Add a label "JC1" to the comms cable
2. Connect the **right**-hip qdd100 CAN to the pi3hat **JC3** CAN using a comms cable
    - Add a label "JC3" to the comms cable
3. Connect the left qdd100 to the power dist board using a torso power cable
4. Connect the right qdd100 to the power dist board using a torso power cable

<sub>Ask questions about this step in [Hardware discussions](https://github.com/upkie/upkie/discussions/categories/hardware).</sub>

## 6.9) Zero the servos

In this step, we run the "hard" calibration routine which sets the absolute zero position for all actuators. For Upkie, the zero configuration corresponds to having both legs straight:

1. Put the robot base as vertical as possible
2. Wiggle both legs to make them as vertical as possible (hips and knees have some friction)
3. Log into the Raspberry Pi: `ssh upkie`
4. Run the rezero script:

```console
pi@upkie:~$ cd upkie/tools
pi@upkie:upkie$ sudo ./hard_rezero
```

Once "hard" zeroing has been performed, we don't need to run it every time the robot is powered up. Rather, we will run a "soft" rezero via `sudo upkie_tool rezero`. The soft variant only requires the robot to be vaguely upright (precisely: hip and knee joints within 60 degrees of the true zero). This is because qdd100 actuators have a motor-side encoder behind behind 6x planetary gears.

<sub>Ask questions about this step in [Software discussions](https://github.com/upkie/upkie/discussions/categories/software).</sub>

# 6.10) Unleash the beast!

Your Upkie is ready! Run the PID balancer to make sure everything is working fine.

1. In the `upkie` repository on your machine, run `make upload`
2. Log into the Raspberry Pi: `ssh upkie`
3. Run a "soft" rezero:

```console
pi@upkie:~$ cd upkie
pi@upkie:upkie$ sudo ./tools/upkie_tool rezero
```

4. Run the pi3hat spine:

```console
pi@upkie:upkie$ make run_pi3hat_spine
```

5. In a separate terminal (or in a `screen`), run the PID balancer:

```console
pi@upkie:upkie$ make run_pid_balancer
```

If everything is working well, the robot wheels should accelerate forward when the you make it lean forward (in the air). Check that they seem to spin in the right direction. If so, put the robot on the ground. Check that it balances alright. Release its handle and let it balance in place.

---

If everything went well, :tada:!
