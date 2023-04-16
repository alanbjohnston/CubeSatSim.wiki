# Building the CubeSatSim Pico SMD PCB Part 2

These are Part 2 of the instructions for building the Pico Board SMD board.

These instructions are for the through hole components after the all the SMD components have been installed and reflowed.

# Pico Board PCB

These are the instructions for building the Pico board with SMD Components. These instructions apply to the v0.5s and v0.6s PCBs.

Here is the Pico PCB v0.6s:

<img width="716" alt="cubesatsim-pico-0 6s_top" src="https://user-images.githubusercontent.com/25288070/229362173-89267ea1-1788-4a97-8233-af4c5b8a2a67.png">

<img width="715" alt="cubesatsim-pico-0 6s_bottom" src="https://user-images.githubusercontent.com/25288070/229362178-ba86a957-8dbc-4f46-a485-278b5815080b.png">

Here is the schematic: 

<img width="1096" alt="Screen Shot 2023-03-25 at 11 58 58 AM" src="https://user-images.githubusercontent.com/25288070/227728305-cc6ca97c-5ce6-4e19-80f4-a280a0718ebe.png">

Here is all the info on the Pico v0.6s PCB: [https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/pico/v0.6s](https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/pico/v0.6s)

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/rvRS_Z0eOeyjpSdyZb-7WAvGUWI90PJ1vCKSrS0Dk5GHbdslth4BG9R6i2JbOs2G-b5TYrrfFM6lYZn4.qE0nqLUXomWsXS8x?autoplay=true&startTime=1679928655000)

## Installing the Through-Hole Components

First, we will solder the essential through hole components and then test the board.  These components are:

![228094774-b2474960-6dc2-48a2-b044-0d7590ff3a84](https://user-images.githubusercontent.com/25288070/231241357-9cfa005c-729d-4c1a-98fc-337d427481e6.jpeg)

- Red LED (LED5), Green LEDs (LED1 and LED3) and Blue LEDs (LED2 and LED4)
- Female sockets 1x20 for the Pico U1
- Switch S1

The female 1x20 sockets for the Raspberry Pi Pico need to be carefully soldered in so they have the right spacing. Otherwise, you won't be able to plug the Raspberry Pi Pico into it.  You can use extra male pin headers to set the spacing by plugging it in at right angles as shown here:

![IMG_0508](https://user-images.githubusercontent.com/25288070/232234545-cdcd46b0-1321-4433-aabc-34d3207b53b8.jpg)

Next, install the LEDs, being careful not to mix up the colors.  The LEDs have a polarity which is indicated by the positive lead being longer than the other lead.  In the photo above, the positive lead is indicated by a + which is also marked on the PCB.  Also, if you look carefully on the lens, you will see the negative lead has a flattened edge.  For all the LEDs, the positive lead is furthest from the edge of the PCB, and the flattened edge is on the side of the edge of the PCB.

![IMG_0167](https://user-images.githubusercontent.com/25288070/228095662-ca14f62e-3c48-489f-858f-1ab0b6bf54cf.jpeg)

## Initial Testing

## Video

Here is a [video of this part of the step](https://villanova.zoom.us/rec/play/3-DdFwgPFZjLZwjuYrTQP_HStizcHzzH9yYHXvjOaxRKmxLPw95jZ23vHfz3xeWaOtUg42bv7c91OnuJ.Vi59ol5AnbasZrz6?autoplay=true&startTime=1680104196000)

Now the board can be powered up via the Pico micro USB and tested.  To do these tests, the Raspberry Pi Pico needs to have the software already installed.  If it is programmed, when you power it up, after about twenty seconds, the green LED on the Pico should flash a Morse Code message.  If your Pico hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

Plug in the Pico board and connect the micro USB cable to the Pico and to a computer or USB plug to power the board.  You will see the red LED immediately illuminate, then the green LED after a few seconds along with the green LED on the Pico.  After about 30 seconds, the blue LED should flash a few times then go on and off slowly.  

![IMG_0232](https://user-images.githubusercontent.com/25288070/228587520-4fa90348-b778-48e1-a0a4-eb66cf41038b.jpg)

when the blue LED is illuminated the board is transmitting.  If you have a radio or SDR tuned to 434.9 MHz, you will hear the signal.

Now, unplug the micro USB cable from the Pico and plug the USB-C power supply into the USB-C connector on the top of the board.  If the power supply is plugged in and the switch on (see photo), you should see the same thing as before: You will see the red LED immediately illuminate, then the green LED after a few seconds along with the green LED on the Pico.  After about 30 seconds, the blue LED should flash a few times then go on and off slowly.  

![IMG_0231](https://user-images.githubusercontent.com/25288070/228589050-2d3f6a05-5954-4ce9-a377-04caca873ea9.jpg)

Next, plug in the RBF switch plug into the board, and all the LEDs should go out except for the red LED.

![IMG_0233](https://user-images.githubusercontent.com/25288070/228589253-19ceff25-23a7-443f-8e6c-da52bd5de6df.jpg)

## Finish Through Hole Soldering

Then solder the rest of the through hole components including:

- Stacking GPIO header J1 (mounted on the bottom of the PCB)
- Female socket 1x8 right angle J4 (mounted on the bottom of the PCB)
- Female socket 1x8 for the BME280 J3
- Female socket 1x4 for the MPU6050 J2

Start with the two components installed on the bottom of the PCB: the Stacking GPIO header J1 and the female socket 1x8 right angle connector J4:

![IMG_0171](https://user-images.githubusercontent.com/25288070/228096028-d29d980c-3c3e-4b5f-88e2-14d5bf837b9c.jpeg)

![IMG_0172](https://user-images.githubusercontent.com/25288070/228096159-93261727-799c-4a25-ba96-b28b8f816e53.jpeg)

Then on the top of the PCB, install the 1x8 female socket J3 and the 1x4 female socket J2:

![IMG_0173](https://user-images.githubusercontent.com/25288070/228096207-f1ab3704-ae11-4808-b93c-ef940d1e92ee.jpeg)

![IMG_0174](https://user-images.githubusercontent.com/25288070/228096299-644c4524-31b9-465d-b673-187917ae2dd0.jpeg)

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



