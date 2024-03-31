# Step 5: Battery Board 

These instructions are to build and test the Battery board version v1.3.2.1.

![IMG_5695](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c4410a8e-09fc-4c3a-948d-28c0afd5b497)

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

## Video

Here is a [video of this step](https://villanova.zoom.us/rec/play/uGsTsKK9oBwnv5tTgicE2Hr9heWTZFQRsTdmqi6teJKdVNaeWxu746AqruP7Lp_2lBIF6BMKfvJuJ6yo.Ez0VckQXLCbhL7Oq?autoplay=true&startTime=1706199108000). 

## Assembly

The Battery Board stacks on top of the Pi Zero and under the STEM Payload Board. 

## SMT Steps

Start by mounting U2, R1, and C1 SMT components.

Apply solder paste using the stencil, then mount the components with tweezers.  Note the orientation of U2, with the pin one strip facing up.

![IMG_6722](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/2ec94eb5-5458-4f3f-b759-b2c6a2108e6b)

Run the board through the Reflow Oven on Wave 2.

After it cools down, continue with the Through Hole Steps.

## Through Hole Steps

You will need the following parts to make the Battery board as described in the BOM https://cubesatsim.org/bom-beta:

- Battery PCB with SMT parts installed
- Stacking GPIO header J1
- Three Nickel Metal Hydride (NiMH) cells (AA size) 
- Battery holders (AA size) BT1 and BT2
- JST 2.0 jumper cable
- JST 2.0 connector JP1
- Two small zip ties

The parts are shown here:

![298787369-d94a38ba-1dd8-4a4b-ac13-038caddb45e5](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/35f59425-e4c5-48c8-a281-d834e1da6e81)

Flip the PCB upside down and mount the stacking GPIO header J1 on the bottom of the PCB:

![IMG_6727](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/4225e6e1-871c-46f4-bbef-c95caadcbb72)

Insert it on the bottom as shown:

![IMG_6728](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/0d58f8b6-1c75-464a-b9e3-46947baa75ec)

Flip the PCB to the top.  Solder one pin on either side, using the pad next to each pin to heat both the pin and the pad.

Make sure the GPIO header is fully inserted and straight and on the correct side:

![IMG_5670](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/46882d76-f198-4279-930d-99a519d37c26)

Only solder six pins on either side, as shown in the next photo.  

![IMG_6721](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/522dd28a-f201-4a57-8bd6-f7bfb7a6274f)

On the top of the PCB, mount the battery holder BT1 and battery holder BT2:

![298787589-76c0a8c9-bb2c-481f-8d56-80dff97b3a0d](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/279f7136-4fc9-4e11-87e1-0f5dfc50f886)

There is a small tab on the bottom of the battery holders that fits in a hole in the PCB - make sure it is inserted so the battery polarity is correct and the holder is flat against the PCB.

Also, the dual battery holder BT2 is a little close to the standoff hole on the bottom left of the PCB, as this photo shows:

![IMG_5648](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/084af3e8-6cb2-4a19-9bf5-c89e8f791500)

![IMG_5696](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8e773dda-36d0-44dc-b100-03f04e234904)

Here's how it looks with both battery holders soldered in:

![IMG_5655](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d777d776-aea7-4633-b4d3-a907515634cf)

Next, on the top of the PCB, insert the JST connector JP1. 

![IMG_5672](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c8b2bfac-62a6-4f6f-ad62-0af8980d8053)

Make sure the slot is facing the edge of the PCB and hold in place with blue putty:

![IMG_5673](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/3bb679af-099e-44e5-a54d-c1e96e4c29ba)

Solder the pins on the other side.

Here's how it looks from the side:

![IMG_5676](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/aef78a72-ee7c-493f-a684-eca1ce1637e1)

Insert the batteries, paying attention to the polarity as marked on the battery holders.

It is a good idea to test your battery polarity using a voltmeter.  Use the BAT+ (J1) and BAT- (J2) test points on the board, being very careful not to short them together:

![IMG_5691](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/745f7f42-07aa-4718-adae-ef787ec02a04)

If you read a positive voltage in the range 3V - 4.5V, your Battery board is "nominal" and ready to be used.  If you get a negative voltage, check that the red and black test leads are plugged into the positive and common inputs on your meter, or that your batteries aren't inserted backwards.

The batteries can secured with zip ties:

![IMG_5677](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/e2af4b4d-2e60-42ef-bfd0-5d2ff71534e1)

The two zip ties are inserted through the holes as shown:

![IMG_5678](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/682db57b-f21d-45e8-9096-a320e1916b0d)

Close the zip ties, tighten, and cut off the excess:
![IMG_5679](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/be313fa1-324f-4400-a546-2f7fafec85d5)

Here's how it looks on the bottom:

![IMG_5680](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/19dd9972-4dd2-439f-9e6d-c6992b2749c3)


Here's how the completed board looks with the JST jumper wire connected to the JST connector:

![IMG_5695](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c4410a8e-09fc-4c3a-948d-28c0afd5b497)

The next step is to [assemble the Solar Board](v1.3.2-6.-Solar-Board).
