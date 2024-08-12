If you want, you can turn your raspi into its own Wi-Fi access point. This way, your robot will carry its own Wi-Fi network, making sure you can always connect to it.

**NB:** if you have anything else to download to the raspi from the Internet, better do it now. After the following steps, the raspi will turn into its own Wi-Fi access point (with no Internet access).

1. Go to ``tools/setup`` in your local copy of the repository
2. Copy the Wi-Fi configuration script to your raspi: ``scp setup_wifi_ap.py pi@192.168.XXX.YYY:~``
3. Run the setup script on the raspi:

```console
pi@raspberrypi:~$ sudo ./setup_wifi_ap.py
```

where:

- ``XXX`` and ``YYY`` come from the previous step
- ``SSID`` will be the SSID for the robot's Wi-Fi network
- ``WIFIPASSWORD`` will be the password of the robot's Wi-Fi network
- ``COUNTRY`` should be your two-letter country code for Wi-Fi compliance (e.g. FR or UK)
- ``192.168.0`` will be the IPv4 prefix for the robot's Wi-Fi network interface
    - The IP address of the robot itself will be ``192.168.0.42``
- ``192.168.1`` will be the IPv4 prefix for the robot's wired network interface

The script will turn the raspi into its own Wi-Fi access point.

You may have to reboot the Pi after this step. An access point should be created with your specified SSID.
