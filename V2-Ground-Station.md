## Windows Ground Station

The Ground Station for the CubeSatSim utilizes FoxTelem, the open source AMSAT telemetry decoding software by Chris Thompson, G0KLA/AC2CZ which you can download here https://www.amsat.org/foxtelem-software-for-windows-mac-linux/

![FoxTelem](http://countingfromzero.net/amsat/foxtelem2.PNG)

You will need an SDR such as the RTL-SDR.  I recommend this one https://www.amazon.com/gp/product/B0129EBDS2.  You will need a 433 MHz antenna such as https://www.digikey.com/en/products/detail/rf-solutions/ANT-STUBR-433SM/5845732.  Or, you can order an RTL-SDR with a telescopic dipole antenna.

Here are the steps to get it running on your computer:

* Download the ZIP file from https://www.amsat.org/foxtelem-software-for-windows-mac-linux/  Unzip all the files.

* Plug your RTL-SDR into your computer.  Make sure no other SDR software is running such as sdrpp or SDR#, then run FoxTelem.exe and follow the directions here https://www.amsat.org/foxtelem-software-for-windows-mac-linux/ 

* Follow the directions in this video: https://youtu.be/l1o9LD_2hlU?t=242

A CubeSatSim Lite board will be sending DUV/FSK telemetry so you should see a signal at 434.9 MHz and be able to decode telemetry.

## SDR for Windows

The following steps assume that you have downloaded and installed SDR++ (sdrpp) for Windows.  It is used instead of SDR#.  Since only one application at a time can use the RTL-SDR dongle, you will need to quit FoxTelem before running sdrpp.

https://github.com/alanbjohnston/CubeSatSim/wiki/sdrpp-setup-for-windows

Before doing the next step, make sure you can see and hear the signal from the CubeSatSim Lite in sdrpp by tuning to 434.9 MHz Narrowband FM (NFM) modulation.

Watch this video on how to change the mode for the CubeSatSim to APRS mode 1: https://youtu.be/_K9sLvUW9Mo?t=373  

Once you see and hear the APRS packets on sdrpp you are ready for the next step.

## AFSK 1200 Decoder for APRS 

Here's how to download and configure AFSK 1200 Decoder for Windows:  https://github.com/alanbjohnston/CubeSatSim/wiki/Decoding-APRS-AFSK-Telemetry

Note that these instructions are based on SDR#, but the settings are almost the same for sdrpp.  

You can use an audio loopback plug instead of installing the VBCable software.

Once you are decoding APRS packets in AFSK 1200 Decoder, you are ready to decode transmitted images.

Switch the CubeSatSim Lite into SSTV (Slow Scan TeleVision) mode 4: https://youtu.be/_K9sLvUW9Mo?t=839 

Once you see the SSTV images in sdrpp, you are ready to install and run MMSSTV on Windows to decode the images.  Note that due to the VBCable or audio feedback plug, you won't hear it, but you can see it on the sdrpp waterfall.

## MMSSTV for SSTV

Here's how to download and configure MMSSTV

https://hamsoft.ca/pages/mmsstv.php

In the configuration, if you are using VBCable, you will need to configure the input audio device in MMSSTV.  Under the `Option` menu go to `Setup MMSSTV` then under `Sound Card I`n select `Cable Out`.  If you are using the audio loopback plug, you can leave this set to Default. 

You should see the signal in the MMSSTV window and also the images decoding.  The CubeSatSim Lite does not have a camera, so it just transmits stored images.



