## Solar Board Testing

For this test, you will need a computer with the Arduino IDE software installed and the setup used to test the sensors with the solderless breadboard.

Here are the parts you need:

* Fully built Solar Board
* Raspberry Pi Zero W with SD card programmed
* Micro USB Cable to power Pi Zero W
* Solar Panel with connector
* LED lamp

![IMG_0348](https://user-images.githubusercontent.com/25288070/230094137-f09a3330-6aef-4729-8767-182935ac48fd.jpg)

You will need the programmed Raspberry Pi Zero W powered via micro USB cable to a USB power plug or a computer.  If your Pi Zero hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).  You will need to SSH into your Pi Zero (or connect a HDMI monitor and keyboard) so that you can verify the operation of the solar panel sensors.

## Video

A video of this step.

## Testing Solar Board

In this step, you will look at the output of the Pi Zero to verify correct operation.

Now plug the Pi Zero W into the bottom of the Solar board and plug the micro USB cable into the Pi Zero W and into your computer or a power plug to power the board.

Log into your Pi Zero.

Type a `CubeSatSim/config -v`  return and look for this output showing the sensors.

    +X   (1 0x40) Voltage:  0.95V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.99V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  1.02V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: -0.30 mA
    -X   (2 0x41) Voltage:  0.95V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.95V  Current: -0.10 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.10 mA

You can then plug a Solar Panel into the +X connector on the Solar Board and type a `CubeSatSim/config -v`` again to see the voltage.

![IMG_0340](https://user-images.githubusercontent.com/25288070/230094463-6314f261-eee6-4a0e-8220-3589c74de9b9.jpg)

Do the same thing for a Solar Panel in the +Y connector on the Solar Board and see the voltage.

    Read INA219 voltage and current

    Querying INA219 voltage and current sensors

    +X   (1 0x40) Voltage:  0.95V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.99V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  1.02V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: -0.30 mA
    -X   (2 0x41) Voltage:  0.95V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.95V  Current: -0.10 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.10 mA

Just as before, plug a Solar Panel into each of the +Z, -X, -Y, and -Z connectors on the Solar Board and verify you see the voltage.

The Solar Board has now been tested and is ready for the Flat Sat Testing!

With a Solar Panel plugged into the +X connector under normal room lighting, you will see something like this when you enter a `v`:

    Read INA219 voltage and current
    Querying INA219 voltage and current sensors
    +X   (1 0x40) Voltage:  3.79V  Current: 0.40 mA
    +Y   (1 0x41) Voltage:  0.95V  Current: -0.50 mA
    +Bat (1 0x44) Voltage:  3.64V  Current: 0.00 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: 0.00 mA
    -X   (2 0x41) Voltage:  0.95V  Current: 0.30 mA
    -Y   (2 0x44) Voltage:  0.96V  Current: -0.20 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.40 mA

With a Solar Panel plugged into the +X connector under direct LED lamp illumination, you will see something like this when you input a `v`:

    Read INA219 voltage and current
    Querying INA219 voltage and current sensors
    +X   (1 0x40) Voltage:  6.12V  Current: 0.30 mA
    +Y   (1 0x41) Voltage:  0.97V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  6.00V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0.97V  Current: -0.20 mA
    -X   (2 0x41) Voltage:  0.97V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.98V  Current: 0.20 mA
    -Z   (2 0x45) Voltage:  0.97V  Current: -0.10 mA

Shutdown the Pi Zero by typing `sudo shutdown now`

If you get these results, the Solar Board is fully tested and ready for [Flat Sat Testing](V2-Flat-Sat-Testing)!


