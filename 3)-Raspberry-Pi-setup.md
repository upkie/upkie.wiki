The prerequisites for this stage are:

- Internet connection on a Wireless LAN
- microSD card from the [[Bill of materials]]
- Raspberry Pi from the [[Bill of materials]]

## 3.1) Write the OS to the microSD card

- Go to `tools/raspios` in the repository and build the OS image file `raspios_upkie.img`:

```console
user@host:upkie$ cd tools/raspios
user@host:upkie/tools/raspios$ make
```

- Write the image to the microSD card using a tool of your liking, for instance `gnome-disks` on Ubuntu (or `dd` if you master it)

<sub>Ask questions about this step in [Software discussions](https://github.com/upkie/upkie/discussions/categories/software).</sub>

## 3.2) Connect to the local network

- Connect screen, keyboard and mouse to the Raspberry Pi and boot it. The default credentials are:
    - User: "pi"
    - Password: "raspberry"
- Connect it to your local network.
- In what follows, we will assume the robot's IP address is 192.168.0.42.

## 3.3) Convenience SSH configuration

You should now be able to log into to the robot by connecting to its Wi-Fi access point and running:

```console
$ ssh pi@192.168.0.42
```

For convenience, you can add the following to your `~/.ssh/config` file, replacing "upkie" with your preferred nickname:

```
Host upkie
Hostname 192.168.0.42
User pi
```

<sub>Ask questions about this step in [Software discussions](https://github.com/upkie/upkie/discussions/categories/software).</sub>

---

**Next: [[4) Electronics testing]]**
