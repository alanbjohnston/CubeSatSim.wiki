## Building the CubeSatSim Solar SMD PCB


These are the instructions for building the Solar board with SMD Components. These instructions apply to the v0.3s and v0.4s PCBs.

Here is the Solar PCB v0.4s:

<img width="671" alt="cubesatsim-solar-0 4s_top" src="https://user-images.githubusercontent.com/25288070/227728427-780761f8-ff49-4be6-8a72-c97d9a559e0b.png">

<img width="684" alt="cubesatsim-solar-0 4s_bottom" src="https://user-images.githubusercontent.com/25288070/227728428-16f96cb3-1da5-4692-9645-fc1b8dbaba3f.png">

Here's the schematic:
<img width="1038" alt="Screen Shot 2023-03-25 at 12 04 06 PM" src="https://user-images.githubusercontent.com/25288070/227728530-abbd662e-e0fe-4ad1-8023-cd0a290e4416.png">

Here's all the info on the Solar v0.4s PCB: https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/solar/v0.4s

## Assembly

The best way to do SMD soldering is to use solder paste with a stencil and run the board through a reflow oven.  The instructions here will cover this approach.

Start with the stencil and apply solder paste:

![IMG_6618](https://user-images.githubusercontent.com/25288070/213924212-9ffad8f0-587e-40c7-8c77-72ccfde18e54.jpeg)

Note that the rest of the photos show the v0.3s version of the PCB, which is slightly different.

![IMG_6620](https://user-images.githubusercontent.com/25288070/213924232-6d6c3675-7bf3-4fcd-8b85-48bea9532662.jpeg)

Here's how the board looks with solder paste applied:
![IMG_6625](https://user-images.githubusercontent.com/25288070/213924256-06a1b0d5-50f7-4757-8f9c-c5f318bdc833.jpeg)

Resistors and capacitors on the board do not have any polarity.

The diodes have a bar to indicate polarity:

![IMG_6626](https://user-images.githubusercontent.com/25288070/213924300-9823f1cd-09ca-40e8-9639-9392f64988e2.jpeg)

Here's how they look installed with correct polarity:

![IMG_6627](https://user-images.githubusercontent.com/25288070/213924319-ac8b97bf-bcd1-4eb5-b63b-f81306d8f961.jpeg)

The INA219 ICs have a bar to indicate the side with pin 1:

![IMG_6629 2](https://user-images.githubusercontent.com/25288070/213924470-481dd75f-313c-4214-803b-45ee89bb46a2.jpg)

The PCB also has a bar to indicate pin 1, for example here:

![IMG_6630](https://user-images.githubusercontent.com/25288070/213924523-9c87bc6e-2bb3-4eca-9f7b-5eb32252059f.jpeg)

Here's how all the ICs look installed:

![IMG_6636](https://user-images.githubusercontent.com/25288070/213924539-66e72cdd-4768-4624-baac-0de93c7f3460.jpeg)

Here's all the components before going through the reflow oven:

![IMG_6639](https://user-images.githubusercontent.com/25288070/213924561-361746a8-6ace-4985-b453-0de72541f920.jpeg)

Next solder the Through-Hole components:

![IMG_6646](https://user-images.githubusercontent.com/25288070/213924708-67c8c7f5-dae2-492b-861d-05a04786b4e8.jpg)

- Stacking GPIO header J1 (mounted on the bottom of the PCB)
- JST 2.0 connectors JP1 - JP6, JP10 - JP15 

Here's how the board looks finished:

![IMG_6648](https://user-images.githubusercontent.com/25288070/213924803-69d46e40-c5da-4cf1-af87-896ffb378831.jpg)
