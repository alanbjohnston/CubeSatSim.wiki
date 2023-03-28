# Building the CubeSatSim Pico SMD PCB Part 2

These are Part 2 of the instructions for building the Pico Board SMD board.

These instructions are for the through hole components after the all the SMD components have been installed and reflowed.

Here is the software for the CubeSatSim Pico: https://github.com/alanbjohnston/CubeSatSim/tree/pico/cubesatsim

# Pico Board PCB

These are the instructions for building the Pico board with SMD Components. These instructions apply to the v0.5s and v0.6s PCBs.

Here is the Pico PCB v0.5s:

<img width="704" alt="cubesatsim-pico-0 5s_top" src="https://user-images.githubusercontent.com/25288070/213924938-3af4d169-931c-4476-af21-29db1186cdee.png">

<img width="714" alt="cubesatsim-pico-0 5s_bottom" src="https://user-images.githubusercontent.com/25288070/213924942-9a4c473d-fc1d-4d4a-b704-eb0ad74c10cf.png">

The grey in the images indicates where solder paste is to be applied.  Note that the Pico processor U1 is mounted on sockets, not SMD soldered, so no paste is applied to these pins.

Here is the schematic: 

<img width="1096" alt="Screen Shot 2023-03-25 at 11 58 58 AM" src="https://user-images.githubusercontent.com/25288070/227728305-cc6ca97c-5ce6-4e19-80f4-a280a0718ebe.png">

Here is all the info on the Pico v0.6s PCB: [https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/pico/v0.6s](https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/pico/v0.6s)

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/rvRS_Z0eOeyjpSdyZb-7WAvGUWI90PJ1vCKSrS0Dk5GHbdslth4BG9R6i2JbOs2G-b5TYrrfFM6lYZn4.qE0nqLUXomWsXS8x?autoplay=true&startTime=1679928655000)

## Installing the Through-Hole Components

First, we will solder the essential through hole components and then test the board.  These components are:

![IMG_0165](https://user-images.githubusercontent.com/25288070/228094774-b2474960-6dc2-48a2-b044-0d7590ff3a84.jpeg)

- Red LED (LED5), Green LEDs (LED1 and LED3) and Blue LEDs (LED2 and LED4)
- Female sockets 1x20 for the Pico U1
- Switch S1

The female 1x20 sockets for the Raspberry Pi Pico need to be carefully soldered in so they have the right spacing. Otherwise, you won't be able to plug the Raspberry Pi Pico into it.  You can use the Pico itself to set the spacing by plugging it in at right angles as shown here:

![IMG_0168](https://user-images.githubusercontent.com/25288070/228094967-c05e7710-761a-4e47-9957-d30dab5d00b1.jpeg)

Next, install the LEDs, being careful not to mix up the colors.  The LEDs have a polarity which is indicated by the positive lead being longer than the other lead.  Also, if you look carefully on the lens, you will see the negative lead has a flattened edge.  For all the LEDs, the positive lead is furthest from the edge of the PCB, and the flattened edge is on the side of the edge of the PCB.

![IMG_0167](https://user-images.githubusercontent.com/25288070/228095662-ca14f62e-3c48-489f-858f-1ab0b6bf54cf.jpeg)

Now the board can be powered up via the Pico micro USB and tested.  You should see the red and green LEDs on, the blue LED come on when transmitting.

![IMG_6551](https://user-images.githubusercontent.com/25288070/213923492-d2d314e5-fa16-4d0c-b7a9-50ee9043d5b0.jpeg)

Note that if you have a Pico W, you will not see a green LED blinking on the Pico.

With power to the USB-C connector on the top, with the RBF 3.5mm plug installed, you should only see the red LED on:

![IMG_6554](https://user-images.githubusercontent.com/25288070/213923519-bbf6a6dd-34ad-421a-be05-2e3ecb5050d6.jpeg)

With the RBF plug removed, you should see all the LEDs as before:

![IMG_6553](https://user-images.githubusercontent.com/25288070/213923557-4891b26f-22ef-4765-8288-f2f81dd750ca.jpeg)

Then solder the rest of the through hole components including:

- Stacking GPIO header J1 (mounted on the bottom of the PCB)
- Female socket 1x8 right angle J4 (mounted on the bottom of the PCB)
- Female socket 1x8 for the BME280 J3
- Female socket 1x4 for the MPU6050 J2

Start with the two components installed on the bottom of the PCB: the Stacking GPIO header J1 and the female socket 1x8 right angle connector J4:


Then on the top of the PCB, install the 1x8 female socket J3 and the 1x4 female socket J2:



Retest all functionality after this.



