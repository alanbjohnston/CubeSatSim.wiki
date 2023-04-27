## Flat Sat Testing

Once the three boards are complete and tested, you are ready to do Flat Sat testing.  The three boards are shown here:

![221390480-304f6e49-53f8-4d0c-b4dd-313e3c7018d5](https://user-images.githubusercontent.com/25288070/229123841-42296810-32de-4da8-abb8-1918ccfc0387.jpeg)

You will need:

* Processor Board with Sensors and Cameras and antenna fully assembled and tested
* Solar Board fully assembled and tested
* Battery Board fully assembled and tested
* Remove Before Flight plug with RBF tag
* Two 2x20 pin M-F ribbon cables
* micro USB cable to your computer running Arduino IDE software
* USB-C charger
* A solar panel with connector soldered on
* LED lamp
* Ground Station with FoxTelem and SSTV software

![IMG_0289](https://user-images.githubusercontent.com/25288070/229262142-7bd59aaa-dcc2-43d0-ad44-9ebdc6a407bf.jpeg)

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/F3U_hN0hAW-4CJAz4yK8wrXNVn-8qncBBv3ZC8mHwy7Nf0w1dnyUnG4Dc-XU4ewrPXGsfyEu0OI9xeA3.LaiS3KYnuP4yPhEX?autoplay=true&startTime=1680276260000)

## Testing Pico and Solar Boards

First, test the Pico and Solar Boards together.  The two boards will be connected using a ribbon cable allowing the two boards to sit flat without having to stack them.  The boards will be powered through the micro USB cable connected to the Pico.  

Connect the boards via the ribbon cable, being very careful not to rotate the boards, which would change the pins and could possibly damage the boards.   Here's how the ribbon cable plugs into the Pico board:

![IMG_0281](https://user-images.githubusercontent.com/25288070/229262174-0fb941dc-3571-4042-9afd-22b713b4de7f.jpeg)

Note that the white connector housing is bigger than female GPIO connector, so it is possible to insert it offset by one row of pins.  This could damage both boards.  So double check to make sure that the connector is centered in the white housing before powering the boards.

Plug the USB cable into your computer to power the boards.

![IMG_0279](https://user-images.githubusercontent.com/25288070/229262153-e0cd6a38-f6df-452f-8dff-7eb36d71a0c0.jpeg)

The Pico board should power up normally.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a `v` in the Serial Monitor then return and look for this output showing the sensors.

    Read INA219 voltage and current

    Querying INA219 voltage and current sensors
    +X   (1 0x40) Voltage:  1.05V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.95V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  4.40V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: -0.30 mA
    -X   (2 0x41) Voltage:  0.95V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.95V  Current: -0.10 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.10 mA

Note that the Batt voltage is not reading the battery since is not yet connected.  Instead, it is measuring the 5V from the micro USB cable through a diode drop, so it should be a little less than 5V.

Open FoxTelem in your Ground Station and verify that you are receiving packets. I would recommend putting both the CubeSatSim and FoxTelem in BPSK mode 3 (three blinks).  

![image](https://user-images.githubusercontent.com/25288070/233700950-e033f098-b8a0-4430-ab7f-dcd1ffa3ee07.png)

If you don't see a signal in FoxTelem after the morse code, try plugging the Solar Board underneath the Pico board without any ribbon cables.  If the signal appears in FoxTelem, the issue is with the ribbon cables and not your boards.  If still no signal, try unplugging the Solar Board so only the Processor Board is powered up.  

If the signal appears, you might need to remove R11 and R12 on the Solar Board - talk to your instructor on how to do this.

![IMG_0618](https://user-images.githubusercontent.com/25288070/234888877-9a9f55a3-b1dc-487c-89b7-07ffb58b25a0.jpeg)

![IMG_0619](https://user-images.githubusercontent.com/25288070/234888888-a733a27a-b41b-4e8f-baab-256398c248d5.jpeg)


Verify that the voltages and currents in the Health tab agree with the Serial Monitor voltages and currents.

![image](https://user-images.githubusercontent.com/25288070/233700978-e51e972c-8d3d-4d9f-96a6-657239bfd59c.png)

Plug a solar panel into one of the +X panels.  Type a `v` and return in the Serial Monitor and verify that you see a change in voltage for +X. You should also see the change in voltage in FoxTelem.  Plug in the LED lamp and shine it on the solar panel.   Type a `v` and return in the Serial Monitor and verify that you see an increase in voltage for +X by typing a `v` and checking the voltage in FoxTelem. 

## Testing Pico, Solar, and Battery Boards

Next we will test the Pico, Solar, and Battery Boards together.

Unplug the USB cable from your computer.

Assemble the Remove Before Flight (RBF) plug by screwing the black cap onto the 3.5mm plug and inserting the split ring of the RBF tag into the cap:

![image](https://user-images.githubusercontent.com/25288070/233649637-bc2ec4a8-41b4-4cdf-af65-3b2507e83199.png)

![image](https://user-images.githubusercontent.com/25288070/233649709-7a4ea3e9-e612-40df-ba93-6ce09cb94541.png)

Plug the RBF plug into the Processor Board.

Connect the Battery board to the other boards using the ribbon cable.  Again, double check the configuration.

With the RBF plug still plugged in, plug the USB cable back into your computer.

![IMG_0270](https://user-images.githubusercontent.com/25288070/229135876-247fcf85-9086-47fa-9512-6defa0962f36.jpeg)

Type a `v` and return in the Serial Monitor and you should see the correct battery voltage and the battery charging with a negative current.

    Read INA219 voltage and current

    Querying INA219 voltage and current sensors
    +X   (1 0x40) Voltage:  1.05V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.95V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  3.89V  Current: -304.70 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: -0.30 mA
    -X   (2 0x41) Voltage:  0.95V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.95V  Current: -0.10 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.10 mA

Verify you also see this in FoxTelem.

Plug the USB-C charger into the wall and into the USB-C connector on the Pico board. Make sure the switch is set to on (down side of switch is towards the USB-C connector).

![IMG_0271](https://user-images.githubusercontent.com/25288070/229136171-54af2527-1056-4a4b-b586-573ae7bba507.jpeg)

Type a `v` and return in the Serial Monitor and you should see the battery charging with a slightly larger negative current.

Verify that the voltages and currents in the Ground Station in FoxTelem in the Health tab agree with the Serial Monitor voltages and currents.

Next, unplug the USB cable from your computer.  The red LED should stay on if the USB-C charger is plugged in and switched on.

Next, remove the RBF plug and the red LED should turn off.

In FoxTelem on your Ground Station, verify you are still getting a signal and decoding frames in the Health tab.  

![IMG_0268](https://user-images.githubusercontent.com/25288070/229137624-2fb85246-3126-4a1a-a0af-499079106a57.jpeg)

The CubeSatSim is now running on its own power!  Using the Ground Station, you can verify the telemetry in FoxTelem.  The battery current will be positive indicating that it is powering the CubeSatSim.

Next, insert the RBF plug and all the LEDs should turn off and the CubeSatSim should power down.  No signal will be received by FoxTelem.

Remove the RBF plug and the CubeSatSim should power up and run.  Using the Ground Station, verify the telemetry in FoxTelem and the battery voltage and current.

Plug a solar panel into +X:  

![IMG_0276](https://user-images.githubusercontent.com/25288070/229138015-b5918def-cd2b-41b9-bbf8-94dd89c68ae2.jpeg)

In FoxTelem on your Ground Station, you should see a voltage greater than 1V on the +X solar panel.  If you shine the LED lamp directly on the panel, you should see a small current of a few milliamps.  If the panel is illuminated by sunlight, you will see more current.

The Flat Sat testing is complete - you are ready to stack and mount the boards in [V2 Stacking](V2-Stacking)