The Ground Station for the CubeSatSim is used to receive the radio transmissions so you can listen to them and decode telemetry.

The Ground Station for the CubeSatSim utilizes FoxTelem, the open source AMSAT telemetry decoding software by Chris Thompson, G0KLA/AC2CZ.

For the CubeSat Simulator Lite, older versions of the CubeSatSim (vB3 and older) or the current version running in AFSK 1200 bps APRS telemetry mode, these are the [Ground Station instructions](vB3-Ground-Station).

## Fox-1 Emulation Telemetry Decoding

You will need a test version of FoxTelem.  Go to https://www.g0kla.com/foxtelem/downloads/test/ and download the highest version number for your OS (Windows, Mac, or Linux).  Follow the install instructions and run that version of FoxTelem.  You may have to update your version of Java – follow the prompts to do so. 

When FoxTelem runs for the first time, a box saying “Welcome to the Amsat Fox Telemetry Analysis Tool” will pop up. Select Continue to choose the default location for your directory. Select Yes a number of times to install the spacecraft files. Since this is test software, you may get some error messages.  Just select OK to the error message. In a minute, the FoxTelem application will load.

You should see a CubeSatSim-FSK tab and a CubeSatSim-BPSK tab - this is because we use different Fox ids for the two different telemetry modes.  The FSK mode emulates Fox-1A, 1B, 1C, and 1D telemetry, while the BPSK mode emulates Fox-1E and HuskySat-1 telemetry.

In the Input tab, select the FSK DUV radio button and the .  To test FoxTelem, download this WAV file and save.

https://cubesatsim.org/wav

In the Input tab, under FSK select the DUV option.  On the audio source, select the AF option. Next, click on the “Select audio source here the press start” drop down menu and select "Load Wav File". A file menu will open and you should select the WAV file you downloaded earlier, then click on the Start button.

If you have an RTL-SDR USB dongle plugged in, you can receive live telemetry from your CubeSatSim.  In the Input tab, select RTL SDR with FSK DUV and IQ selected. 

Set the Center Frequency as 434900 and then click Start.  Drag the bottom of the FoxTelem window down and the FFT spectrum plot window will appear.  You should see a telemetry signal from your CubeSat Simulator.

If the CubeSatSim is alternating modes, you will see the signal change and sometimes disappear.  Or, it may be in the continuous FSK mode, in which case the signal will be steady.  Click on each signal as it appears until you see the Frames and Payloads counts increment in the bottom right corner of window.

Click on the CubeSatSim-FSK tab.  

At the top right, you should see Telemetry Payloads Decoded showing the number of payloads you have decoded.

Click on the Computer Temperature value to see a real-time graph.

The time axis shows the Uptime, the time in seconds since the Raspberry Pi was last rebooted, and the Resets, a count of the number of times the software has been run on the Pi.

In the Input tab, click Stop.  Click yes to the popup asking if you want to Stop decoding while pass in progress.

Select BPSK then click Start.

To decode BPSK frames, the CubeSatSim will need to be in the alternating mode.  If it is in the continuous FSK mode, press and release the pushbutton to reboot.  When the CubeSatSim comes back after 30 seconds, it should be in the alternating mode.

Watch for Frames and Payloads counts to increase in bottom left corner of window.

Click on the CubeSatSim-BPSK tab.  If it isn't already checked at the bottom, click on the "Display Raw Values" box.  At a minimum, you should see a non-zero value under Computer Temperature (if you divide by 10, you will get the Raspberry Pi CUP temperature in degrees C).

Click on the value to see a real-time graph.

# Raspberry Pi Ground Station

You can use the [ARISS Radio Pi](Radio-Pi) as a CubeSatSim Ground Station.  It has FoxTelem to decode FSK and BPSK telemetry, and also QSSTV to decode SSTV.  The Web SDR using OpenWebRX Web will decode the AFSK telemetry by selecting Digital/Packet demodulation.

Back to the [CubeSat Simulator Wiki Home](Home)
