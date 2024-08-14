## Write the OS to the microSD card

- Install the [Raspberry Pi Imager](https://youtu.be/ntaXWS8Lk34) on your computer, for instance on Ubuntu: `sudo snap install rpi-imager`.
- Launch it, select the *64-bit* **Legacy** (Debian "bullseye") Raspberry Pi OS image and write it to the microSD card.

On Ubuntu 20.04, note that the imager seems to only work from GNOME (otherwise it fails to get root privileges).

<sub>Ask questions about this step in [Software discussions](https://github.com/upkie/upkie/discussions/categories/software).</sub>

## First boot of the Raspberry Pi

- Connect a keyboard and screen to the Raspberry Pi (hereafter "raspi" for short).
- Power it up and log in. By default the user would be `pi` and the password `raspberry`. We will assume these values in what follows.
- Set your own password with `passwd`.
- Run `sudo raspi-config`
- Go to "System Options", "Wireless LAN" and configure your Wi-Fi access.
    - Optionally, go to "System Options", "Hostname" and set a custom host name.
- Exit `raspi-config` and reboot to apply wireless settings.
- Update Debian packages: `sudo apt update && sudo apt upgrade -y && sudo apt install vim`

<sub>Ask questions about this step in [Software discussions](https://github.com/upkie/upkie/discussions/categories/software).</sub>

## SSH configuration

- Run `sudo raspi-config`
- Go to "Interface Options", "SSH" and enable the SSH server
- Exit `raspi-config`
- Run `ifconfig` and locate the IP address of the raspi under `wlan0`
- Let's say the address is 192.168.XXX.YYY: from your computer, run `ssh pi@192.168.XXX.YYY`
    - For convenience, now is a good time to upload your SSH public key.

<sub>Ask questions about this step in [Software discussions](https://github.com/upkie/upkie/discussions/categories/software).</sub>

## Install packages

Install the following Debian packages on the Raspberry Pi:

```console
pi@raspberrypi:~$ sudo apt-get install --yes python3-numpy python3-pip
pi@raspberrypi:~$ sudo pip install moteus-pi3hat
pi@raspberrypi:~$ sudo pip install upkie
```

## Install command-line tools

1. Go to the `tools/` directory in your local copy of the repository
2. Copy the following scripts to ``/usr/local/bin``:

```console
cp hard_rezero /usr/local/bin/hard_rezero
cp stop_servos /usr/local/bin/stop_servos
cp upkie_tool /usr/local/bin/upkie_tool
cp vcgenall /usr/local/bin/vcgenall
```

## Update the pi3hat spine

Run the update command from `upkie_tool` to download and install the latest version of the pi3hat spine:

```console
upkie_tool update
```

## Configure CPU isolation

Following step 1.4) from [[1) Getting started]], you should already have cloned the main `upkie` repository.

1. Go to the `tools/setup` directory in your local copy of the repository
2. Copy the following script to your raspi: `scp configure_cpu_isolation.py pi@192.168.XXX.YYY:~`
3. Run the script on the raspi:

```console
pi@raspberrypi:~$ python configure_cpu_isolation.py
```
