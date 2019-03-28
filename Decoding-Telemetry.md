This page shows you how to configure your PC to decode the telemetry received from a CubeSat Simulator.

This assumes that you have installed and configured a [PC SDR ground station](SDR-Ground-Station-Configuration).

In order to connect (or "pipe") the audio from SDR# to the AFSK decoding software, we need to install VBCable software. Download it at:

[https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack43.zip](https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack43.zip)

Extract all files and run installer VBCABLE_Setup_x64.exe as Administrator (Right click then choose "Run as administrator" - you may need to enter a password).

Next, you need to configure VBCable by running the Windows Sound Control Panel.  Note that your Speaker device will have a different name, and you may have additional devices if you have headphones plugged in or additional sound cards.

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable1.PNG)  

Under Playback, right click Cable Input VBCable and select "Set as Default Device".

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable2.PNG)  

Also right click the normal speaker/headphone output and also right click and select "Set as Default Device". Both VBCable and your normal speaker/headphone output should have a green check indicating that they are enabled.

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable4.PNG)

Under Recording, right click Cable Output VBCable and select "Set as Default Device". 

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable6.PNG)  

 Right click again and select Properties.

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable6.PNG)   

 Under Listen tab, check the box "Listen to this Device" and select Speakers from the drop down menu  

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable12.PNG)  

Click on the Advanced tab, and make sure the Default Format is set to "2 channel, 16 bit, 48000 Hz (DVD Quality)"

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable17.PNG)

Audio playing will cause green bars to show in the Playback tab in both VBCable and your Speaker/Headset devices.  The same audio should also show green bars in the Recording tab in the VBCable device.

Now, download AFSK 1200 Decoder software:

[https://sourceforge.net/projects/qtmm/](https://sourceforge.net/projects/qtmm/)
