The CubeSatSim transmits telemetry in five different modes.  These instructions will allow you to decode all the modes.

The initial instructions are for configuring a Windows Ground Station.  Then instructions for operating the Raspberry Pi Ground Station are covered.

## Windows Ground Station

Several software packages are needed for a complete Ground Station.

### FoxTelem

For the FSK and BPSK telemetry modes, the Ground Station for the CubeSatSim utilizes FoxTelem, the open source AMSAT telemetry decoding software by Chris Thompson, G0KLA/AC2CZ which you can download here https://www.amsat.org/foxtelem-software-for-windows-mac-linux/

![FoxTelem](http://countingfromzero.net/amsat/foxtelem2.PNG)

You will need an SDR such as the RTL-SDR.  I recommend this one https://www.amazon.com/gp/product/B0129EBDS2.  You will need a telescopic dipole or vertical antenna.

Here are the steps to get it running on your computer:

* Download the ZIP file from https://www.amsat.org/foxtelem-software-for-windows-mac-linux/  Unzip all the files.

* Plug your RTL-SDR into your computer.  Make sure no other SDR software is running such as sdrpp or SDR#, then run FoxTelem.exe and follow the directions here https://www.amsat.org/foxtelem-software-for-windows-mac-linux/ 

* Follow the directions in this video: https://youtu.be/l1o9LD_2hlU?t=242

The default CubeSatSim will transmit DUV/FSK telemetry so you should see a signal at 434.9 MHz and be able to decode telemetry when one is powered up nearby.

If you change the CubeSatSim to BPSK mode, you can change the mode in FoxTelem and decode this telemetry as well.

## SDR for Windows

The remaining modes require a Software Defined Radio (SDR).

I recommend downloading and installing SDR++ (sdrpp) for Windows instead of SDR#.  Since only one application at a time can use the RTL-SDR dongle, you will need to quit FoxTelem before running sdrpp.  Here are the steps to get SDR++ running with the RTL-SDR dongle:

https://github.com/alanbjohnston/CubeSatSim/wiki/sdrpp-setup-for-windows

With this installed and an antenna plugged in, if you tune to 434.9 MHz, you should be able to hear and see the CubeSatSim signal.  The remaining modes use Narrowband FM (NFM) modulation.

Watch this video on how to change the mode for the CubeSatSim to APRS mode 1: https://youtu.be/_K9sLvUW9Mo?t=373  

Once you see and hear the APRS packets on sdrpp you are ready for the next step.

You will need APRS decoder software and also either audio loopback software or a loopback plug.  An audio loopback plug is easier - you just plug it into the headphone jack of your computer and it connects the output of the speaker to the input of the microphone:

![Loopback_plug](https://user-images.githubusercontent.com/25288070/230750616-857ec9a4-0d34-4221-bbe1-493c2dd894b4.jpg)

If you don't have an audio feedback plug or a headphone jack on your computer, then install VBCable by following these instructions: https://github.com/alanbjohnston/CubeSatSim/wiki/VBCable-Audio-Piping

If you can hear the sound of the APRS packets coming out your computer speakers, open the Windows `Control Panel `for `Sound`.  If you turn the volume up high, you will see the green level bar in the `Playback` tab.  When you plug in the audio loopback plug, you won't hear it on your computer anymore.  However, you should see it `Recording` tab under a Microphone device.  If you don't see a microphone device, you might need to enable it.

If you see the green bar in the speaker device in `Playback` but not in the microphone in Recording, you might have your microphone muted. To fix this, double click on the microphone device in Recording, then click on the Levels tab. If you see a red circle with a slash on the speaker icon like this:

then your microphone is muted. Click on it to Unmute it:

If you can see the green bar in your microphone device, then you are ready to install and configure the APRS decoding software.  Note the order of the enabled microphone devices.  The first one is device 0, then second 1, etc.  Don't count disabled devices.  Note the device number of the microphone that has the green bar.

## Direwolf for Windows

Download the Direwolf APRS decoding software for windows by downloading the zip file from here: https://github.com/wb2osz/direwolf/releases/tag/1.6  

This Windows 64 bit binary should work for most Windows computers: https://github.com/wb2osz/direwolf/releases/download/1.6/direwolf-1.6.0-413855e_x86_64.zip

Unzip the folder and note the location. I recommend changing the name of the folders to just `direwolf` from, for example, `direwolf-1.6-2.0-413855e_x86_64`

Open a Windows command line by typing `cmd` in the Windows search.  You will need to change directories to your downloaded location.  For example, you might need to type:

`cd Downloads/direwolf`

Now, you need to create a configuration file called direwolf.conf with the device number of your microphone that you noted earlier.  For example, if you microphone is the first device, device 0, then typing this command:

`echo ADEVICE 0 0 > direwolf.conf`

If your microphone is the second device (such as it is on my computer), device 1, then type this command instead:

`echo ADEVICE 1 0 > direwolf.conf`

If it is the third device, then replace the 1 with a 2, etc.

Now you can run Direwolf by typing:

`direwolf.exe`

And you should get a message such as this:

If your CubeSatSim is transmitting APRS packets, you should see them decoded like this:

To exit Direwolf, type Control-C or just close the Command Window.

## MMSSTV for SSTV

Switch the CubeSatSim Lite into SSTV (Slow Scan TeleVision) mode 4: https://youtu.be/_K9sLvUW9Mo?t=839 

Tune SDR++ to 434.9 Narrowband FM (NFM) and you should see a long continuous signal of many tones.

Once you see the SSTV images in sdrpp, you are ready to install and run MMSSTV on Windows to decode the images.  Note that due to the VBCable or audio feedback plug, you won't hear it, but you can see it on the sdrpp waterfall.

Here's how to download MMSSTV: https://hamsoft.ca/pages/mmsstv.php

Download and run the installer.  When you run it the firs time, it will ask you for your callsign.  This is only needed for SSTV transmission, so you can just click Cancel.

Select `Option` then `Setup MMSSTV` then click on the box next to `Auto Slant` then click `OK`.

You might not need to configure the microphone for MMSTV if you see this when you run it:
  
You will see the green vertical bar indicating the software is locked onto the SSTV signal, and also the box `Scottie 2` will be selected, which is the SSTV mode that the CubeSatSim transmits in.

But if you see this, it means you need to configure it, or your loopback plug is not inserted, or your audio is muted.

Select `Option` then `Setup MMSSTV` then select the `Misc` tab. Next to `Sound Card In`, there is a dropdown where you can select your microphone device, then click `OK`.  You now should see the green vertical bar and Scottie 2 selected and the image should fill in.

If you are using VBCable instead of a loopback plug, you will need to configure the input audio device in MMSSTV.  Under the `Option` menu go to `Setup MMSSTV` then under `Sound Card In` select `Cable Out`.  

You should see the signal in the MMSSTV window and also the images decoding.  If your CubeSatSim doesn't have a camera, you will see stored images transmitted.  If it has a working camera, you will first see a stored image, then it will send camera images after that.



