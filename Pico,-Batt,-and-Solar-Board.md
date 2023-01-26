# Building the CubeSatSim Pico

These are the instructions for building the Pico Board, Batt Board, and Solar Board.

Here is the software for the CubeSatSim Pico: https://github.com/alanbjohnston/CubeSatSim/tree/pico/cubesatsim

# Pico Board v0.4

These are the instructions for building the Pico v0.4 board.

You will need these tools:

- Safety glasses (to protect eyes while soldering or trimming leads) 
- Soldering iron with fine tip and very thin solder (I use lead-free solder, but leaded solder is easier to work with)
- Flux pen
- Tweezers
- Needle nose pliers (to bend leads and hold parts)
- Side cutters (to trim leads)

Other tools that are helpful:
- Blue mounting putty (to hold components in place while soldering)

## Assembly

Here is the Pico v0.4 PCB:

<img width="594" alt="cubesatsim-pico-0 5_top" src="https://user-images.githubusercontent.com/25288070/213925403-4e13e51a-3fba-402c-8175-15791d8c8063.png">

<img width="597" alt="cubesatsim-pico-0 5_bottom" src="https://user-images.githubusercontent.com/25288070/213925405-5936b05a-d34e-4825-8165-32f015fc9f75.png">

Here is the schematic: 

<img width="1094" alt="Screen Shot 2022-11-19 at 2 20 30 PM" src="https://user-images.githubusercontent.com/25288070/202867885-e3e1cf56-12b5-48e0-a8a0-3087bca3ff83.png">

https://github.com/alanbjohnston/CubeSatSim/blob/pico/hardware/pico/v0.4/cubesatsim-pico-0.4_schematic.pdf

Before soldering the through-hole parts, the SMD parts such as the  SAW filter, SR_FRS transmitter, USB-C, and clockgen components need to be mounted. 

The instructions for this are here: [Pico v0.2 SMD Instructions](Pico-v0.2-SMD-Instructions)

The v0.4 board with all the SMD parts installed looks like this:

