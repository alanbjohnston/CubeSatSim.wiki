Here are the steps to configure an SDR ground station with Windows, SDR#, and an RTL-SDR SDR dongle.

First, download the RTL-SDR drivers by following the steps here: [https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/)

Next, download the free SDR# application

https://airspy.com/?ddownload=3130

Extract all files (will go into an sdrsharp-x86 folder)

Download the FilePlayer plugin:

http://rtl-sdr.ru/uploads/download/wavplayer.zip

Extract all files (will go into wavplayer folder)

Download this CubeSatSim IQ WAV File to the sdrsharp-x86 folder:

https://countingfromzero.net/amsat/CubeSatSim_AFSK_SDRSharp_20181029_111701Z_440389653Hz_IQ.wav

Copy the SDRSharp.WAVPlayer.dll file from the wavplayer folder into the sdrsharp-x86 folder

Open the FrontEnds.xml file in the sdrsharp-x86 folder with NotePad (or another text editor)

Insert the following line before the last tag </frontendPlugins>:

` <add key="File Player" value="SDRSharp.WAVPlayer.WAVFileIO,SDRSharp.WAVPlayer" />`

Save and close the FrontEnds.xml file

Run SDR# (SDRSharp.exe).  Under "Source:" select "File Player".  You will get an error about empty path name - click OK.  Click on the Gear icon and select the WAV file you downloaded earlier.  Click on the triangle Play button to listen to the recording.

Install VBCable software.  Download:

https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack43.zip

Extract all and run installer VBCABLE_Setup_x64.exe as adminstrator (Right click then choose "Run as administrator" - you may need to enter a password).

Configure by running Sound Control Panel.

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable1.PNG)  

Under Playback, right click Cable Input VBCable and select "Set as Default Device".

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable2.PNG)  

Also right click the normal speaker/headphone output and also right click and select "Set as Default Device".

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable3.PNG)  

  Both VBCable and your normal speaker/headphone output should be green.

Under Recording, right click Cable Output VBCable and select "Set as Default Device". 

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable5.PNG)  

 Right click again and select Properties.

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable6.PNG)   

 Under Listen tab, check the box "Listen to this Device"   

![VBCable Configuration](https://countingfromzero.net/amsat/steps/VBCable7.PNG)  

Audio playing will cause green bars to show in the Playback tab in both VBCable and your Speaker/Headset devices.  The same audio should also show green bars in the Recording tab in the VBCable device.
