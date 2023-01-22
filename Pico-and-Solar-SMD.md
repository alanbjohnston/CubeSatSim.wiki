# Building the CubeSatSim Pico and Solar SMD

These are the instructions for building the Pico Board and Solar Board as full Surface Mount Device (SMD) Boards

Here is the software for the CubeSatSim Pico: https://github.com/alanbjohnston/CubeSatSim/tree/pico/cubesatsim

# Pico Board v0.5s

These are the instructions for building the Pico v0.5s board SMD Components.

You will need these tools:

- Safety glasses (to protect eyes while soldering or trimming leads) 
- Solder Rework Station (a fine tip soldering iron and a hot air wand)
- Fine solder
- Solder paste
- Reflow oven
- Flux pen
- Tweezers
- Needle nose pliers (to bend leads and hold parts)

## Assembly

The best way to do SMD soldering is to use solder paste with a stencil and run the board through a reflow oven.  The instructions here will cover this approach.

An alternative approach is to solder each component individually with an iron or hot air.  This approach is covered here for the v0.2 PCB: [Pico v0.2 SMD Instructions](Pico-v0.2-SMD-Instructions)

## Stencil

Start with your SMD stencil setup.  You will need three blank PCBs of the same thickness, a backing board, the metal stencil, and some tape to secure it all together:

![IMG_6479](https://user-images.githubusercontent.com/25288070/213921700-38cea650-30fc-4468-9cd2-64ebf6f6d630.jpeg)

The PCB should slide in securely but not be loose.  When the stencil is laid on top, you should only see the PCB pads.  Apply the solder paste to the stencil and spread.

![IMG_6480](https://user-images.githubusercontent.com/25288070/213921771-1649a623-40bb-4363-b075-3b8936a9bfea.jpeg)

Spread until all pads are evenly filled:

![IMG_6481](https://user-images.githubusercontent.com/25288070/213921801-66defe05-f5af-441a-bef1-5c4c6ac26a13.jpeg)

Open the stencil and remove the PCB:

![IMG_6482](https://user-images.githubusercontent.com/25288070/213921835-974f73fa-7b72-423a-8056-be39ac2fc260.jpeg)

## Mounting Components

The components can be mounted in any order.  Sometimes it is easier to attach the PCB to cardboard or a board so you don't have to touch the PCB to move it around.

Check resistor values before mounting and double check with a meter if you are unsure.

Some of the components have a polarity - those components will be shown here.

The polarity of diode D8 is indicated by a white line on the component:

![IMG_6486](https://user-images.githubusercontent.com/25288070/213922302-85019d00-3656-4435-b6e6-3d12dd019638.jpeg)

Here's how it looks mounted on the PCB:

![IMG_6489](https://user-images.githubusercontent.com/25288070/213922313-3c551d8a-8ee9-481f-a67b-863033371308.jpeg)

The polarity of diodes D2 and D10 is indicated by a white line on the component:

![IMG_6490](https://user-images.githubusercontent.com/25288070/213921951-a7a7325d-b432-419c-8373-5da89a1b59fb.jpeg)

Here's how they look installed on the PCB:

![IMG_6498](https://user-images.githubusercontent.com/25288070/213922071-3a8f142d-8377-4256-ba91-99a16241e001.jpeg)

![IMG_6491](https://user-images.githubusercontent.com/25288070/213922227-f3e088fb-523d-4106-827c-bb5ddbb5d34e.jpg)

