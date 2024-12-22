# CubeSatSim Beta Upgrades

If you built a Beta CubeSatSim v1.3.2 or Beta CubeSatSim Kit, there are a few upgrades you can do to have the full functionality of the v2.0 

You will need to update the software by logging into your Pi Zero and connecting it to the internet, or by replacing the micro SD card with the v2.0 software.

You will also have to add some components and modifications to your hardware. 

These aren't hard to to, but you will need to remove your board stack from the frame and also unstack the frame.

Here are the additional features and capabilities you can can get by doing the upgrade:

- By adding a USB sound card, OTG cable, and an audio cable, you can add DTMF and APRS command and control
- By upgrading your Pi Zero W with a Pi Zero 2W, advanced features such as command and control and other new capabilities will run reliably
- By adding a series diode in the charging circuit, you can trickle charge your battery for a longer period resulting in longer battery life and lower chance of battery damage due to over charging.

Or, you can just build a CubeSatSim v2.0 which has these improvements included.

The following sections describe how to make these modifications.

## Software Upgrades

To do any of these upgrades, you will need to upgrade your CubeSatSim software.  You can prepare a new micro SD card by following the Step 3 wiki instructions https://github.com/alanbjohnston/CubeSatSim/wiki/2.-Software-Install#2-software-install .  You will need to configure your CubeSatSim again with your callsign, latitude and longitude, WiFi network, password change, etc.  You will also need to clear any telemetry data stored in FoxTelem, or your new telemetry data won't display.  You do this running FoxTelem then selecting File / Delete Payload Files then selecting Yes.  This menu option will be grayed out and not available if the decoder is running.  If the decoder is running, select the Input tab then select Stop to stop the decoder, then the menu option will be available.

Alternatively, you can follow these instructions with your existing micro SD card in your Pi Zero.

You will need to ssh into your Pi Zero, and  your Pi Zero will need to be connected to the internet.  One easy way to do both is to plug a micro USB cable from the Pi Zero to your computer following the steps here: https://github.com/alanbjohnston/CubeSatSim/wiki/2.-Software-Install#logging-into-your-raspberry-pi 

Once you have logged in, type these commands:

      cd
      
      cd CubeSatSim
      
      git checkout master
      
      ./update
      
After a series of updates, this should give you the latest software.  You can tell by logging back into your Pi Zero and typing:

      CubeSatSim/config
      
And it should say v2.x at the start of the output.

Sometimes, this upgrade doesn't work.  If you get errors or strange behaviors or things just seem to not be working correctly, you might still need to refresh the micro SD card.


## Command and Control Modifications

Beta v1.3.2 CubeSatSims earlier than the v1.3.2.3 version (look for the version number printed on the PCB) only support Carrier Command and Control which uses the squelch level to detect a radio command message.  The detection of a FM carrier signal at the received frequency on the transceiver module squelch pin results in the mode being incremented and the CubeSatSim rebooted.
 
The Beta v1.3.2.3 CubeSatSim and later supports radio Command and Control using a FM transmitter in the UHF band, sending either a carrier signal, or DTMF tones or APRS packets.  This allows switching to a specific telemetry mode, or the turning on or off of the telemetry beacon. 

## Hardware

If you have the STEM Payload v1.3.2.3 PCB which looks like this:

<img width="305" src="https://github.com/alanbjohnston/CubeSatSim/blob/2e44844116334b3568dc1119f530416c7e920110/hardware/beta-v1.3.2/cubesatsim-STEM-b1.3.2.3_top.png">

Then you will need these three parts:

* USB sound card that plugs into the Pi Zero https://www.amazon.com/dp/B00IRVQ0F8/
* OTG cable that plugs into the micro USB on the Pi Zero and the sound card plugs into it https://www.amazon.com/dp/B0BX9FSCFH/
* 2.5mm to 3.5mm jumper https://www.amazon.com/dp/B07QLFNKTF/

