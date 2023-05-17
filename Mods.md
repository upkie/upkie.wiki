Optional accessories and tips for Upkie.

# Additional Wi-Fi adapter

To configure a secondary Wi-Fi access, e.g. using a USB dongle:

1. Configure the network you want to connect to in /etc/wpa_supplicant/wpa_supplicant.conf
2. Add the following lines to /etc/dhcpcd.conf

```
# USB wireless dongle
interface wlan1
hook wpa_supplicant
```

3. Run the following command:

```console
$ sudo wpa_supplicant -iwlan1 -D wext -c/etc/wpa_supplicant/wpa_supplicant.conf
```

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
