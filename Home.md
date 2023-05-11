Wiki with instructrions to build the [Upkie](https://hackaday.io/project/185729-upkie-wheeled-biped-robot) wheeled biped.

# 1) Order parts

Order parts listed in the [[Bill of materials]]. It is better to do this first as shipping will take some time.

# 2) 3D printing

3D printing project (3MF) files are provided for each part. They include all configuration details (speed, infill, layer height, etc.) required for printing. All parts were printed multiple times with a [Prusa i3 MK3S+](https://www.prusa3d.com/product/original-prusa-i3-mk3s-kit-3/).

Parts should be printed in PETG (which has better impact resistance than PLA) with a 0.2 mm layer height. Infill varies from 15% to 30%, but most of these values are guesstimates that don't come from observing parts breaking after robot falls. The only exception to this is the wheel hub, where there is an explicit infill modifier on the hex coupler connector.

## 2.1) Torso

Print all torso parts from [3d\_printing/torso](https://github.com/tasts-robots/build_upkie/tree/main/3d_printing/torso).

## 2.2) Legs

Print all leg parts from [3d\_printing/legs/hollow](https://github.com/tasts-robots/build_upkie/tree/main/3d_printing/legs/hollow). (Optionally, if you don't mind hanging cables and prefer a lower print time, you can print [wooden leg](https://github.com/tasts-robots/build_upkie/tree/main/3d_printing/legs/wooden) parts instead.)

# 3) Heat-set inserts

Check out [Threading 3D Printed Parts: How To Use Heat-Set Inserts](https://hackaday.com/2019/02/28/threading-3d-printed-parts-how-to-use-heat-set-inserts/) if it is your first time with heat-set inserts. Once you're ready, proceed to insert them into the following parts:

| Part               | Insert type (screw x OD x depth) | Number of inserts |
|--------------------|----------------------------------|-------------------|
| Battery stud left  | M3x5x4 | 1 |
| Battery stud right | M3x5x4 | 1 |
| Tibia | M3x5x4 | 4 |
| Femur | M3x5x4 | 4 |

# 3) Assembly

---

## 3.1) Torso

... [Comments on this step](...).

---

## 3.1.1) Head plate

- Mount the Raspberry Pi to the plate using the four M2 hex spacers. USB ports should be on the side of the “USB” printed text.
- Mount the pi3hat on top of the Pi using the four M2 screws that come with it.
- Mount the head to the left and right plates so that the USB side is to the robot's right (eyes are front, battery is back).

Pay extra care to the last point. If the head is mounted the opposite way, you will have (1) a hard time plugging in XT-30 power cables and (2) to update the IMU frame orientation in the robot's URDF, a.k.a., more trouble than necessary ;-)

- Optionally, 3D print the [handle](3d_printing/extras/handle_v1.3mf) and screw it to the head plate using four M3x8 screws (this can always be done at any later stage).

---

## 3.1.2) Buttocks plate

- Screw the power dist board to the buttocks plate using four M2 screws

---

## 3.1.3) Complete the torso

- Screw the left and right plates to the buttocks plate using M3x8 screws
- Screw the front plate to the left and right plates using M3x8 screws
- Screw the two stiffeners to the front plate using M3x8 screws
- (Leave out the internal covers for now)
- Screw the two internal covers using the ten M2.5 screws
- Plug the battery to the connector, it should make a satisfying click

---

## 3.2) Left leg

...

---

## 3.3) Right leg

...

---

## 3.4) Final assembly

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

---

# 4) Raspberry Pi setup

...

# 5) Power the robot up

...

# 6) Software setup

## 6.1) Raspberry Pi OS

- Install the [Raspberry Pi Imager](https://youtu.be/ntaXWS8Lk34) on your computer, for instance on Ubuntu: ``sudo snap install rpi-imager``.
- Launch it, select the *Raspberry Pi OS Lite (64-bit)* image and write it to the microSD card.

On Ubuntu 20.04, note that the imager seems to only work from GNOME (otherwise it fails to get root privileges).

---

## 6.2) First boot of the Raspberry Pi

- Connect a keyboard and screen to the Raspberry Pi (hereafter "raspi" for short).
- Power it up and log in. The default user is ``pi`` and the default password is ``raspberry``.
- Set your own password with ``passwd``.
- Run ``sudo raspi-config``
- Go to "System Options", "Wireless LAN" and configure your Wi-Fi access.
    - Optionally, go to "System Options", "Hostname" and set a custom host name.
- Exit ``raspi-config`` and reboot to apply wireless settings.
- Update Debian packages: ``sudo apt update && sudo apt upgrade -y && sudo apt install vim``

---

## 6.3) SSH configuration

- Run ``sudo raspi-config``
- Go to "Interface Options", "SSH" and enable the SSH server
- Exit ``raspi-config``
- Run ``ifconfig`` and locate the IP address of the raspi under ``wlan0``
- Let's say the address is 192.168.XXX.YYY: from your computer, run ``ssh pi@192.168.XXX.YYY``
    - For convenience, now is a good time to upload your SSH public key.

---

## 6.4) Setup script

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

---

# 7) Balancing test

...

# 8) Unleash the beast!

...
