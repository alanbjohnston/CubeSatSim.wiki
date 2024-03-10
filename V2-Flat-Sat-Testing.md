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

## Testing Battery and STEM Payload Boards

First, test the Battery and STEM Payload boards together.  

Plug the Pi Zero W into the bottom of the Battery board

Plug a 20x2 pin GPIO stacking header on top of the Battery board

Plug the STEM Payload board on top of the Battery board.

Make sure the RBF plug is inserted in the STEM Payload board.

Plug a JST jumper cable between the Battery Board and the STEM Payload Board.

Plug the USB-C charger into the wall and into the USB-C connector on the Pico board. 

![IMG_0271](https://user-images.githubusercontent.com/25288070/229136171-54af2527-1056-4a4b-b586-573ae7bba507.jpeg)

Remove the RBF pin and Pi Zero should power up.  Log into the Pi Zero after 30 seconds.

Type a `CubeSatSim/config -v` and return in the Serial Monitor and you should see the battery charging with a slightly larger negative current.

Verify that the voltages and currents in the Ground Station in FoxTelem in the Health tab agree with the Serial Monitor voltages and currents.

Remove the USB-C cable and the Pi Zero should keep running but the red LED will go out.

The Battery should show a lower voltage and a positive current indicating that the CubeSatSim is running on battery.

Connect the boards via the ribbon cable, being very careful not to rotate the boards, which would change the pins and could possibly damage the boards.   Here's how the ribbon cable plugs into the Pico board:

![IMG_0281](https://user-images.githubusercontent.com/25288070/229262174-0fb941dc-3571-4042-9afd-22b713b4de7f.jpeg)

Note that the white connector housing is bigger than female GPIO connector, so it is possible to insert it offset by one row of pins.  This could damage both boards.  So double check to make sure that the connector is centered in the white housing before powering the boards.

Log into the Pi Zero.

Type a `CubeSatSim/config -v` then return and look for this output showing the sensors.

    Read INA219 voltage and current

    Querying INA219 voltage and current sensors
    +X   (1 0x40) Voltage:  0V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  4.40V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0V  Current: -0.30 mA
    -X   (2 0x41) Voltage:  0V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0V  Current: -0.10 mA
    -Z   (2 0x45) Voltage:  0.V  Current: -0.10 mA

Open FoxTelem in your Ground Station and verify that you are receiving packets. I would recommend putting both the CubeSatSim and FoxTelem in BPSK mode 3 (three blinks).  

![image](https://user-images.githubusercontent.com/25288070/233700950-e033f098-b8a0-4430-ab7f-dcd1ffa3ee07.png)

If you don't see a signal in FoxTelem after the morse code, try plugging the Solar Board underneath the Pico board without any ribbon cables.  If the signal appears in FoxTelem, the issue is with the ribbon cables and not your boards.  If still no signal, try unplugging the Solar Board so only the Processor Board is powered up.  

Verify that the voltages and currents in the Health tab agree with the Serial Monitor voltages and currents.

![image](https://user-images.githubusercontent.com/25288070/233700978-e51e972c-8d3d-4d9f-96a6-657239bfd59c.png)

Plug a solar panel into one of the +X panels.  Type a `CubeSatSim/config -v` and return in the Pi Zero and verify that you see a change in voltage for +X. You should also see the change in voltage in FoxTelem.  Plug in the LED lamp and shine it on the solar panel.   Type a `CubeSatSim/config -v` and return in Pi Zero and verify that you see an increase in voltage for +X on the Pi Zero and checking the voltage in FoxTelem. 

In the Pi Zero, type the command `sudo shutdown now` to shutdown the Pi Zero.  After 30 seconds, plug in the RBF pin.

## Testing STEM Payload, Solar, and Battery Boards

Next we will test the STEM Payload, Solar, and Battery Boards together.

Assemble the Remove Before Flight (RBF) plug by screwing the black cap onto the 3.5mm plug and inserting the split ring of the RBF tag into the cap:

![image](https://user-images.githubusercontent.com/25288070/233649637-bc2ec4a8-41b4-4cdf-af65-3b2507e83199.png)

![image](https://user-images.githubusercontent.com/25288070/233649709-7a4ea3e9-e612-40df-ba93-6ce09cb94541.png)

Make sure the RBF is plugged in.

Plug a stacking GPIO header into the STEM Payload Board.

Plug another JST jumper into the STEM Payload Board.

Plug the Solar Board on top of the STEM Payload Board.

Plug the other end of the JST jumper to the Solar Board.

With the RBF plug still plugged in, plug the USB cable back into your computer.

![IMG_0270](https://user-images.githubusercontent.com/25288070/229135876-247fcf85-9086-47fa-9512-6defa0962f36.jpeg)

Type a `CubeSatSim/config -v` and return in the Pi Zero and you should see the correct battery voltage and the battery charging with a negative current.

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