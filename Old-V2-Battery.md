# Step 5: Battery Board 

These instructions are to build and test the Battery board version v2.

![battery-smd](https://github.com/user-attachments/assets/9fd818a4-f421-41d4-83e2-b6806a4d035b)

Here is the PCB top and bottom:

<img width="712" alt="Screenshot 2024-01-15 at 4 28 38 PM" src="https://github.com/alanbjohnston/CubeSatSim/blob/7bdc7b40408baa588a83d360d2112190a803403d/hardware/beta-v1.3.2/cubesatsim-battery-b1.3.2.1b_top.png">

<img width="708" alt="Screenshot 2024-01-15 at 4 28 45 PM" src="https://github.com/alanbjohnston/CubeSatSim/blob/7bdc7b40408baa588a83d360d2112190a803403d/hardware/beta-v1.3.2/cubesatsim-battery-b1.3.2.1b_bottom.png">

Here is the schematic

<img width="1012" alt="Screenshot 2024-01-23 at 1 18 37 PM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c799e54d-9be0-4501-8a5c-b5c87acad45a">

https://github.com/alanbjohnston/CubeSatSim/blob/beta/hardware/beta-v1.3.2/cubesatsim-battery-b1.3.2.1_schematic.pdf

Here is the board with the top on the left with the AMSAT logo and the bottom on the right:

![IMG_5756](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b05f8c73-1418-4a2d-a1fe-a9fdc0ee99ee)

You will need these tools:

- Safety glasses (to protect eyes while soldering or trimming leads) 
- Soldering iron and solder (I use lead-free solder, but leaded solder is easier to work with)
- Liquid flux, either in a bottle or pen

Other tools that are helpful:
- Multimeter (to read battery voltage)
- [Blue mounting putty](https://www.amazon.com/Loctite-Fun-Tak-Mounting-2-Ounce-1087306/dp/B001F57ZPW/ref=sr_1_5_pp?crid=16JRC8JX6P0SD&keywords=blue%2Bputty&qid=1704722289&sprefix=blue%2B%2Caps%2C1090&sr=8-5&th=1)(to hold components in place while soldering) 

## Checklist

The BOM has a sheet "By Steps" which lists the parts needed for each step in order. https://docs.google.com/spreadsheets/d/1Ta5UaJcinGozcheROrkfwXdGSDUZrXvQ1_nbIBdIIOY/edit?usp=sharing If you have a Google account, you can make a copy of this spreadsheet ("File" then "Make a Copy") and check off each part as you install it.

For example, here is the checklist of the through hole parts for this step:

![299086503-62c512fd-9211-4f0b-8740-caf6f04b5348](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/ac5b7d86-b32b-4e5e-bae8-76357290ba87)

# Battery Board Instructions

## Assembly

The Battery Board stacks on top of the Pi Zero and under the Main Board. 

## SMT Steps

Start by mounting U2, R1, and C1 SMT components.

Apply solder paste using the stencil, then mount the components with tweezers.  Note the orientation of U2, with the pin one strip facing up.

![IMG_6722](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/2ec94eb5-5458-4f3f-b759-b2c6a2108e6b)

Run the board through the Reflow Oven on Wave 2.

After it cools down, continue with the Through Hole Steps.

## Through Hole Steps

You will need the following parts to make the Battery board as described in the BOM https://cubesatsim.org/bom:

- Battery PCB
- Stacking GPIO header J1
- Three Nickel Metal Hydride (NiMH) cells (AA size) 
- Battery holders (AA size) BT1 and BT2
- INA219 blue voltage and current sensor board U1
- JST 2.0 jumper cable
- JST 2.0 connector JP1
- Two small zip ties

The parts are shown here:

![smd-parts](https://github.com/user-attachments/assets/61d347cb-4b80-4925-91d7-18b1b780a8ff)

On the top of the PCB, apply liquid flux to the six pads for the battery holders:

![Battery](https://cubesatsim.org/v2/battery/IMG_0927.jpg)

Then mount the battery holder BT1. There is a small tab on the bottom of the battery holders that fits in a hole in the PCB - make sure it is inserted so the battery polarity is correct and the holder is flat against the PCB.  Apply more liquid flux on part:

![Battery](https://cubesatsim.org/v2/battery/IMG_0928.jpg) 

When soldering, make sure you apply some heat to the PCB, not just the part.  This will ensure that the solder flows around and under the part

![Battery](https://cubesatsim.org/v2/battery/IMG_0931.jpg)

Here's how it looks when the pad is soldered:

![Battery](https://cubesatsim.org/v2/battery/IMG_0934.jpg)

Solder the other pad (note this part is a little crooked):

![Battery](https://cubesatsim.org/v2/battery/IMG_0936.jpg)

Then mount battery holder BT2:

![Battery](https://cubesatsim.org/v2/battery/IMG_0938.jpg)

Here's how it looks with both battery holders soldered in:

![IMG_5655](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d777d776-aea7-4633-b4d3-a907515634cf)

Next, on the top of the PCB, insert the JST connector JP1. 

![IMG_5672](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c8b2bfac-62a6-4f6f-ad62-0af8980d8053)

Make sure the slot is facing the edge of the PCB and hold in place with blue putty:

![IMG_5673](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/3bb679af-099e-44e5-a54d-c1e96e4c29ba)

Solder the pins on the other side.

The three NiMH batteries can be inserted and held in place with the clips or zip ties.

![Battery](https://cubesatsim.org/v2/battery/IMG_0975.jpeg)

First plug in the batteries, paying attention to the polarity:

![Battery](https://cubesatsim.org/v2/battery/IMG_0976.jpeg)

It is a good idea to test your battery polarity using a voltmeter.  Use the BAT+ (J1) and BAT- (J2) test points on the board, being very careful not to short them together:

![Battery](https://cubesatsim.org/v2/battery/IMG_0982.jpeg)

If you read a positive voltage in the range 3V - 4.5V, your Battery board is "nominal" and ready to be used.  If you get a negative voltage, check that the red and black test leads are plugged into the positive and common inputs on your meter, or that your batteries aren't inserted backwards.

Secure the batteries with the clips.  The clips need to be pushed down quite hard to get them to lock.  This clip is not locked:

![Battery](https://cubesatsim.org/v2/battery/IMG_0983.jpeg)

These clips are locked:

![clips](https://github.com/user-attachments/assets/4e4d35f1-072a-4ebd-9a6f-b3c7200e252d)

Here's how the completed board looks with the JST jumper wire connected to the JST connector:

![battery-smd](https://github.com/user-attachments/assets/a1dcd5cf-8b57-40c6-b624-e849e9fa4796)

The battery board is complete and ready for Flat Sat Testing.
