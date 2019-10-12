If you are using the new Transmitter/Filter Board and an experimental Fox Emulation mode software branch (such as fox) then you can use FoxTelem to receive and decode telemetry by following these instructions.

https://github.com/alanbjohnston/CubeSatSim/tree/fox-encoding-demo/spacecraft

download 1.09a

run.

if already have FoxTelem, get message about updating files.  If haven't, get message about location.

download .master files

Spacecraft/Add then select Master files

Input tab, select RTL SDR with FSK DUV selected and IQ button. 

Put Center Frequency as 434900 Click Start

Click Stop.  Set Gain to 36. then click Start again.

Watch for Frames and Payloads counts to increment in bottom left corner of window.

Click on CubeSat Simulator FSK tab.  

At the top right, you should see Telemetry Payloads Decoded showing the number of payloads decoded.

At the bottom, click on the "Display Raw Values" button.  At a minimum, you should see a non-zero value under Computer Temperature (if you divide by 10, you will get the Raspberry Pi CUP temperature in degrees C).

Click on the value to see a real-time graph.

Uptime is the time in seconds since the Raspberry Pi was last rebooted.  The Resets is a count of the number of times the software has been run.

In the Input tab, click Stop.  Click yes to the popup.

Select BPSK Costas then click Start.

Watch for Frames and Payloads counts to increment in bottom left corner of window.

Click on CubeSat Simulator BPSK tab.  If it isn't already checked at the bottom, click on the "Display Raw Values" button.  At a minimum, you should see a non-zero value under Computer Temperature (if you divide by 10, you will get the Raspberry Pi CUP temperature in degrees C).

Click on the value to see a real-time graph.


