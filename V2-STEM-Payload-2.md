# Building the CubeSatSim SMT PCB Part 2

These are Part 2 of the instructions for building the STEM Payload Board.

These instructions are for the through hole components after the all the SMT components have been installed and reflowed.

# STEM Payload Board PCB

These are the instructions for building the STEM Payload board with SMT Components. 

Here's the v1.3.2b PCB:

![cubesatsim-STEM-b1 3 2b_top](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/1151bf12-03a0-42d4-aaca-912c095218bc)

![cubesatsim-STEM-b1 3 2b_bottom](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/94e232db-622b-4a85-88e8-6eb565c4c4b9)

## Schematic

Here's the schematic for the v1.3.2 STEM Payload board for reference:

<img width="1088" alt="Screen Shot 2023-09-24 at 9 01 13 PM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/4f45ba39-092f-4420-a57b-9217db91b455">

https://github.com/alanbjohnston/CubeSatSim/blob/2fb3b02f10ab5b119891897827e346d461e7886e/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2b_schematic.pdf

## Video

Here is a video of this step.

## Installing the Through-Hole Components

First, we will solder the essential through hole components and then test the board.  These components are:

- Red LED (LED5), Green LEDs (LED3) and Blue LEDs (LED4)
- Switch S1
- RBF Switch X1
- Stacking GPIO header J1
- PCB from Part 1 Assembly

![IMG_6018](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/87b72928-ca19-42ce-b43c-35c35ac28202)



First, install the LEDs, being careful not to mix up the colors.  The LEDs have a polarity which is indicated by the positive lead being longer than the other lead.  In the photo above, the positive lead is indicated by a + which is also marked on the PCB.  Also, if you look carefully on the lens, you will see the negative lead has a flattened edge.  For all the LEDs, the positive lead is furthest from the edge of the PCB, and the flattened edge is on the side of the edge of the PCB. 

Insert the three LEDs on the top of the PCB, being careful not to mix up the colors!  Also insert the switch S1 and RBF switch X1.

Flip the PCB over and bend the leads slightly so they are held in position


Solder one pin on each component

![IMG_6019](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a093e869-685b-4387-9ef5-1fc79c2a4ce9)

Flip the PCB over and make sure the LEDs are fully inserted and straight.  If they aren't, apply gentle pressure to the LED lens as you reheat the pin.

![IMG_6020](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d71f33d4-0fe1-40a6-8e6d-d4c16832e5b0)

Solder the other pin and trim the leads with the side cutters:

![IMG_6021](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b3e7f068-fea7-4486-b529-cd24a26383cb)

Here's how it looks:

![IMG_6022](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/842516e9-c233-43ef-bd7e-6fa8a3cf895e)

Flip the PCB over again to the bottom and insert the stacking GPIO header J1:

![IMG_6034 copy](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a0558ec9-de16-410e-8a98-1fb52b53e072)

Flip it over the to the top again and it should look like this:

![IMG_6023](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/888088fa-5676-490a-978a-e4d4263c77a5)

Solder only one pin on each side of the header:

![IMG_6024](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/43fe38bc-5cde-4c82-9176-3325d9623797)

Check carefully that it is fully inserted and straight:

![IMG_6027](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/f16e617d-a947-4d07-ad68-b2444978a19e)

Solder the rest of the pins, being careful to use a minimum of solder and don't bridge any pins:

![IMG_6028](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/5c2f5e21-3f88-41ba-b0c2-8bd4f42c8030)

You are now ready for some initial testing!

## Initial Testing

## Video

Here is a video of this part of the step.

### Red LED Test

For this test, you will need the PCB and the USB-C charging cable.

Plug in the USB-C charging cable into the USB-C connector.  If the cable is plugged into a power plug or a computer, the red LED should illuminate.

![IMG_6030](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/333c1d9b-d7f7-4a7d-983e-b9f7485e9c57)

### Green and Blue LED Tests

For this test, you will need the PCB, the USB-C charging cable, the Raspberry Pi Zero W with the programmed SD card inserted.

![IMG_6034](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/5e9cebed-0047-4e03-a124-b038a0b177ad)


To do these tests, the Raspberry Pi Zero needs to have the software already installed.  If your Pi Zero W hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

Plug in the Pi Zero W into the bottom of the PCB

![IMG_6035](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/baaadc96-fa0c-4653-8e51-181fcc57300b)

Connect the USB-C charging cable to the PCB and to a computer or USB plug to power the board.  You will see the red LED immediately illuminate, then the green LED after a few seconds along with the green LED on the Pi Zero underneath.  After about 30 seconds, the blue LED should flash a few times then go on and off slowly.  

