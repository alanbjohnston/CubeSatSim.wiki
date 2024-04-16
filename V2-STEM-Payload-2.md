# Step 4a: Building the CubeSatSim SMT PCB Part 2

These are Part 2 of the instructions for building the STEM Payload Board.

These instructions are for the through hole components after the all the SMT components have been installed and reflowed.

* If images fail to load, download this PDF of the page with all images * http://cubesatsim.org/pages/beta/V2%20STEM%20Payload%202.pdf

# STEM Payload Board PCB

These are the instructions for building the STEM Payload board with SMT Components. 

Here's the v1.3.2.1 PCB:

![cubesatsim-STEM-b1 3 2b_top](https://github.com/alanbjohnston/CubeSatSim/blob/beta/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2.1_top.png?raw=true)

![cubesatsim-STEM-b1 3 2b_bottom](https://github.com/alanbjohnston/CubeSatSim/blob/beta/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2.1_bottom.png?raw=true)

## Schematic

Here's the schematic for the v1.3.2.1 STEM Payload board for reference:

<img width="1013" alt="Screenshot 2024-03-29 at 2 28 03 PM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/48740f10-acb8-4c58-bb6b-ee1195b2759a">

https://github.com/alanbjohnston/CubeSatSim/blob/1879cfcc7c7107f493e8788ce71393240aeb0311/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2.1_schematic.pdf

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

![IMG_6019](http://github.com/alanbjohnston/CubeSatSim/assets/25288070/a093e869-685b-4387-9ef5-1fc79c2a4ce9)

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


To do these tests, the Raspberry Pi Zero needs to have the software already installed.  If your Pi Zero W hasn't been programmed yet, follow theses instructions first [V2 Pi Zero Software](V2-Pi-Zero-Software).

Plug in the Pi Zero W into the bottom of the PCB

![IMG_6035](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/baaadc96-fa0c-4653-8e51-181fcc57300b)

Connect the USB-C charging cable to the PCB and to a computer or USB plug to power the board.  You will see the red LED immediately illuminate, then the green LED after a few seconds along with the green LED on the Pi Zero underneath.  After about 30 seconds, the blue LED should flash a few times then go on and off slowly.  

![IMG_6036](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/37fc265d-11f6-4860-9dff-e86030006772)

To see the green LED on the Pi Zero, you have to look underneath

![IMG_6043](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c26b430d-9490-4616-8a54-b4a914e6d8b0)

When the blue LED is illuminated, the board is transmitting radio signals.  If you have a radio or SDR tuned to 434.9 MHz, you will hear the signal.

Next, test out the pushbutton by pressing and holding the pushbutton until it blinks slowly, then release the pushbutton, as shown in this video: https://countingfromzero.net/amsat/BlinkSequence.MOV

![IMG_6046](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/9dce08e7-2d3d-4b69-8219-da47061e531d)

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

For this test, you will need the PCB, the Raspberry Pi Pico which has been programmed, and a micro USB cable plugged into your computer with the Arduino IDE software installed.  If your Pico hasn't been programmed yet, follow theses instructions first [V2 Pi Zero Software](V2-Pi-Zero-Software).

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

First insert the 1x4 male pin header into the top of the PCB:

![IMG_6931](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/03fbb35f-530f-4e16-87b6-5f8f28b7a643)

Solder the four pins on the bottom of the PCB.  Then on the top of the PCB, place the red Qwiic connector on top of the pin header and solder the pins.

Here's how the board looks when complete:

![IMG_6100](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8b101808-afd1-49a3-b470-d01ffcf70a57)



# Step 8b: Antenna Installation

There are two options for the antenna - either an SMA antenna or a tape measure antenna.

## SMA Antennas
 
To connect antennas using SMA connectors, you just need to solder two SMA connectors onto the STEM Payload board. 

![IMG_4179](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/52668443-8ba5-4a9b-868d-acbee0bf9e6a)

This part takes a lot of heat, so make sure your iron is set to high heat.  You might also want to apply liquid flux to the pins to help solder it.

![IMG_4184](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/7679218f-3893-4baf-ad1e-f7743157fae6)

![IMG_4183](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/2e7c2296-3e00-49d1-ac92-415c30cbe0e5)

Which gives this:

![IMG_4180](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/889f038f-083b-4f8f-a0e6-52fb8bc5e203)

You will connect SMA coax cable and a rubber duck antenna to each SMA connector when you put the frame together.  

![IMG_4182](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a1914f1a-008c-4b74-bf21-c071e00ca32a)

## Tape Measure Dipole Antenna

Alternatively, you can make a tape measure dipole or monopole (vertical) using these parts:

- 1/4" Tape measure (3/8" and larger ones work too)

- Two metal M2.5 screws (nylon will not make electrical contact)

- Two M2.5 nuts, nylon or metal since it is just a spacer to keep the tape measure from touching the PCB.

Extend all the tape out of the measure before cutting or the remaining tape will retract inside and you will need to break open the case.  Be careful of sharp edges, and put electrical tape over the cut edges immediately.

![SMA Antenna](http://countingfromzero.net/amsat/v1.2/287.jpg)

For the dipole antenna, you will need two 1/4 wavelength lengths of tape measure, each with a hole drilled in it.  Drilling the hole can be tricky, so drill the hole first, then cut the tape to length.  Also, using a punch or small screwdriver to dent the tape in the middle can help prevent the drill from moving around.  Also, start with the smallest drill bit you have, ending up with a 3/32" drill bit.  It doesn't matter if the hole is slightly off center.  Using sand paper or emery cloth, remove the paint from the tape around the hole on the bottom (no numbers) side of the tape measure.  Cut to length after you have successfully made the holes, approximately 6.5 inches:

![IMG_4185](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/56cf78ba-dc99-41b8-923b-6ebf54474c38)

Put the screw through the hole in one of the tape lengths. Then screw the nut onto the screw but don't tighten it all the way.  

![IMG_4186](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b3551502-d0bf-44d7-9bed-bc1018d0cdda)

Press down with the screwdriver as you screw the screw into the PCB and the screw will cut threads into the center hole of the antenna connector as shown. It can be easier to start the screw in the hole without the tape measure at first to begin cutting the threads. 

![IMG_4190](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/4c64cbd6-150a-4d25-a023-bfe2e94c0277)

![IMG_4191](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/34c481be-d773-4550-b52f-168440f0ab39)

![IMG_4188](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/e1383a6c-1738-4721-b45f-d11288780075)

The two tape measure antennas will go through the gap between the solar panels in the frame.

![IMG_4192](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/66706647-4242-40d9-a99e-749120403930)


The STEM Payload board is now ready for the next step [V2 STEM Payload Testing](V2-STEM-Payload-Testing)



