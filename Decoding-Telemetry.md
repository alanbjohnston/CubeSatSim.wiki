This page shows you how to configure your PC to decode the telemetry received from a CubeSat Simulator.

This assumes that you have installed and configured a [PC SDR ground station](SDR-Ground-Station-Configuration).  You should be hearing the telemetry packets as they arrive when you have SDR# tuned in like this:

![SDR# Receiving](https://countingfromzero.net/amsat/2SDRSharpReceiving.PNG)

In order to connect (or "pipe") the audio from SDR# to the AFSK decoding software, we need to install VBCable software. Download it at:

[https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack43.zip](https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack43.zip)

Extract all files and run installer VBCABLE_Setup_x64.exe as Administrator (Right click then choose "Run as administrator" - you may need to enter a password).

Next, you need to configure VBCable by running the Windows Sound Control Panel.  Note that your Speaker device may have a different name, and you may have additional devices if you have headphones plugged in or additional sound cards.

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable1.PNG)  

Under Playback, right click Cable Input VBCable and select "Enable".

![VBCable Configuration](https://countingfromzero.net/amsat/4VBCableEnabled.PNG)  

With your Playback configured correctly, the Cable Input should show green when a packet arrives, but you will not hear it anymore.  Adjust the volume on SDR# to maximum, and also set the volume on your PC to maximum as well.

![VBCable Playback Configuration](https://countingfromzero.net/amsat/5VBCableWorking.PNG)

Under Recording, right click Cable Output VBCable and select "Enable". 

![VBCable Configuration](https://countingfromzero.net/amsat/6CableOutputEnable.PNG)  

Right click Cable Output again and select Properties (or double click). Click on the Advanced tab, and make sure the Default Format is set to "2 channel, 16 bit, 48000 Hz (DVD Quality)"

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable17.PNG)

Each telemetry packet will will cause the green bar to show in the Cable Output device in the Recording tab.  If you see the green bar in Playback but not Recording, you might have your microphone muted.  To fix this, double click on the Cable Output device, and click on the  Levels tab.  If you see a red circle with a slash on the speaker icon like this:

![Microphone Muted](https://countingfromzero.net/amsat/MicrophoneMuted.PNG)

then your microphone is muted.  Click on it to Unmute it:

![Microphone Unmuted](https://countingfromzero.net/amsat/MicrophoneUnMuted.PNG)

![VBCable Recording Configuration](https://countingfromzero.net/amsat/7CableOutputWorking.PNG)

Now, download AFSK 1200 Decoder software:

[https://sourceforge.net/projects/qtmm/](https://sourceforge.net/projects/qtmm/)

Run the software ``afsk1200dec.exe``

![AFSK 1200 Decoder](https://countingfromzero.net/amsat/AFSK_Decoder1.PNG)  

For input, select "Cable Output (VB-Audio Virtual)".  Click the triangle to start.  In SDR#, make sure you are tuned into the AFSK radio signal, and that the audio is unmuted and at full volume. (The sound can be quite annoying in your speaker, but AFSK 1200 Decoder needs it full volume to decode properly.  You can open the Windows Sound setting for your speaker and set the Level very low, e.g. 2 or 3, so you don't hear it loud - however everything else will be low volume until you reset this.)

The decoded packet should appear in the window.

![AFSK 1200 Decoder](https://countingfromzero.net/amsat/AFSK_Decoder.PNG)  

In AFSK 1200 Decoder, you should see green and red bars on the level each time a packet is received.

![AFSK 1200 Decoder](https://countingfromzero.net/amsat/AFSK_Decoder3.PNG)  

After you have enough packets, click on the packet window, Select All, Copy, then switch to your spreadsheet.  

Download the telemetry analysis spreadsheet at https://github.com/alanbjohnston/CubeSatSim/tree/master/spreadsheet  Note that there is an online spreadsheet if you don't have Excel installed.

Open the spreadsheet.  You may need to Enable Editing:

![Spreadsheet](https://countingfromzero.net/amsat/Spreadsheet_Enable_Editing.PNG)  

In the Data Input tab, position the cursor at the top (A1) and paste the data.

![Spreadsheet](https://countingfromzero.net/amsat/Spreadsheet_Pasted_Data.PNG)  

Now look at the Current Graphs tab and you should see updated graphs.

![Spreadsheet](https://countingfromzero.net/amsat/Spreadsheet_Current_Graphs.PNG)  

You can also look at the Voltage and Temperature Graphs.

In order to update the graphs,  you will need to clear the existing data then copy and paste new data from the AFSK 1200 Window.  Note that only 80 data points are graphed (data in A1 - A161).  To clear the existing data, go to the Data Input tab in the spreadsheet, then highlight the cells with the data (e.g. A1 through whatever row has data in it).  If you are using Excel, right click then choose Clear Contents.  If you are using the Google Docs online spreadsheet or Libra Office, hit Backspace.  Don't delete the cells or the formulas may become broken.  If this happens, even with valid data, the graphs will be blank.  If this happens, you will need to download the spreadsheet again from Github and then paste in the data again.


