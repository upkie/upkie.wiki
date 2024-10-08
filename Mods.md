Optional accessories and configurations for Upkie:

- [Additional Wi-Fi adapter](#additional-wi-fi-adapter)
- [RTC clock](#rtc-clock)
- [Wi-Fi access point](#wi-fi-access-point)

# Additional Wi-Fi adapter

To configure a secondary Wi-Fi access, e.g. using a USB dongle:

1. Configure the network you want to connect to in `/etc/wpa_supplicant/wpa_supplicant.conf`
2. Add the following lines to `/etc/dhcpcd.conf`

```
# USB wireless dongle
interface wlan1
hook wpa_supplicant
```

3. Run the following command:

```console
$ sudo wpa_supplicant -iwlan1 -D wext -c/etc/wpa_supplicant/wpa_supplicant.conf
```

For convenience, this last instruction is saved in the following script of the upkie repository:

```console
pi@raspberrypi:~$ ./tools/configure_wlan1
```

If you have configured the interface once, you can simply run that script later.

# RTC clock

Raspberry Pi don't have anyway to keep the datetime after power off, and usually rely on internet connection to set the datetime at each boot.
This mod proposes a solution to keep the datetime (even when powered on), without requiring any internet connection.
It is useful mostly for having meaningful logs with appropriate datetime stamps.

It relies on a **DS3231** chip/module, that need to be wired appropriately (i.e. powered and connected to I2C bus).
To configure the raspberry, do the following:

1. Enable the I2C bus:
```bash
sudo raspi-config
# Interfacing Options –> I2C –> enable
```

2. Edit configuration file `/boot/config.txt`:
```bash
sudo nano /boot/config.txt
# add the following line at the end of the file
dtoverlay=i2c-rtc,ds3231
```

3.  Edit `/lib/udev/hwclock-set`:
```bash
sudo nano /lib/udev/hwclock-set
```
and comment the 3 following lines:
```bash
# if [ -e /run/systemd/system ] ; then
# exit 0
# fi
```

4. Reboot
```bash
sudo reboot
```

5. Check the datetime on the raspberry (and set it eventually) :
```bash
date
# To set the datetime use
date -s 2023-05-17T17:46:02+02:00
# To read it from another linux machine use
date --iso=seconds
```

6. Write the time on the RTC clock
```bash
hwclock -w
# Check that the write worked by reading it
hwclock -r #Should display the correct datetime
```

7. Set the datetime automatically at boot
```bash
sudo nano /etc/rc.local
# Add the line
sudo hwclock -s
```

# Wi-Fi access point

If you want, you can turn your raspi into its own Wi-Fi access point. This way, your robot will carry its own Wi-Fi network, making sure you can always connect to it.

**NB:** if you have anything else to download to the raspi from the Internet, better do it now. After the following steps, the raspi will turn into its own Wi-Fi access point (with no Internet access).

1. Go to `tools/setup` in your local copy of the repository
2. Copy the Wi-Fi configuration script to your raspi: `scp setup_wifi_ap.py pi@192.168.XXX.YYY:~`
3. Run the setup script on the raspi:

```console
pi@raspberrypi:~$ sudo ./setup_wifi_ap.py
```

where:

- `XXX` and `YYY` come from the previous step
- `SSID` will be the SSID for the robot's Wi-Fi network
- `WIFIPASSWORD` will be the password of the robot's Wi-Fi network
- `COUNTRY` should be your two-letter country code for Wi-Fi compliance (e.g. FR or UK)
- `192.168.0` will be the IPv4 prefix for the robot's Wi-Fi network interface
    - The IP address of the robot itself will be `192.168.0.42`
- `192.168.1` will be the IPv4 prefix for the robot's wired network interface

The script will turn the raspi into its own Wi-Fi access point.

You may have to reboot the Pi after this step. An access point should be created with your specified SSID.