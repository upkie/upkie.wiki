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