![usb](https://github.com/user-attachments/assets/0d975a4f-925c-4201-a5b4-ba7900ce6bfd)

The 2.5mm jumper plugs into J13 (mislabeled as J3) on the v1.3.2.3 STEM Payload board.  

If you have an earlier version of the PCB, you can still add this capability with a 3.5mm plug soldered onto the Solar PCB. You won't need the 2.5mm to 3.5mm jumper, but instead will make a 3.5mm plug out of a JST wire with these parts:

* 3.5mm plug (same as the RBF plug) https://www.digikey.com/product-detail/en/cui-devices/MP-3502/102-4775-ND/9486669
* JST jumper wire (same as the ones soldered on the solar panels), although any pair of wires will work.

![IMG_8555](https://github.com/user-attachments/assets/2c68dd5b-f209-411e-af80-96a0c5fa73d9)

Cut off the JST connector and discard.

![IMG_8556](https://github.com/user-attachments/assets/4fa6dbb4-c66a-48df-a032-f09c8ad845a1)

Solder the red wire to the center of the plug and the black wire to the outside of the plug.

![IMG_8560](https://github.com/user-attachments/assets/3c85818e-84b5-4490-bb5c-8b93efa01572)

On the top of the Solar PCB, solder the red wire to GPIO pin 24 and the black wire to GPIO pin 20:

![IMG_8549](https://github.com/user-attachments/assets/d6673c58-fdcd-481f-9cc4-95344a08abe3)

This 3.5mm plug is plugged into the Microphone jack of the USB sound card (pink connector).

Plug the USB sound card into the USB side of the OTG cable.  Plug the 3.5mm side of the jumper cable into the Microphone connector (pink connector).  Plug the micro USB side of the OTG cable into the Pi Zero micro USB connector (NOT the Power micro USB connector!)

![pi zero plugged in](https://github.com/user-attachments/assets/ff238068-7783-4aaa-b4b9-cb7df44bf043)

Plug the 2.5mm side of the jumper cable into the jack on the STEM Payload PCB:

![plugged into pcb](https://github.com/user-attachments/assets/88c4c5ae-c4c8-45dc-9c2c-101f13b96378)

Here's how it looks on the bottom of the board stack:

![IMG_8572](https://github.com/user-attachments/assets/4c992029-e72b-45cd-bad3-d820460b2541)

And the top of the board stack:

![IMG_8571](https://github.com/user-attachments/assets/321fca6e-c62b-4fca-8c7e-c51cd9ba7df1)

If you have the older STEM Payload board, it will look like this:

![IMG_8570](https://github.com/user-attachments/assets/379e988c-e78d-4f9c-9033-4eb4ce075cf4)

You can now try out Command and Control using https://github.com/alanbjohnston/CubeSatSim/wiki/Command-and-Control


## Pi Zero 2W Upgrade

The version 2 hardware and software will run on a Raspberry Pi Zero W, but only just.  To get reliable operation and future features, you can upgrade to a Raspberry Pi Zero 2W.

You just need to unplug the Pi Zero at the bottom of your board stack and plug in a Pi Zero 2W instead.  You can buy a Pi Zero 2W using the RPi Locator tool: https://rpilocator.com/?country=US&cat=PIZERO2  If possible buy one with the 40 pin GPIO header pins already installed.  If not, you will need to purchase the pin header and solder it in yourself: https://www.digikey.com/en/products/detail/sullins-connector-solutions/PREC020DAAN-RC/2774874

You will need to unscrew the standoffs to unplug the old Pi Zero.

You will also need to upgrade the micro SD card or flash a new SD card as described in the earlier Software Upgrade section.

## Charging Modification

Beta v1.3.2 CubeSatSims had just one series charging diode.  By adding a second 1N5714 diode, you can improve the charging and battery reliability.

The modification needed will depend on the exact version of your Beta STEM Payload PCB.

# v1.3.2, v1.3.2.1 through v1.3.2.2

Here's what your PCB will look like:

![cubesatsim-STEM-b1 3 2 1_top](https://github.com/user-attachments/assets/d92fe1a2-4f75-495a-8743-d53c1934071d) ![cubesatsim-STEM-b1 3 2 1_bottom](https://github.com/user-attachments/assets/1f818864-dcf7-4395-a65f-4e3b559e147a)

You will need to cut the trace JP4 on the bottom and install another 1N5817 diode D4 on the top.  This is what it will look like when you have finished:

![cut trace](https://cubesatsim.org/v2/diode-fix6.jpeg)

# v1.3.2.3 or v1.3.2.4

First, find your charging diode D1.  It is next to the Remove Before Flight (RBF) switch.  It will look like this:

![IMG_3812](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/50614607-981f-4a1b-9d19-12e3f4e3ec05)

Here's how it looks on the bottom of the PCB:

<img width="607" alt="Screenshot 2024-12-22 at 11 40 32 AM" src="https://github.com/user-attachments/assets/8b776156-96a0-4e1d-86a6-b92b0a5539dc" />

You need to use a knife to cut the pad JP4.  It doesn't need to look pretty, as long as the trace is cut:

![cut trace](https://cubesatsim.org/v2/diode-fix7.jpeg)

Next, you need to cut the existing diode and solder another diode in series with it.  Here's how it looks when complete:

![](https://cubesatsim.org/v2/diode-fix5.jpeg)

Here's how to do it.  This board only shows the diode D1 for clarity:

![diode before modification](https://cubesatsim.org/v2/diode-fix1.jpeg)

Cut the diode lead at its highest point:

![cut diode](https://cubesatsim.org/v2/diode-fix3.jpeg)

Then cut a new 1N5817 diode https://www.digikey.com/en/products/detail/on-semiconductor/1N5817RLG/807254 for D4.  Keep the leads short:

![extra diode](https://cubesatsim.org/v2/diode-fix4.jpeg)

Hold this diode over the existing diode and solder it in series:

![finished diode](https://cubesatsim.org/v2/diode-fix.jpeg)

Now, you can safely trickle charge your battery for 8 hours or longer.  You will notice a longer battery life after a long trickle charge.



