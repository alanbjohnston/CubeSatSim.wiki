# Building the CubeSatSim Pico SMD PCB Part 2

These are Part 2 of the instructions for building the Pico Board SMD board.

These instructions are for the through hole components after the all the SMD components have been installed and reflowed.

# STEM Payload Board PCB

These are the instructions for building the STEM Payload board with SMT Components. 

Here's the v1.3.2b PCB:

![cubesatsim-STEM-b1 3 2b_top](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/1151bf12-03a0-42d4-aaca-912c095218bc)

![cubesatsim-STEM-b1 3 2b_bottom](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/94e232db-622b-4a85-88e8-6eb565c4c4b9)

## Schematic

Here's the schematic for the v1.3.2 STEM Payload board for reference:

<img width="1088" alt="Screen Shot 2023-09-24 at 9 01 13 PM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/4f45ba39-092f-4420-a57b-9217db91b455">


## Video

Here is a video of this step.

## Installing the Through-Hole Components

First, we will solder the essential through hole components and then test the board.  These components are:

![IMG_6018](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/87b72928-ca19-42ce-b43c-35c35ac28202)

- Red LED (LED5), Green LEDs (LED3) and Blue LEDs (LED4)
- Switch S1
- RBF Switch X1
- Stacking GPIO header J1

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

On your computer, run the Arduino IDE.  Plug the USB cable into your computer, and select the Serial Monitor in the Arduino software.

You should see messages displaying such as:



## Pico and Pi Zero Testing

For this test, you will need the PCB, the Raspberry Pi Pico which has been programmed and the Pi Zero W with the SD card which has also been programmed.  If your Pico or Pi Zero W hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

Plug the Pi Zero W into the bottom of the PCB and plug the Pico in the top with the micro USB facing the edge of the PCB.  Plug in the USB-C power cable:

![IMG_6064](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/80689841-112e-4bbb-89ff-3dc5cc4456c7)

The red LED should immediately illuminate, followed by the green LED, then the blue LED should go on and off.  The Pico green LED should blink about once every second.



Retest all functionality after this.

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



