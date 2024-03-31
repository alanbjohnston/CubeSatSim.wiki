# Step 1: Building the CubeSatSim STEM Payload SMT Part 1

These are the instructions for building the STEM Payload Board and Solar Board as full Surface Mount Device (SMD) Boards

Here's what the board looks like when finished:

![IMG_6100](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8b101808-afd1-49a3-b470-d01ffcf70a57)

# STEM Payload PCB

These are the instructions for building the v1.3.2b STEM Payload board with SMT Components. 

Here's the v1.3.2.1 PCB:

![cubesatsim-STEM-b1 3 2b_top](https://github.com/alanbjohnston/CubeSatSim/blob/beta/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2.1_top.png?raw=true)

![cubesatsim-STEM-b1 3 2b_bottom](https://github.com/alanbjohnston/CubeSatSim/blob/beta/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2.1_bottom.png?raw=true)

## Schematic

Here's the schematic for the v1.3.2.1 STEM Payload board for reference:

<img width="1013" alt="Screenshot 2024-03-29 at 2 28 03 PM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/48740f10-acb8-4c58-bb6b-ee1195b2759a">

https://github.com/alanbjohnston/CubeSatSim/blob/1879cfcc7c7107f493e8788ce71393240aeb0311/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2.1_schematic.pdf

## Video

Here is a video of this step.

## Assembly

The optional SMT component D11 is not mounted, so you don't need to apply solder paste to these pads.  If you do, it doesn't really matter.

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

The best way to do SMT soldering is to use solder paste with a stencil and run the board through a reflow oven.  The instructions here will cover this approach.

## Stencil

Start with your SMT stencil setup.  You will need three blank PCBs of the same thickness, a backing board, the metal stencil, and some tape to secure it all together:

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

The polarity of diode D7 is indicated by a white line on the component:

![IMG_6486](https://user-images.githubusercontent.com/25288070/213922302-85019d00-3656-4435-b6e6-3d12dd019638.jpeg)

Here's how it looks mounted on the PCB:

![IMG_6489](https://user-images.githubusercontent.com/25288070/213922313-3c551d8a-8ee9-481f-a67b-863033371308.jpeg)

The polarity of diodes D5 and D6 is indicated by a white line on the component:

![IMG_6490](https://user-images.githubusercontent.com/25288070/213921951-a7a7325d-b432-419c-8373-5da89a1b59fb.jpeg)

Here's how they look installed on the PCB:

![IMG_6498](https://user-images.githubusercontent.com/25288070/213922071-3a8f142d-8377-4256-ba91-99a16241e001.jpeg)

![IMG_6491](https://user-images.githubusercontent.com/25288070/213922227-f3e088fb-523d-4106-827c-bb5ddbb5d34e.jpg)

The capacitor C7 has a polarity indicated by a bar on the component which is the plus side.  

![213922507-d444facd-d9db-4ec7-bf5b-32d6a301857f](https://user-images.githubusercontent.com/25288070/229363073-875b330f-d24b-4be0-8974-f74005474721.jpeg)

The PCB has a + labeled, so the plus side with bar should be down:

<img width="852" alt="Screen Shot 2023-04-02 at 11 28 09 AM" src="https://user-images.githubusercontent.com/25288070/229362855-587738de-4431-46e8-919b-3975237667f2.png">

The SR_FRS FM Module U6 is difficult to handle since it is too large for tweezers.  Also, try to align the pins with the pads.  When mounted, it looks like:

![IMG_6519](https://user-images.githubusercontent.com/25288070/213923055-ee014791-2303-4ee7-a5b0-2d519feb139b.jpeg)

Here is the complete board before going through the Reflow oven:

![IMG_6015](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/cf1ace26-7fd3-4b2e-9a26-e0942439ec8d)

Here is the board after running through the reflow oven:

![IMG_6016](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/0a47a712-c21a-4fed-beab-5af6829482bd)

After the reflow oven, the board is ready to have the through hole components installed.

The next step is the [STEM Payload PCB Through Hole Soldering in V2 STEM Payload SMT 2](V2-STEM-Payload-2)