![PCB_SMD_v0 4](https://user-images.githubusercontent.com/25288070/202867775-0aeb7fa4-abec-454e-935a-7f34c4969032.jpg)

## Through Hole Parts

First, solder the three integrated circuits (IC) U2, U4, and U8:

![IMG_5351](https://user-images.githubusercontent.com/25288070/213874854-b2d16695-e20d-492f-b2e9-e94258940863.jpeg)

You will need to bend the pins slightly to insert them in the PCB.  Pay attention to the "dot" on the IC that marks pin 1, and make sure it is in the upper left when the board is in this position.

![IMG_5352](https://user-images.githubusercontent.com/25288070/213874866-993d80ae-41b6-4bb4-b61b-7a5a8f4dc4c0.jpeg)

Solder only one pin on each IC, then double check the pin 1 mark and the IC is inserted correctly before soldering the rest of the pins.

![IMG_5353](https://user-images.githubusercontent.com/25288070/213874887-dae397f2-866a-4a86-a4d1-d41f5d4a39ef.jpeg)

Now, if the Si5351 clockgen IC U10 SMD component is not installed, solder the Adafruit Si5351 breakout board using a female socket J6:

![IMG_5358](https://user-images.githubusercontent.com/25288070/213874911-67d1eb8a-5fcb-4fa2-9fc8-bb876841bcfc.jpeg)

Solder the 1x7 pin female socket, the insert the 1x7 male pin header and solder onto the Si5351 board

![IMG_5362](https://user-images.githubusercontent.com/25288070/213874967-4d3a2690-7831-49f0-b1fd-bd7d01a66d5c.jpeg)

Next, mount the 1x20 female sockets for the Pico U1.  NOTE: You can also solder the Pico directly onto the board if you are comfortable drag soldering SMD parts.

![IMG_5365](https://user-images.githubusercontent.com/25288070/213874995-209c969a-6961-4aa6-87c2-0b2516e0cfca.jpeg)

You can use the male pin headers to space and align the sockets for the Pico.  

![IMG_5366](https://user-images.githubusercontent.com/25288070/213875008-f5e1eb93-5222-49b6-8229-004d3f6fb6b9.jpeg)

Or, if you have a Pico with the male headers already soldered in (Pico H), you can plug in the Pico to set the socket spacing and alignment while you solder the first pins.  Solder one pin on each side of the socket, then check alignment before soldering the remaining pins.

![IMG_5367](https://user-images.githubusercontent.com/25288070/213875039-fd9cb799-c71f-40fe-9d75-9a4c7dbc0957.jpeg)

When finished, it will look like:

![IMG_5368](https://user-images.githubusercontent.com/25288070/213875054-03ea9432-8dc5-4ba3-aaa7-5fe045ecff98.jpeg)

For the antenna, either mount the 
* SMA connector, X11 (not shown)
* The chip antenna, E1, and a 0 Ohm jumper R28:

![IMG_6667](https://user-images.githubusercontent.com/25288070/213877750-cb3221f2-596b-4166-a027-acba35adfaa0.jpeg)

* Or cut a length of tape measure to be 1/4 wavelength of 434.9 MHz (shown here)

![IMG_5370](https://user-images.githubusercontent.com/25288070/213875079-22ab2973-1617-4797-87dc-00bba0caab91.jpeg)

Secure the tape measure antenna using the screw and the nut. The screw will cut threads as you turn it with pressure. Do not over tighten or the threads can get stripped.

![IMG_5371](https://user-images.githubusercontent.com/25288070/213875095-243461e3-352c-42b0-9261-5ddd2f912a5d.jpeg)

Next, install the stacking GPIO header J1:

![IMG_5372](https://user-images.githubusercontent.com/25288070/213877873-79e19a9e-1104-4452-baf4-e809970a7bc8.jpeg)

It is inserted on the bottom as shown here:

![IMG_5373](https://user-images.githubusercontent.com/25288070/213875115-79e4cef7-8235-4765-900e-7ef1daf0c092.jpeg)

Flip the PCB over and solder all 40 pins on the top, being careful not to let the solder climb up the pin.  

![IMG_5374](https://user-images.githubusercontent.com/25288070/213875126-e3c551be-df13-4780-80c6-420a805ead8c.jpeg)

Next, install the 68 Ohm 1/2 Watt resistors R26 and R31.  These resistors are fatter and longer than the other resistors since they have to attenuate the transmitter power. Also install the 180 Ohm R29.

![IMG_5377](https://user-images.githubusercontent.com/25288070/213875270-c44642c0-674d-471d-940b-ebd7e8172ffd.jpeg)

Solder one pin at a time on the bottom of the PCB and make sure they are inserted correctly.  Then solder the other pin and trim the excess leads with side cutters:

![IMG_5379](https://user-images.githubusercontent.com/25288070/213875312-ce770782-d39e-4e80-a82a-4f2ed73926f3.jpeg)


Here's how they look when they are installedL

![IMG_5380](https://user-images.githubusercontent.com/25288070/213875320-0c4d62cd-47f8-4c50-b87a-beb62599553b.jpeg)

![IMG_5381](https://user-images.githubusercontent.com/25288070/213875334-344b726a-a3fe-4701-a0d4-34291a14d83d.jpeg)

If the SMD resistors R2 and R10 are not installed, install the 1k resistors R1 and R9.  If the SMD resistors R23 and R25 are not installed, install the 4.7k resistors R20 and R22.

![IMG_5382](https://user-images.githubusercontent.com/25288070/213875352-e7a7a8a1-fbbd-4e01-b739-518b47fb0f9a.jpeg)

![IMG_5383](https://user-images.githubusercontent.com/25288070/213875361-7f5af794-a717-4098-8873-0afe20d239cb.jpeg)

The CubeSatSim can now be tested in the FSK and BPSK modes.  The Raspberry Pi Pico needs to be programmed first following these instructions:

1. Download the latest .UF2 file here: https://github.com/alanbjohnston/CubeSatSim/releases
2. Install it by following these steps:

* Plug your Raspberry Pi Pico into your computer using the micro USB port while holding down the BOOTSEL button (white button on the Pico). It should mount as a drive RPI-RP2.
* Drag the .UF2 file that you downloaded in step 1 to the Pico flash drive RPI-RP2.
* You can monitor the serial output using Arduino or a terminal emulator such as PUTTY to see the log files or make configuration changes.

![IMG_5385](https://user-images.githubusercontent.com/25288070/213875405-ad8b8f7c-ffb7-4f67-8b6e-39aa1f3e32b7.jpeg)

You should receive a radio signal on 434.9 MHz. It will take a few seconds to power up. The built-in LED on the Pico will blink (unless you are using a Pico W which has WiFi - no LED will blink on this board) after a few seconds then stay on and blink off every 4 seconds or so. If you have a Ground Station with FoxTelem running, you can decode the packets.  You can change modes by typing on the serial port (FSK is f while BPSK is b) or by pressing and holding the BOOTSEL button on the Pico (FSK is two blinks while BPSK is 3 blinks).

Install the Red, Green, and Blue LEDs LED3, LED4, and LED5, and the associated resistors R32, R34, and R35:

![IMG_5386](https://user-images.githubusercontent.com/25288070/213875467-abfc2ea7-c346-46f6-b9bc-fe10ffd72999.jpeg)

![IMG_5387](https://user-images.githubusercontent.com/25288070/213875477-f964b157-f9b9-4bee-9a38-2e6c4f2ba8ad.jpeg)

Solder the switch S1 and the RBF switch X1:

![IMG_5388](https://user-images.githubusercontent.com/25288070/213875491-12e497dd-c4f3-4d0d-88e2-437cf63e12f1.jpeg)

Next if the USB-C connector J9 isn't already installed, install the Sparkfun USB-C breakout board, J8, using a 1x6 pin header.

![IMG_5390](https://user-images.githubusercontent.com/25288070/213875501-b7b79410-a425-4698-ae92-6cecb404c517.jpeg)

It is installed on the bottom of the PCB, but it is installed **UPSIDE DOWN**.  

![IMG_5391 2](https://user-images.githubusercontent.com/25288070/213875539-396e032a-4816-40e4-a765-13109feda4fc.jpeg)

Also, note that the solder mask covers the holes on the top of the PCB making the soldering a bit tricky.  I'd recommend applying liquid solder and using a very small amount of solder to ensure that a good electrical contact is made.  This image shows both the surface mount USB-C on the top, and the USB-C breakout board soldered onto the bottom:

![IMG_5393 2](https://user-images.githubusercontent.com/25288070/213875599-0926a4fe-1697-46c4-b9c4-e6a744cccbea.jpeg)

Install the capacitors C2 and C4 and resistors R3 and R8.  C4 is an electrolytic capacitor that looks like a small can.  It needs to be installed with the correct polarity.  The PCB has a label for the + side, which is the upper pin in this photo.  The capacitor itself typically has a label for the - lead, the shorter lead in this photo:

![IMG_5394](https://user-images.githubusercontent.com/25288070/213875608-56f0a04e-9d0a-4976-855e-c46ae1248895.jpeg)

![IMG_5395](https://user-images.githubusercontent.com/25288070/213875625-2dddee81-a420-41c6-afa1-c8d45d88602b.jpeg)

Now you can test in the APRS, SSTV, and CW modes.  On startup and when changing modes, the built-in LED on the Pico and the blue LED will blink when the CW ID is transmitted and you should hear it at 434.9 MHz FM.

![IMG_5399](https://user-images.githubusercontent.com/25288070/213875632-19177f01-9e0b-4e5f-a7f1-3dac945c083f.jpeg)

If you apply power to the USB-C connector at the top of the board, the red LED should illuminate.  However, the Pico will not power up until diode D3 is installed in a later step:

![IMG_5402](https://user-images.githubusercontent.com/25288070/213875654-b55e414d-c118-4467-8fc0-57624edbbab1.jpeg)

Next, install the STEM green and blue LEDs LED1 and LED2 and the associated resistors R13 and R14.

![IMG_5404](https://user-images.githubusercontent.com/25288070/213875660-692973e9-b20f-4aa7-b7cf-b669ca32647a.jpeg)

Install the two diodes D3 and D7, being careful about the polarity.  

![IMG_5405](https://user-images.githubusercontent.com/25288070/213875683-de3c10c4-98d6-4e3e-8926-3c6a75866bb9.jpeg)

![IMG_5406](https://user-images.githubusercontent.com/25288070/213875691-4dda5cf9-1732-465d-9551-1f4deedb6d15.jpeg)

These closeups show the correct polarity:

![IMG_5408](https://user-images.githubusercontent.com/25288070/213875714-cf67f05e-6b4b-4ece-aadd-629be9bcf090.jpeg)

![IMG_5409](https://user-images.githubusercontent.com/25288070/213875719-9d111894-59f1-4413-9cd4-cca83d2096e5.jpeg)

Install the diode D9 and 10k resistor R11 and capacitor C5.  Install the right angle female socket J4 on the BOTTOM of the PCB.

![IMG_5410](https://user-images.githubusercontent.com/25288070/213875747-d1776001-8eab-47d3-9b04-e59de3720df3.jpeg)

Note the correct polarity of the diode D9:

![IMG_6679](https://user-images.githubusercontent.com/25288070/213877998-ab0777da-2a47-4b7a-b547-d8ffa0cfda6c.jpeg)

![IMG_5413](https://user-images.githubusercontent.com/25288070/213875767-a063cb10-8cdb-49a2-8ae0-e01d763f7465.jpeg)

![IMG_5414](https://user-images.githubusercontent.com/25288070/213875786-602ef57e-f216-43f0-8090-df8eaf2c80c7.jpeg)

The BME280 and MPU6050 sensors are mounted on the board through female pin sockets:

![IMG_5415](https://user-images.githubusercontent.com/25288070/213875805-a3494c34-4aa0-43e3-af5c-7da046b375a6.jpeg)

Solder the female pin sockets on the PCB and solder the pin headers on the boards, with the longer pins facing out (down in this photo):

![IMG_5416](https://user-images.githubusercontent.com/25288070/213875843-1223f622-c054-4039-8c15-4795deb7e60a.jpeg)

With D3 in place, the Pico board can be powered through the USB-C connector and the battery board charged; the red LED will illuminate.  With D7 in place, the micro USB connector on the Pico can be used to charge the Battery board as well. 

![IMG_5421 2](https://user-images.githubusercontent.com/25288070/213925717-66322f9b-6457-4f4c-8f9c-943d89fd9bed.jpeg)

The ESP32-CAM camera can also be plugged into the socket on the bottom of the PCB

![IMG_5424 2](https://user-images.githubusercontent.com/25288070/213875876-c1a2559a-9900-4752-829e-f2a724377513.jpeg)




# Batt Board v0.2

Here is the Batt PCB v0.2:

<img width="617" alt="Screen Shot 2023-01-21 at 10 26 04 PM" src="https://user-images.githubusercontent.com/25288070/213960923-7ed11efc-94cc-4cca-ae35-bf52bc10b7e1.png">

<img width="608" alt="Screen Shot 2023-01-21 at 10 26 12 PM" src="https://user-images.githubusercontent.com/25288070/213960925-860f2db5-f12d-477e-ac29-4888720dafa8.png">

And the schematic:
<img width="1085" alt="Screen Shot 2022-09-27 at 11 06 19 AM" src="https://user-images.githubusercontent.com/25288070/192564001-d8d2b159-8a21-41a4-b2fb-f540811350da.png">


The battery board components are:
* Batt PCB v0.2
* Stacking GPIO header
* 4 cell battery holder
* mounting square
* 4 NiMH AA batteries
* zip tie

IMPORTANT NOTE: There is a JST 2.0 connector on the board but the new design supplies power through GPIO pin 4 so this connector is only needed for other uses.

IMPORTANT NOTE: If the RBF switch is not installed (or JP5 not cut) or the RBF pin not inserted, the Pico will power up when the Batt board is plugged into the GPIO header stack.

![IMG_6576](https://user-images.githubusercontent.com/25288070/213878241-9867007e-cd49-464d-bdb6-d5ecc395c92a.jpg)

Flip the PCB over to the bottom side and install the GPIO stacking header:

![IMG_6579](https://user-images.githubusercontent.com/25288070/213876558-784de7b3-e728-48ce-8458-0dd98622e8c8.jpeg)

Flip the PCB over the top side and carefully solder only the 4 pins on either side of the GPIO connector:

![IMG_6578](https://user-images.githubusercontent.com/25288070/213876686-90f71b6c-f9be-434a-b7ed-d2b12993c5b1.jpeg)

Stick the mounting square on the PCB ready to mount the battery holder:

![IMG_6580](https://user-images.githubusercontent.com/25288070/213876705-8ab9a42a-c733-4193-9f6a-87cef234e254.jpeg)

Mount the battery holder on the PCB top:

![IMG_6583](https://user-images.githubusercontent.com/25288070/213876725-e1ae9f2f-17f9-4538-985e-a3602ce113d1.jpeg)

Flip the PCB upside down and solder the two pins:

![IMG_6581](https://user-images.githubusercontent.com/25288070/213876756-14a5b2f3-6132-4bcc-bbfc-3ca2c2db9681.jpeg)

Trim the leads after soldering:

![IMG_6582](https://user-images.githubusercontent.com/25288070/213876768-bd3e0466-e01d-44ee-a2a8-4cb2b4c09097.jpeg)

Insert the 4 NiMH AA batteries:

![IMG_6584](https://user-images.githubusercontent.com/25288070/213876784-d88dc8fa-67cd-41b1-9fde-b87a80587b42.jpeg)

Check for a voltage around 5V with a multi meter set to DC voltage using the BAT+ and BAT- terminals on the top of the PCB:

![IMG_6588](https://user-images.githubusercontent.com/25288070/213877007-9225f377-c987-4d1e-bd4d-2e322e04b538.jpg)

Secure the batteries with the zip tie:

![IMG_6585](https://user-images.githubusercontent.com/25288070/213876814-741b9fe2-01ec-4eaa-94e3-6f4ce34de980.jpeg)

Cut off the tail of the zip tie after tightening.

# Solar PCB v0.2

Here is the Solar PCB v0.2:

<img width="612" alt="Screen Shot 2023-01-21 at 10 27 12 PM" src="https://user-images.githubusercontent.com/25288070/213961035-2be147bb-a134-4ff1-9dc9-bddac0dfab93.png">

<img width="605" alt="Screen Shot 2023-01-21 at 10 27 02 PM" src="https://user-images.githubusercontent.com/25288070/213961042-63a57193-4bd2-47eb-8d23-015e7085725d.png">

Here is the schematic:

[cubesatsim-solar-0.2_schematic.pdf](https://github.com/alanbjohnston/CubeSatSim/files/10047820/cubesatsim-solar-0.2_schematic.pdf)

The diodes D1 - D6 and resistors R3 and R4 are installed vertically:
![IMG_4617](https://user-images.githubusercontent.com/25288070/202869149-81f9c77b-5948-4b6d-93f1-8c68aea0b3a7.jpeg)

Here is the polarity of the diodes:

![IMG_4618](https://user-images.githubusercontent.com/25288070/202869156-0b88c382-a39c-47f9-9b22-26efe14be07a.jpeg)

They are installed on the PCB top then soldered on the PCB bottom:

Trim the leads after soldering:

On the bottom, install the 1x4 pin header

![IMG_4642 2](https://user-images.githubusercontent.com/25288070/202869448-ab7dc9ba-10a0-4750-9a9d-e89eeaff1160.jpg)

Use this pin header to test the INA219 boards before soldering and mounting them.

On the PCB bottom, install the GPIO header J1 and three 1x6 female sockets:.  Alternatively, after testing the INA219 boards can be soldered directly without sockets.

![updated](https://user-images.githubusercontent.com/25288070/213878363-2323d3dc-0582-4dc9-9417-2ee6c0ef2c6f.jpeg)

Flip the PCB to the top and solder.  

![IMG_4643](https://user-images.githubusercontent.com/25288070/202869186-2c49689f-df66-4c21-bb86-e7368cecc9ac.jpeg)

Install 3 INA219 boards on the bottom:

![IMG_4644](https://user-images.githubusercontent.com/25288070/202869209-4fc6e3fe-e290-4334-b6e2-29df49ddeb03.jpeg)

Here they are installed.  Set the jumpers as marked on the PCB.

![IMG_4645](https://user-images.githubusercontent.com/25288070/202869225-3d6da2b9-1d3f-4827-b790-7bea799a9d66.jpeg)

Install 12 JST 2.0 connectors on the top - there are two for each of the sides of the CubeSat. Apply a drop of superglue to the plastic before attaching them so they will hold together while plugging and unplugging cables:

![IMG_4648](https://user-images.githubusercontent.com/25288070/202869263-b4d58c5a-7e62-4577-9b55-e544a0c60a25.jpeg)

![IMG_4651](https://user-images.githubusercontent.com/25288070/202869272-d35887b1-75e3-4b6d-9627-617ab64ae3cc.jpeg)

DO NOT INSTALL a connector for the battery, as the power goes through the GPIO connector.

Install 4 female headers 1x6:

![IMG_4652](https://user-images.githubusercontent.com/25288070/202869288-fba5e4e8-0ade-46df-a17d-9c0d2dd77daa.jpeg)

Install 4 INA219 boards on the top:

![IMG_4657](https://user-images.githubusercontent.com/25288070/202869312-3485dcca-34bb-4954-9b51-6950a50e2aaf.jpeg)

Here they are installed with the jumpers set per the markings on the PCB.

![IMG_4667](https://user-images.githubusercontent.com/25288070/202869331-f56962a7-d880-4ceb-9188-afddb89bd3ed.jpeg)

## Stacking the Boards

The stacking order is (from the bottom) Batt board, Pico board, Solar board.

The standoffs to use are M2.5.  screws are used on the top and on the bottom through the bottom frame.

This image shows the hardware with the left side at the top:

![IMG_6712](https://user-images.githubusercontent.com/25288070/214889286-8af291f9-6ffd-4069-beb5-bcaaf95ddc8e.jpg)

The standoffs at the bottom are 4 M2.5 15mm.

The standoffs between each the three boards are made up M2.5 20mm+6mm and M2.5 6mm+6mm.  There are 8 of these.

The resulting stack looks like this:

![IMG_6660](https://user-images.githubusercontent.com/25288070/214890335-71688aa8-e91b-49f6-b0cc-8a8b9df09509.jpg)

## Camera

The instructions for the ESP32-CAM are here: [ESP32 CAM for Pico](ESP32-CAM-for-Pico)


## Frame

Here are the v2 Frame STL files: https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/framev2

You need to print two of each.