![IMG_6036](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/37fc265d-11f6-4860-9dff-e86030006772)

To see the green LED on the Pi Zero, you have to look underneath

![IMG_6043](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c26b430d-9490-4616-8a54-b4a914e6d8b0)

When the blue LED is illuminated, the board is transmitting radio signals.  If you have a radio or SDR tuned to 434.9 MHz, you will hear the signal.

Next, test out the pushbutton by pressing and holding the pushbutton until it blinks slowly, 

![IMG_6046](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/9dce08e7-2d3d-4b69-8219-da47061e531d)

As shown on this video: https://countingfromzero.net/amsat/BlinkSequence.MOV

After waiting 30 seconds for the Pi Zero to shut down, plug in the RBF switch plug into the board, and all the LEDs should go out except for the red LED.

![IMG_6048](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/1a9d7ccb-9862-4971-a9e1-87f1efa150eb)

Unplug the USB-C cable and Pi Zero W to continue soldering.

Assemble the Remove Before Flight (RBF) plug by screwing the black cap onto the 3.5mm plug and inserting the split ring of the RBF tag into the cap:

![image](https://user-images.githubusercontent.com/25288070/233649637-bc2ec4a8-41b4-4cdf-af65-3b2507e83199.png)

![image](https://user-images.githubusercontent.com/25288070/233649709-7a4ea3e9-e612-40df-ba93-6ce09cb94541.png)

## Finish Through Hole Soldering

Then solder the rest of the through hole components including:

- Female sockets 1x20 J2 and J3
- Female socket 1x8 for the BME280 J5
- BME280 sensor with 1x4 male pin header
- Female socket 1x4 for the MPU6050 J4
- MPU6050 sensor with 1x8 male pin header
- Green LED1 and Blue LED2
- JST connector 
- Qwiic adapter board
- Male 1x4 pin header
- Raspberry Pi Pico microcontroller
- micro USB cable, or micro USB adapter for USB-C cable

![IMG_6054](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/1b7e4b77-003a-4c2c-a926-52f5e0f9bbc3)

Start with J2 and J3 the female 1x20 sockets for the Raspberry Pi Pico microcontroller. They need to be installed vertically and with the right spacing, otherwise the Pico won't plug in.  Use blue putty and the Pico to help hold the sockets in place as shown:

![IMG_6055](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a5fcefc4-8460-4e0a-b68d-b37f427b13bc)

Flip the PCB upside down and solder one pin on each header:

![IMG_6056](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/e556a6d3-7eda-45b1-b19d-6883bc9c1073)

Look carefully from the side to be sure it is vertical and spaced correctly:

![IMG_6057](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b77cf455-b966-493f-916b-2db88e4d2c16)

![IMG_6058](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a9b94c96-1fc3-4915-92dd-e5dc83142308)

Carefully solder the remaining pins, being careful not to bridge any pins:

![IMG_6061](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c7ced202-e0dd-47f7-9f35-545bea94b2ea)

## Pico Testing

For this test, you will need the PCB, the Raspberry Pi Pico which has been programmed, and a micro USB cable plugged into your computer with the Arduino IDE software installed.  If your Pico hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

Plug the Pico into the PCB with the micro USB towards the edge of the PCB and connect the micro USB cable

![IMG_6063 copy](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/67498558-2872-4ccf-a906-31cc7423492b)

The green LED on the Pico should blink once a second.

The software continuously writes a log file to the serial port.  You can view it on a Computer with the Arduino IDE by running the Serial Monitor.

The board selected doesn't really matter. It could be the Raspberry Pi Pico or Pico W if you have it installed.  If you don't, you could  just select the Arduino Uno board.

You will need to select the Port after you plug the Pico in with the micro USB cable to your computer.

Click on the Serial Monitor icon to open it.  You should set the baud rate to 115200 using the drop down menu.

Here's what you will see from the start when the Pico boots up not plugged into anything (the version number may be slightly different):

<img width="841" alt="Screen Shot 2023-08-17 at 1 27 26 PM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/197ffe72-4726-4252-8dcf-e2c61479ac07">


   
    OK BME280 26.15 991.59 181.94 31.96 MPU6050 -0.07 0.00 0.04 -0.00 -0.06 0.98 XS2 0.0000 0.0000 0.00 MQ 170
    Squelch: 1
    OK BME280 26.15 991.62 181.65 31.87 MPU6050 -0.07 -0.33 0.04 0.00 -0.06 0.99 XS2 0.0000 0.0000 0.00 MQ 170
    Squelch: 1
    OK BME280 26.15 991.63 181.56 31.83 MPU6050 0.16 -0.18 0.02 0.00 -0.06 0.99 XS2 0.0000 0.0000 0.00 MQ 170
    Squelch: 1

## Finish Through Hole Soldering

You will next solder the BME280 and MPU6050 sensors and the female sockets J4 and J5:

![IMG_6092](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/9f563b6b-03b0-4080-8508-08065bfb439a)

Insert J4 and J5 and hold in place with blue putty.  

![IMG_6093](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/f7f7d588-b86d-4a93-a23d-46213fc39a8c)

Solder one pin on each and check to make sure it is fully inserted and straight.

For example, from the side:

![IMG_6097](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/5e71a778-a413-4126-97ec-7bec5177a708)

Solder the remaining pins. Then insert the male pin headers into each socket and place the sensor board on top. The blue MPU6050 sensor will have all the components on top.  The purple BME280 will have the sensor module (silver square) on the top.  The hole should be on the left side as shown:

![IMG_6098](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/27236146-ab57-4077-95d4-d4ba7e279a31)

Make sure the board sits horizontal, using blue putty to hold it while soldering.

Finally, solder the two LEDs, the JST connector, and the Qwiic connector and the 1x4 male pin header:

![IMG_6099](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/55f3ea9d-6f42-43e8-be05-f3a07b201331)

Here's how the board looks when complete:

![IMG_6100](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8b101808-afd1-49a3-b470-d01ffcf70a57)

## Full Board Test with Pico and Pi Zero

For this test, you will need the PCB, the Raspberry Pi Pico which has been programmed and the Pi Zero W with the SD card which has also been programmed.  If your Pico or Pi Zero W hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

Plug the Pi Zero W into the bottom of the PCB and plug the Pico in the top with the micro USB facing the edge of the PCB.  Plug in the USB-C power cable:

![IMG_6064](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/80689841-112e-4bbb-89ff-3dc5cc4456c7)

The red LED should immediately illuminate, followed by the green LED, then the blue LED should go on and off.  The Pico green LED should blink about once every second.

The `OK` is the status response.  The four numbers after the `BME280` are the temperature in Celsius, pressure in hPa, altitude in meters, and humidity in percentage read from the purple BME280 sensor.  The six numbers after the `MPU6050` are the X, Y, and Z axis angular rotation in degrees per second and the X, Y, and Z axis acceleration in g.  If you get a series of zeros after a sensor, it means it was not successfully read by the Pro Micro.  The three numbers after `XS` are extension sensor fields that you can set in the code by setting the Sensor1, Sensor2, and Sensor 3 variables.

If you get all zeros for a sensor, you need to determine if it is a hardware or software problem.  Running an I2C bus scanner program will tell you if the sensor can be accessed on the I2C bus.  

The blue MPU6050 should be at address 0x68 while the purple BME280 should be at address 0x76. If neither device is present on the I2C bus, make sure resistors R1 and R2 are soldered in and are 4.7k in value. If one sensor shows up but not the other, it might be due to soldering on the sensor pins or due to a bad sensor board.

If both sensors show up on the I2C bus but you get zeros in the Serial Monitor, this indicate a software problem.


### Complete Payload Test

When the Pi Zero is plugged into the STEM Payload board, the Pi will read the sensor data over the UART and report the data in telemetry.  Connect the USB-C power cable into the STEM Payload Board and remove the RBF plug to power it up.

(TBD photo showing Pi Zero plugged into the bottom of the STEM Payload board powered through the USB-C cable)


When the CubeSatSim software is running, you should see the built-in LED on the Pico blink once, then twice, then repeat.

In APRS (AFSK 1200) mode, the sensor string will be added to the end of the data.

![STEM Payload PCB](https://countingfromzero.net/amsat/vb7/payload-aprs.JPG)

In FoxTelem, in DUV/FSK mode, under the CubeSatSim-FSK tab Health tab, Experiment box, you should see STEM Payload OK and numbers for the other fields.  In addition, the rotation and acceleration will also be displayed under the +X, +Y, and +Z boxes.

![STEM Payload PCB](https://countingfromzero.net/amsat/vb7/Payload-FoxTelem-FSK.JPG)

Using the pushbutton, you can switch the CubeSatSim to BPSK mode by pressing and holding the push button until it blinks rapidly three times.  Then, if you run FoxTelem in BPSK mode, you can look under the CubeSatSim-BPSK tab and see:

![STEM Payload PCB](https://countingfromzero.net/amsat/vb7/Payload-FoxTelem-BPSK.JPG)

On the spinning turntable, you should see 7-10 degrees per second of rotation and the blue LED on the STEM Payload board illuminated.  If the CubeSatSim is accelerated greater than 1.2g, the green LED will illuminate on the STEM Payload board.

## Payload Serial Connection Troubleshooting

If you get the right output from typing a ? the Serial Monitor in the Arduino IDE, but you don't see the payload data in the APRS packet or FoxTelem says STEM Payload FAIL, here are some things you can check.

Login to your Pi and type these commands:

`cd`

`CubeSatSim/log | grep ayload`

The use of `ayload` instead of `payload` will give you the log entries for `Payload` and `payload`.  

You can also send commands over the serial port like you did with the Arduino IDE using these commands:

`sudo apt-get install -y minicom`

`sudo systemctl stop cubesatsim`

`minicom -b 115200 -o -D /dev/serial0`

Now you should see the same output you saw in the Arduino Serial Monitor.

To exit, you have to type `Control-A` then `z` then `x` then hit Return.

## Adding Additional Sensors

Here's how to [add more sensors to your STEM Payload board](1.3.2-Adding-New-Sensors-to-STEM-Payload-Board).

## Additional Sensor Info

The BME-280 Temperature Humidity Barometric Pressure Sensor (small purple board):

https://lastminuteengineers.com/bme280-arduino-tutorial/

Here is some code that displays all the values:

https://github.com/alanbjohnston/CubeSatSim/tree/master/stempayload/bme280test

The MPU-6050 (GY-521) 3-Axis Accelerometer and Gyro (larger blue board with green LED):

https://howtomechatronics.com/tutorials/arduino/arduino-and-mpu6050-accelerometer-and-gyroscope-tutorial/

Here is some code that displays all the values:

https://github.com/alanbjohnston/CubeSatSim/tree/master/stempayload/GetAllData



## Antenna Installation

There are two options for the antenna - either an SMA antenna or a tape measure antenna.

## SMA Antenna

For the SMA antenna, install the SMA connector X11 in the top left corner

![IMG_0175](https://user-images.githubusercontent.com/25288070/228096465-cd438dd3-84f0-456f-b2c7-954dd9744bf0.jpeg)

Use some liquid flux to solder the pins of the connector, as it will take a lot of heat and solder to solder it.

Then screw the antenna onto the connector for now.  

![IMG_0178](https://user-images.githubusercontent.com/25288070/228096546-09364324-7ad4-45a1-b4c5-925dade98d89.jpeg)

A short SMA cable will later be used to connect the antenna to the frame.

![SMA Antenna](https://countingfromzero.net/amsat/v1.2/288.jpg)

## Tape Measure Dipole Antenna

For the tape measure antenna, you need two sections of tape measure, a screw and a nut:

![228096641-f092cc29-be11-466d-97a0-5304028a7f42](https://user-images.githubusercontent.com/25288070/232321518-b53ff487-2400-4ba1-9560-e72498b67173.jpeg)

- 1/4" Tape measure (3/8" and larger ones work too)

- Metal screw (nylon will not make electrical contact) 

- Nut, nylon or metal since it is just a spacer 

Extend all the tape out of the measure before cutting or the remaining tape will retract inside and you will need to break open the case.  Be careful of sharp edges, and put electrical tape over the cut edges immediately.

![SMA Antenna](https://countingfromzero.net/amsat/v1.2/287.jpg)

For the dipole antenna, you will need two 1/4 wavelength lengths of tape measure, each with a hole drilled in it.  Drilling the hole can be tricky, so drill the hole first, then cut the tape to length.  Also, using a punch or small screwdriver to dent the tape in the middle can help prevent the drill from moving around.  Also, start with the smallest drill bit you have, ending up with a 3/32" drill bit.  It doesn't matter if the hole is slightly off center.  Using sand paper or emery cloth, remove the paint from the tape around the hole on the bottom (no numbers) side of the tape measure.  Cut to length after you have successfully made the holes, approximately 6.5 inches:

![SMA Antenna](https://countingfromzero.net/amsat/antenna/tape3a.jpg)

On the top of the board, put the screw through the tape measure, install the nut, then screw the screw into the X11 connector.  The screw will cut threads and tighten.

On the bottom of the board, the other tape measure will be held in by the standoffs when the boards are stacked.

![228096821-77f97fac-f018-4e75-bfd3-4fb6e9876dfe](https://user-images.githubusercontent.com/25288070/232321296-506e369f-2ab2-479a-97f4-e6950661d4f6.jpeg)

The Pico board is now ready for the next step [V2 Pico Testing](V2-Pico-Testing)



