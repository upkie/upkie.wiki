## 3.1) Write OS image to the microSD card

- Install the [Raspberry Pi Imager](https://youtu.be/ntaXWS8Lk34) on your computer, for instance on Ubuntu: ``sudo snap install rpi-imager``.
- Launch it, select the *Raspberry Pi OS Lite (64-bit)* image and write it to the microSD card.

On Ubuntu 20.04, note that the imager seems to only work from GNOME (otherwise it fails to get root privileges).

<sub>Ask questions about this step in [Raspberry Pi setup discussions](https://github.com/tasts-robots/upkie/discussions/categories/raspberry-pi-setup).</sub>

## 3.2) First boot of the Raspberry Pi

- Connect a keyboard and screen to the Raspberry Pi (hereafter "raspi" for short).
- Power it up and log in. The default user is ``pi`` and the default password is ``raspberry``.
- Set your own password with ``passwd``.
- Run ``sudo raspi-config``
- Go to "System Options", "Wireless LAN" and configure your Wi-Fi access.
    - Optionally, go to "System Options", "Hostname" and set a custom host name.
- Exit ``raspi-config`` and reboot to apply wireless settings.
- Update Debian packages: ``sudo apt update && sudo apt upgrade -y && sudo apt install vim``

<sub>Ask questions about this step in [Raspberry Pi setup discussions](https://github.com/tasts-robots/upkie/discussions/categories/raspberry-pi-setup).</sub>

## 3.3) SSH configuration

- Run ``sudo raspi-config``
- Go to "Interface Options", "SSH" and enable the SSH server
- Exit ``raspi-config``
- Run ``ifconfig`` and locate the IP address of the raspi under ``wlan0``
- Let's say the address is 192.168.XXX.YYY: from your computer, run ``ssh pi@192.168.XXX.YYY``
    - For convenience, now is a good time to upload your SSH public key.

<sub>Ask questions about this step in [Raspberry Pi setup discussions](https://github.com/tasts-robots/upkie/discussions/categories/raspberry-pi-setup).</sub>

## 3.4) Setup script

**NB:** if you have anything else to download to the raspi from the Internet, do it now. After this step, it will turn into its own Wi-Fi access point (with no Internet access).

Recalling step 1.4) from [[1) Getting started]], you should already have cloned the main ``upkie`` repository. Go to ``tools/setup`` in your local copy of this repository (not on the raspi) and run the main setup script:

```console
you@host:~$ cd upkie/tools/setup
you@host:~/upkie/tools/setup$ ./setup.sh pi@192.168.XXX.YYY SSID WIFIPASSWORD COUNTRY 192.168.0 192.168.1
```

where:

- ``XXX`` and ``YYY`` come from the previous step
- ``SSID`` will be the SSID for the robot's Wi-Fi network
- ``WIFIPASSWORD`` will be the password of the robot's Wi-Fi network
- ``COUNTRY`` should be your two-letter country code for Wi-Fi compliance (e.g. FR or UK)
- ``192.168.0`` will be the IPv4 prefix for the robot's Wi-Fi network interface
    - The IP address of the robot itself will be ``192.168.0.42``
- ``192.168.1`` will be the IPv4 prefix for the robot's wired network interface

The script will download and install software packages, configure CPU isolation and turn the raspi into its own Wi-Fi access point.

<sub>Ask questions about this step in [Raspberry Pi setup discussions](https://github.com/tasts-robots/upkie/discussions/categories/raspberry-pi-setup).</sub>

## 3.5) Convenience SSH configuration

You should now be able to log into to the robot by connecting to its Wi-Fi access point and running:

```
ssh pi@192.168.0.42
```

For convenience, you can add the following to your ``~/.ssh/config`` file, replacing "upkie" with your preferred nickname:

```
Host upkie
Hostname 192.168.0.42
User pi
```

<sub>Ask questions about this step in [Raspberry Pi setup discussions](https://github.com/tasts-robots/upkie/discussions/categories/raspberry-pi-setup).</sub>
