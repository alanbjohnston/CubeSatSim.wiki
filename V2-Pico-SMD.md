# Building the CubeSatSim Pico SMD PCB

These are the instructions for building the Pico Board and Solar Board as full Surface Mount Device (SMD) Boards

# Pico Board PCB

These are the instructions for building the Pico board with SMD Components. These instructions apply to the v0.5s and v0.6s PCBs.

Here is the Pico PCB v0.6s:

<img width="716" alt="cubesatsim-pico-0 6s_top" src="https://user-images.githubusercontent.com/25288070/229362173-89267ea1-1788-4a97-8233-af4c5b8a2a67.png">

<img width="715" alt="cubesatsim-pico-0 6s_bottom" src="https://user-images.githubusercontent.com/25288070/229362178-ba86a957-8dbc-4f46-a485-278b5815080b.png">


The grey in the images indicates where solder paste is to be applied.  Note that the Pico processor U1 is mounted on sockets, not SMD soldered, so no paste is applied to these pins.

Here is the schematic: 

<img width="1096" alt="Screen Shot 2023-03-25 at 11 58 58 AM" src="https://user-images.githubusercontent.com/25288070/227728305-cc6ca97c-5ce6-4e19-80f4-a280a0718ebe.png">

Here is all the info on the Pico v0.6s PCB: [https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/pico/v0.6s](https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/pico/v0.6s)

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/-fG2MGXcwVvf2zT6xhTBYu9PqX2ZqKwrI__gVLxOHZU2_LMdVA0eHEwKDQbbvhLeHqHdlYSZBihuBye4.l3KM6oorCdzqLSfs?autoplay=true&startTime=1679669513000)

## Assembly

The optional SMD components D4, E1, R28, and LED6 - LED10 are not mounted, so you don't need to apply solder paste to these pads.  If you do, it doesn't really matter.

## Changes to the Board

This a Beta PCB so there are some changes and corrections.  They are:

* In place of diode D12, we will install a 0 Ohm resistor (0R)
* The polarity of capacitor C3 is printed backwards on the PCB.  The + side should be down, not up.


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

Note that in place of diode D12 a zero Ohm resistor (0R) should be installed.

![IMG_0408](https://user-images.githubusercontent.com/25288070/231242122-96dec48d-f3d5-4075-b440-7ebbfcadc5d2.jpg)

The capacitor C2 has a polarity indicated by a bar on the component which is the plus side.  

![213922507-d444facd-d9db-4ec7-bf5b-32d6a301857f](https://user-images.githubusercontent.com/25288070/229363073-875b330f-d24b-4be0-8974-f74005474721.jpeg)

The PCB has the + incorrectly labeled, so the plus side with bar should be down instead of up as shown here:

<img width="852" alt="Screen Shot 2023-04-02 at 11 28 09 AM" src="https://user-images.githubusercontent.com/25288070/229362855-587738de-4431-46e8-919b-3975237667f2.png">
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

Here's how it looks installed (note this shows a chip antenna E1 which can be used in place of the tape measure or SMA antenna):

![IMG_6514](https://user-images.githubusercontent.com/25288070/213922965-5d961fa0-7d33-49f1-ad41-30aa95c14058.jpeg)

The clockgen IC U10 has a dot marking pin one, which should be down and to the right:

![IMG_6515](https://user-images.githubusercontent.com/25288070/213923001-f2c880fb-a258-4e46-aefc-420a92d96545.jpeg)

Be careful not to use too much solder paste otherwise the pins will be bridged. Here is how it looks installed:

![IMG_6517](https://user-images.githubusercontent.com/25288070/213923012-74d40c29-8ad9-459d-b39f-62c2ccef2031.jpeg)

The SR_FRS FM Module U6 is difficult to handle since it is too large for tweezers.  Also, try to align the pins with the pads.  When mounted, it looks like:

![IMG_6519](https://user-images.githubusercontent.com/25288070/213923055-ee014791-2303-4ee7-a5b0-2d519feb139b.jpeg)

Here is the complete board (note that this shows the chip antenna E1 which can be used in place of the SMA antenna or tape measure antenna:

![IMG_6520](https://user-images.githubusercontent.com/25288070/213923126-4717ceb7-3241-409e-9f6f-786b760aa11c.jpeg)

Here is the board after running through the reflow oven:

![IMG_6523](https://user-images.githubusercontent.com/25288070/213923164-ab163e6b-8b09-4cdc-bb6c-dc18cae1cb28.jpeg)

After the reflow oven, the board is ready to have the through hole components installed.

The next step is the [Pico PCB Through Hole Soldering in V2 Pico SMD 2](V2-Pico-SMD-2)
