## 5.1) Clone the motion control repository

On your machine, clone the ``upkie_locomotion`` repository:

```console
$ git clone https://github.com/tasts-robots/upkie_locomotion.git
$ cd upkie_locomotion
```

For the following steps we will run things from this directory.

<sub>Ask questions about this step in [`upkie_locomotion` discussions](https://github.com/tasts-robots/upkie_locomotion/discussions).</sub>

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

<sub>Ask questions about this step in [`upkie_locomotion` discussions](https://github.com/tasts-robots/upkie_locomotion/discussions).</sub>

## 5.3) Configure servo limits

Go to the tools directory on the robot and run the servo configuration script:

```console
pi@upkie:~$ cd tools
pi@upkie:tools$ ./configure_servos
```

Check that the output lines are only ``OK`` or ``AOK``.

<sub>Ask questions about this step in [`upkie_locomotion` discussions](https://github.com/tasts-robots/upkie_locomotion/discussions).</sub>

## 5.4) Build test controller

In your local copie of ``upkie_locomotion``, build Raspberry Pi targets by:

```console
$ make build
```

Running this for the first time requires an Internet connection.

<sub>Ask questions about this step in [`upkie_locomotion` discussions](https://github.com/tasts-robots/upkie_locomotion/discussions).</sub>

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

<sub>Ask questions about this step in [`upkie_locomotion` discussions](https://github.com/tasts-robots/upkie_locomotion/discussions).</sub>