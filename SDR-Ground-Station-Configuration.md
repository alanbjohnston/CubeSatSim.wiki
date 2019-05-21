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

Copy the `SDRSharp.WAVPlayer.dll` file from the wavplayer folder into the sdrsharp-x86 folder

Open the `FrontEnds.xml` file in the sdrsharp-x86 folder with NotePad (or another text editor)

Insert the following line before the last tag </frontendPlugins>:

` <add key="File Player" value="SDRSharp.WAVPlayer.WAVFileIO,SDRSharp.WAVPlayer" />`

Save and close the `FrontEnds.xml` file

Run SDR# (SDRSharp.exe).  Under "Source:" select "File Player".  You will get an error about empty path name - click OK.  Click on the Gear icon and select the WAV file you downloaded earlier.  Click on the triangle Play button to listen to the recording.

To use SDR# for the first time, see this video https://youtu.be/YZqpQuk8Gzw 

The next step is to [install software to decode the received telemetry](Decoding-Telemetry).

Back to the [Ground Station page](Ground-Station).