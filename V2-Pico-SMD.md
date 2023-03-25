# Building the CubeSatSim Pico SMD PCB

These are the instructions for building the Pico Board and Solar Board as full Surface Mount Device (SMD) Boards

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

The optional SMD components D5, J12, and LED6 - LED10 are not mounted, so no paste is applied to these pads.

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

Resistors do not have a polarity. Check resistor values before mounting and double check with a meter if you are unsure.

All capacitors except one do not have a polarity.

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

The polarity of the chip antenna E1 is indicated by the writing on it.  The side closest to the Y of YAGEO should be on the left as shown here:

![IMG_6503](https://user-images.githubusercontent.com/25288070/213922428-bfc6cc80-0005-4d58-9ed9-fc9740418c62.jpeg)

The capacitor C2 has a polarity indicated by a bar on the component:

![IMG_6504](https://user-images.githubusercontent.com/25288070/213922507-d444facd-d9db-4ec7-bf5b-32d6a301857f.jpeg)

The bar should face up on the PCB as shown here:

![IMG_6506](https://user-images.githubusercontent.com/25288070/213922580-9a8aa320-a947-4980-91fa-ed4eee5b2537.jpeg)

The crystal Y1 has one pad which is notched as you can see from this view of the bottom:

![IMG_6508](https://user-images.githubusercontent.com/25288070/213922637-40cdb9ea-db99-4620-a9e1-e548bf56e08b.jpeg)

If you flip it upside down, it looks like this:

![IMG_6509](https://user-images.githubusercontent.com/25288070/213922656-fe76e0d7-f3cc-454a-b6ee-b58d85b94a37.jpeg)

It then mounts on the PCB like this:

![IMG_6510](https://user-images.githubusercontent.com/25288070/213922678-a9276164-2464-4f28-9b52-ffc808069b73.jpeg)

The SAW BPF also has one pad which is larger than the others:

![IMG_6512](https://user-images.githubusercontent.com/25288070/213922698-a79ec3f1-e27c-4a9b-8680-07c12287b565.jpeg)

If you flip it over, it looks like this:

![IMG_6513](https://user-images.githubusercontent.com/25288070/213922940-76744eda-8868-4805-8a76-a32601a8e126.jpeg)

Here's how it looks installed:

![IMG_6514](https://user-images.githubusercontent.com/25288070/213922965-5d961fa0-7d33-49f1-ad41-30aa95c14058.jpeg)

The clockgen IC U10 has a dot marking pin one, which should be down and to the right:

![IMG_6515](https://user-images.githubusercontent.com/25288070/213923001-f2c880fb-a258-4e46-aefc-420a92d96545.jpeg)

Be careful not to use too much solder paste otherwise the pins will be bridged. Here is how it looks installed:

![IMG_6517](https://user-images.githubusercontent.com/25288070/213923012-74d40c29-8ad9-459d-b39f-62c2ccef2031.jpeg)

The SR_FRS FM Module U6 is difficult to handle since it is too large for tweezers.  Also, try to align the pins with the pads.  When mounted, it looks like:

![IMG_6519](https://user-images.githubusercontent.com/25288070/213923055-ee014791-2303-4ee7-a5b0-2d519feb139b.jpeg)

Here is the complete board:

![IMG_6520](https://user-images.githubusercontent.com/25288070/213923126-4717ceb7-3241-409e-9f6f-786b760aa11c.jpeg)

Here is the board after running through the reflow oven:

![IMG_6523](https://user-images.githubusercontent.com/25288070/213923164-ab163e6b-8b09-4cdc-bb6c-dc18cae1cb28.jpeg)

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


