Wiki with instructrions to build the [Upkie](https://hackaday.io/project/185729-upkie-wheeled-biped-robot) wheeled biped.

# 1) Order parts

Order parts listed in the [[Bill of materials]]. It is better to do this first as shipping will take some time.

# 2) 3D printing

3D printing project (3MF) files are provided for each part. They include all configuration details (speed, infill, layer height, etc.) required for printing. All parts were printed multiple times with a [Prusa i3 MK3S+](https://www.prusa3d.com/product/original-prusa-i3-mk3s-kit-3/).

Parts should be printed in PETG (which has better impact resistance than PLA) with a 0.2 mm layer height. Infill varies from 15% to 30%, but most of these values are guesstimates that don't come from observing parts breaking after robot falls. The only exception to this is the wheel hub, where there is an explicit infill modifier on the hex coupler connector.

| Part name                     | Infill |
|-------------------------------|--------|
| Back cover (bottom)           | 20% |
| Back cover (top)              | 20% |
| Back plate (bottom)           | 60% |
| Back plate (top)              | 60% |
| Battery shore plug (optional) | 40% |
| Battery stud (left)           | 30% |
| Battery stud (right)          | 30% |
| Bottom plate                  | 40% |
| Face plate                    | 60% |
| Head plate                    | 40%, cones 100% |
| Side plate                    | 60% |
| Stiffener (bottom)            | 20% |
| Stiffener (top)               | 20% |

---

## 2.1) Torso

Print all torso parts from [3d\_printing/torso](https://github.com/tasts-robots/build_upkie/tree/main/3d_printing/torso).

---

## 2.2) Legs

Print all leg parts from [3d\_printing/legs/hollow](https://github.com/tasts-robots/build_upkie/tree/main/3d_printing/legs/hollow). (Optionally, if you don't mind hanging cables and prefer a lower print time, you can print [wooden leg](https://github.com/tasts-robots/build_upkie/tree/main/3d_printing/legs/wooden) parts instead.)

---

## 2.3) Battery stud

1. Solder a red power cable to a battery spring
2. Solder a black power cable to another battery spring
3. Insert the red-cable battery spring inside the battery stud parts mating with the **positive** pole of the battery
4. Same with the black-cable spring inside the part that mates with the **negative** pole
5. Solder the red and black cable into the XT90-S connector
6. Insert two M3x5x4 heat-set inserts in the corresponding holes of each battery stud half
7. Use two M3x8 screws to assemble the two battery stud halves together

TODO: upload pictures.

---

## 2.4) Heat-set inserts

Check out [Threading 3D Printed Parts: How To Use Heat-Set Inserts](https://hackaday.com/2019/02/28/threading-3d-printed-parts-how-to-use-heat-set-inserts/) if it is your first time with heat-set inserts. Once you're ready, proceed to insert them into the following parts:

| Part               | Insert type (screw x OD x depth) | Number of inserts |
|--------------------|----------------------------------|-------------------|
| Battery stud left  | M3x5x4 | 1 |
| Battery stud right | M3x5x4 | 1 |
| Tibia | M3x5x4 | 4 |
| Femur | M3x5x4 | 4 |

---

## 2.5) Terminators

Terminators will go in the free JST PH connectors of each wheel servo. They ensure communications don't get jumbled (we need them because of our relatively long 40-cm comms cables).

1. Crimp both ends of a 120 Ohm resistor with JST PH crimps
2. Insert those ends into the ``CAN_H`` and ``CAN_H`` holes of a JST PH-3 connector (see [[Cables]])
3. Put heat shrink around the resistor and shrink it

# 3) Raspberry Pi setup

## 3.1) Raspberry Pi OS

- Install the [Raspberry Pi Imager](https://youtu.be/ntaXWS8Lk34) on your computer, for instance on Ubuntu: ``sudo snap install rpi-imager``.
- Launch it, select the *Raspberry Pi OS Lite (64-bit)* image and write it to the microSD card.

On Ubuntu 20.04, note that the imager seems to only work from GNOME (otherwise it fails to get root privileges).

---

## 3.2) First boot of the Raspberry Pi

- Connect a keyboard and screen to the Raspberry Pi (hereafter "raspi" for short).
- Power it up and log in. The default user is ``pi`` and the default password is ``raspberry``.
- Set your own password with ``passwd``.
- Run ``sudo raspi-config``
- Go to "System Options", "Wireless LAN" and configure your Wi-Fi access.
    - Optionally, go to "System Options", "Hostname" and set a custom host name.
- Exit ``raspi-config`` and reboot to apply wireless settings.
- Update Debian packages: ``sudo apt update && sudo apt upgrade -y && sudo apt install vim``

---

## 3.3) SSH configuration

- Run ``sudo raspi-config``
- Go to "Interface Options", "SSH" and enable the SSH server
- Exit ``raspi-config``
- Run ``ifconfig`` and locate the IP address of the raspi under ``wlan0``
- Let's say the address is 192.168.XXX.YYY: from your computer, run ``ssh pi@192.168.XXX.YYY``
    - For convenience, now is a good time to upload your SSH public key.

---

## 3.4) Setup script

**NB:** if you have anything else to download to the raspi from the Internet, do it now. After this step, it will turn into its own Wi-Fi access point (with no Internet access).

Go to ``build_upkie/system`` on your computer (not the raspi) and run the main setup script:

```
./setup.sh pi@192.168.XXX.YYY SSID WIFIPASSWORD COUNTRY 192.168.0 192.168.1
```

where:

- ``XXX`` and ``YYY`` come from the previous step
- ``SSID`` will be the SSID for the robot's Wi-Fi network
- ``WIFIPASSWORD`` will be the password of the robot's Wi-Fi network
- ``COUNTRY`` should be your two-letter country code for Wi-Fi compliance (e.g. FR or UK)
- ``192.168.0`` will be the IPv4 prefix for the robot's Wi-Fi network interface
- ``192.168.1`` will be the IPv4 prefix for the robot's wired network interface

The script will download and install software packages, configure CPU isolation and turn the raspi into its own Wi-Fi access point.

# 4) Electronics testing

## 4.1) Power up the power dist board

1. Connect the power switch to the power dist board
2. Connect the XT90-S connector from the battery stud to the power dist board
3. Insert the battery into the battery stud
4. Power up the system by flipping the switch

If everything went right, a red LED should turn on on the power dist board.

---

## 4.2) Power up the Raspberry Pi and pi3hat

1. Insert the pi3hat on top of the Raspberry Pi and screw it using the 4 nuts, screws and hex spaces distributed with the pi3hat
2. Power off the system (never connect or disconnect power cables when the system is powered)
3. Connect the pi3hat to the power dist board using a male-femal XT30 cable
4. Power on the power dist board

If everything went right, red LEDs should turn on on both the pi3hat and power dist board.

---

## 4.3) Configure each servo

Use ``tview`` and the [moteus dev kit setup](https://www.youtube.com/watch?v=HHCBohdrCH8) to configure the identifiers (``id.id``) of each servo. To configure one servo:

1. Connect it to your computer via USB
2. Go to the configuration tab
3. Set ``id.id`` to the desired value (this will write a ``conf set`` command in the console)
4. Execute the command ``conf write`` in the console to save changes

Configure your qdd100 and mj25208 actuators as follows:

| Type   | ``id.id`` | Joint        |
|--------|-----------|--------------|
| qdd100 | 1         | Left hip     |
| qdd100 | 2         | Left knee    |
| mj5208 | 3         | Left wheel   |
| qdd100 | 4         | Right hip    |
| qdd100 | 5         | Right knee   |
| mj5208 | 6         | Right wheel  |

---

## 4.4) Connect and test the left hip

1. Power off the system (never connect or disconnect power cables when the system is powered)
2. Connect the left hip servo to the power dist board (power) and JC1 connector on the pi3hat (comms)
3. Power on the system and log into the Raspberry Pi
4. Run ``sudo moteus_tool -t 1 -c``
5. Test the comms with a ``conf enumerate`` command ([documentation](https://github.com/mjbots/moteus/blob/main/docs/reference.md#conf-enumerate))
6. Test the servo with ``d stop`` and ``d pos`` commands ([tutorial](https://www.youtube.com/watch?v=HHCBohdrCH8), [documentation](https://github.com/mjbots/moteus/blob/main/docs/reference.md#d-stop))

---

## 4.5) Connect and test all servos

1. Power off the system (never connect or disconnect power cables when the system is powered)
2. Connect all servos by daisy chaining:
    - The left leg (servo IDs 1, 2, 3) goes to bus 1 (JC1 connector on the pi3hat)
    - The right leg (servo IDs 4, 5, 6) goes to bus 2 (JC2 connector on the pi3hat)
3. Remember to put terminators (120 Ohm resistors) in the free JST port of each wheel servo
4. Power on the system and log into the Raspberry Pi
5. Run ``sudo moteus_tool --pi3hat-cfg "1=1,2,3;2=4,5,6" -t X -c`` for each servo ID ``X``
6. Test the comms with a ``conf enumerate`` command ([documentation](https://github.com/mjbots/moteus/blob/main/docs/reference.md#conf-enumerate))
7. Test the servo with ``d stop`` and ``d pos`` commands ([tutorial](https://www.youtube.com/watch?v=HHCBohdrCH8), [documentation](https://github.com/mjbots/moteus/blob/main/docs/reference.md#d-stop))

# 5) Motion control software

## 5.1) Clone repository

On your machine, clone the ``upkie_locomotion`` repository:

```console
$ git clone https://github.com/tasts-robots/upkie_locomotion.git
$ cd upkie_locomotion
```

For the following steps we will

---

## 5.2) Install robot scripts

1. Copy robot scripts from this repository to the robot:

```console
$ scp -r tools/ pi@upkie:tools
```

2. Log into the robot and move utility scripts somewhere in the ``PATH`` of the ``root`` administrator:

```console
$ ssh pi@upkie
pi@upkie:~$ sudo mv tools/hard_rezero /usr/local/bin/
pi@upkie:~$ sudo mv tools/stop_servos /usr/local/bin/
pi@upkie:~$ sudo mv tools/upkie_tool /usr/local/bin/
```

---

## 5.3) Configure servo limits

Go to the tools directory on the robot and run the servo configuration script:

```console
pi@upkie:~$ cd tools
pi@upkie:tools$ ./configure_servos
```

Check that the output lines are only ``OK`` or ``AOK``.

---

## 5.4) Build test controller

In your local copie of ``upkie_locomotion``, build Raspberry Pi targets by:

```console
$ make build
```

Running this for the first time requires an Internet connection.

---

## 5.5) Upload and run the test controller

Connect to the robot's Wi-Fi network, then from ``upkie_locomotion`` run:

```console
$ make upload
```

Now SSH to the robot and start the pi3hat spine:

```console
pi@upkie:~$ cd upkie_locomotion
pi@upkie:upkie_locomotion$ make run_pi3hat_spine
```

Take the Raspberry Pi in your hand (only touching the sides of the board) and put it upside-down (as it will be when the assembled robot stands upright). In a separate shell on the robot, run the test controller:

```console
pi@upkie:upkie_locomotion$ make run_test_controller
```

Rotate the Raspberry Pi in your hands: the qdd100 servos should stay still while the two mj5208 servos turn in opposite directions.

# 6) Final assembly

## 6.1) Head plate

- Mount the Raspberry Pi to the plate using the four M2 hex spacers. USB ports should be on the side of the “USB” printed text.
- Mount the pi3hat on top of the Pi using the four M2 screws that come with it.
- Mount the head to the left and right plates so that the USB side is to the robot's right (eyes are front, battery is back).

Pay extra care to the last point. If the head is mounted the opposite way, you will have (1) a hard time plugging in XT-30 power cables and (2) to update the IMU frame orientation in the robot's URDF, a.k.a., more trouble than necessary ;-)

- Optionally, 3D print the [handle](3d_printing/extras/handle_v1.3mf) and screw it to the head plate using four M3x8 screws (this can always be done at any later stage).

---

## 6.2) Buttocks plate

- Screw the power dist board to the buttocks plate using four M2 screws

---

## 6.3) Torso assembly

- Screw the left and right plates to the buttocks plate using M3x8 screws
- Screw the front plate to the left and right plates using M3x8 screws
- Screw the two stiffeners to the front plate using M3x8 screws
- (Leave out the internal covers for now)
- Screw the two internal covers using the ten M2.5 screws
- Plug the battery to the connector, it should make a satisfying click

Also (TODO):

- Use four M2.5x6 screws to screw the power dist board to the bottom plate
- pi3hat to the raspi to the head plate

---

## 6.4) Leg assembly

...

---

## 6.5) Final assembly

Parts:

| Short name         | Quantity |
|--------------------|----------|
| torso              | 1        |
| left leg           | 1        |
| right leg          | 1        |
| comms cable, 20 cm | 2        |
| torso power cable  | 2        |

1. Connect the **right**-hip qdd100 CAN to the pi3hat **JC1** CAN using a comms cable
    - Add a label "JC1" to the comms cable
2. Connect the **left**-hip qdd100 CAN to the pi3hat **JC2** CAN using a comms cable
    - Add a label "JC2" to the comms cable
3. Connect the left qdd100 to the power dist board using a torso power cable
4. Connect the right qdd100 to the power dist board using a torso power cable

# 7) Unleash the beast!

...
