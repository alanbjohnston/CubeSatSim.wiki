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

Finally, solder the through hole components including:

![IMG_6538](https://user-images.githubusercontent.com/25288070/213923387-d6bcd444-cef2-4a45-8eec-e660bb8131e8.jpeg)

- Red, Green and Blue LEDs: LED5, LED3, LED2, LED1, LED 4.
- Stacking GPIO header J1 (mounted on the bottom of the PCB)
- Female sockets 1x20 for the Pico U1
- Female socket 1x8 for the BME280 J3
- Female socket 1x4 for the MPU6050 J2
- Switch S1
- RBF Switch X1
- Female socket 1x8 right angle J4 (mounted on the bottom of the PCB)



I'd recommend installing all the parts *except* J1 the stacking GPIO header.  Then the board can be powered up via the Pico micro USB and tested.  You should see the red and green LEDs on, the blue LED come on when transmitting.

![IMG_6551](https://user-images.githubusercontent.com/25288070/213923492-d2d314e5-fa16-4d0c-b7a9-50ee9043d5b0.jpeg)

Note that if you have a Pico W, you will not see a green LED blinking on the Pico.

With power to the USB-C connector on the top, with the RBF 3.5mm plug installed, you should only see the red LED on:

![IMG_6554](https://user-images.githubusercontent.com/25288070/213923519-bbf6a6dd-34ad-421a-be05-2e3ecb5050d6.jpeg)

With the RBF plug removed, you should see all the LEDs as before:

![IMG_6553](https://user-images.githubusercontent.com/25288070/213923557-4891b26f-22ef-4765-8288-f2f81dd750ca.jpeg)

Then solder J1 the GPIO stacking header so it is ready to plug into the other boards.

Retest all functionality after installing J1.



