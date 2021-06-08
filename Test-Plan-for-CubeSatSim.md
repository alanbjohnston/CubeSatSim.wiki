# CubeSatSim Test Plan

## Startup Tests
 
:white_square_button: Start with the CubeSatSim shut down and the RBF pin inserted.  If not in this state, perform these steps:

* If Green Power LED is not illuminated, insert RBF pin. 
* If Green Power LED is illuminated, press and hold push button until the Green LED flashes slowly.  Release the push button and the Green LED will go out, then the Blue LED will go out.  After 30 seconds, insert the RBF pin.
* If you are logged into the Pi, type this command: `sudo shutdown now` After 30 seconds, insert the RBF pin. 
 
:white_square_button: With the RBF pin inserted, the CubeSatSim is off and pressing the button will not turn it on.  

:white_square_button:  Removing the RBF switch will turn on the CubeSatSim. After about 30 seconds, the green LED should come on, and a few seconds later the blue LED should illuminate.
 
:white_square_button: On power up, the CubeSatSim will automatically transmit on 434.9 MHz when the Blue Transmit LED is illuminated. The first thing it will transmit is a CW ID of DE CALLSIGN with FM modulation. 

:white_square_button: Press and hold then release to change between different modes.  Each mode sounds different and looks different on SDR waterfall and will begin with the CW ID.

:white_square_button: To test the battery discharge, keep running in FSK mode for several hours (AA batteries) or over an hour (AAA batteries).  In FoxTelem,  you will see the battery voltage fall over time.

:white_square_button: When the voltage falls below 3.5 Volts, Safe Mode will be activated and displayed in FoxTelem.

:white_square_button: When the voltage falls below 3.0 Volts, the CubeSatSim will shut down automatically.

:white_square_button: If the CubeSatSim shuts down automatically, plug in the USB charging cable.  The Red Charging LED will illuminate.

:white_square_button: After shutting down and having the charging cable plugged in, pressing the push button will most likely NOT power up the CubeSatSim.  This is normal.

:white_square_button: After the CubeSatSim shuts down automatically, insert the RBF pin and plug in the USB power cable.  After about a minute, removing the RBF pin will power up the CubeSatSim.

:white_square_button: It will take about twice as long to recharge as discharge, so several hours for AA batteries and two hours for the AAA batteries.


 
:white_square_button: Set to AFSK mode (one blink of green LED or `CubeSatSim/config -a`), APRS telemetry should give coordinates and the telemetry string.  

:white_square_button: Run CubeSatSim/config -l and change the APRS coordinates - you should see them change in the APRS packets after it starts up again.

:white_square_button: One packet is sent about every 4 seconds. 

:white_square_button: The APRS icon should be a satellite.  

:white_square_button: The telemetry string should begin hi hi 100 … to 650.  

:white_square_button: If a STEM Payload board is plugged in and the Arduino programmed, there will be an additional string of BME280 xx yy zz aa MPU6050 bb cc dd ee ff gg XS hh ii jj XS 0 0.0 where the letters are digits.   

:white_square_button: Pasting into the telemetry spreadsheet should show some currents, voltages, and temperatures.  There are limitations: only solar panel current is displayed, so only strong illumination will generate charging current.

 
:white_square_button: If in SSTV mode (four blinks of the green LED), the Scottie 2 SSTV image should be easily decoded using MMSSTV or QSSTV, with a short break between images.

:white_square_button: The first image should be the AMSAT Logo after reboot or reset.

:white_square_button: If a Pi Camera is plugged into the Pi Zero, the next images should be camera captures.

:white_square_button: The Pi Camera LED should illuminate as the photo is taken, a few seconds before the Blue LED illuminates.
 
:white_square_button: In FSK or BPSK mode, FoxTelem version 1.09 or later will decode lots of telemetry.  Having FoxTelem control an RTL-SDR or FunCube dongle is the simplest, although you will likely have to display the FFT spectrum and click on the signal peak. The FFT spectrum is at the bottom of the Input tab.  If it isn’t displayed, select Decoder/Show FFT and it will be displayed.  You may need to enter the Center Frequency of 434900 in the kHz box before clicking start.  You can also use an SDR or radio to tune the signal (FM demodulation for FSK and USB for BPSK) with the audio fed into FoxTelem, although this can be trickier to get working, especially with BPSK.
 
:white_square_button: On boot, you can see the CW ID, then the telemetry signal around 434.9 MHz.  After each power on or reboot, you may need to retune, as the CubeSatSim often transmits on a slightly different frequency around 434.9 MHz.  However, once it starts, the frequency should not drift.  
 
:white_square_button: To decode the telemetry in FoxTelem, you need to have the CubeSatSim-FSK and CubeSatSim-BPSK spacecraft added.  If they don’t appear as a tab, you can add them by selecting Spacecraft/Add then clicking on the CubeSat_Simulator_DUV.MASTER file to add CubeSatSim-FSK or CubeSat_Simulator_PSK.MASTER file to add CubeSatSim-BPSK.  

:white_square_button: With the CubeSatSim in FSK mode (two blinks of green LED), telemetry is easily decoded just by centering the decode on the signal.  In the Input tab, the Frames and Payloads counts at the bottom of the window should increase about every 4 seconds.
 
:white_square_button: If you click on the CubeSatSim-FSK tab, you should see some data decoded and the Telemetry Frames Decoded count in the top right should be increasing.  Values of 0000 indicates no data has been decoded.  First look at the Temperature field under Computer Hardware.  This temperature should vary slightly with each frame decoded, indicating that new values are being received.  Other values may change more slowly over time.  Under Radio, the TX Antenna should show as Deployed, although it will briefly show as Stowed in the first frame sent after powering up or changing modes.  Under Computer Hardware, the I2C Bus fields show the status of the three I2C buses.  The normal state is Bus 0 FAIL, Bus 1 OK, and Bus 3 OK.  The Camera shows whether a Pi Camera is plugged in and enabled on the Pi.  If I2C Bus 1 and Bus 3 both show as FAIL, the CubeSatSim will generate simulated telemetry.  If at least one of Bus 1 and Bus 3 are OK, then there will be real telemetry, with values of 0 if a sensor is unavailable.
 
Under Computer Software, Normal Mode should be OK, unless the battery voltage is below 3.5 V when it will show FAIL to indicate Safe Mode.  The CubeSatSim will shut down automatically soon after the voltage goes below 3.5 V.  Under Battery, the battery voltage will be in the range 3.0 V to 4.5 V.  When charging, the current will be negative and the battery voltage close to or at 4.5 V.  When the battery is fully discharged, the battery charging current will be around 450 mA.  When fully charged, the current will be around 45 mA.  When the charger is unplugged, the battery voltage will always drop down.  If the battery is charged, it will drop to close to 4 V.  If the battery still needs charging, it will drop to a voltage closer to 3.5 V.  When the USB power is not plugged in, the CubeSatSim will run under battery power and draw about 250 mA.  Under PSU (Power Supply Unit), the bus voltage will be very close to 5 V and the current around 160 mA.
 
Under Experiments, if the STEM Payload Board is plugged in and the Arduino programmed, it should show STEM Payload OK.  If there is no STEM Payload Board or the Arduino isn’t running the Payload software, it will show as FAIL.  If it is OK, there will be data in the sensors.
 
The +X, +Y, and +Z panels show telemetry on solar panel voltage, current, and, if the STEM Payload status is OK, rotation and acceleration.  The -X, -Y, and -Z only show voltage and current.  A voltage of 0 indicates the sensor is unavailable.  Under no illumination or with no solar panel plugged in, the voltage will read around 1 V.  Under room illumination, you will see around 2 V of voltage.  Under lamp illumination or sunlight, you will see a voltage in the range 3 – 5 V.  You will only see a non-zero current under lamp illumination or sunlight.  LED lamp illumination will be less than 10 mA, while sunlight or halogen lamp illumination can be up to 200 mA.  If the CubeSatSim is at rest, and the STEM Payload OK, the rotation will be close to zero.  Rotating in front of the turntable will show a sequence of peaks as each side faces the lamp or sunlight.  If the CubeSatSim is moved, the rotation values will spike, perhaps as high as +/- 50 dps (degrees per second).  If on the turntable, the Low setting will be about 7-9 dps while the High setting around 10 – 12 dps.  If the CubeSatSim is flat on one side, only one rotation value will be non-zero.  If it is tilted, more than one rotation axis will show a non-zero value.  If it is rotating, the green LED on the STEM Payload board will illuminate, and be off if it is still.  If the CubeSatSim is at rest, and the STEM Payload OK, the acceleration will indicate which way gravity is acting on the CubeSatSim. If it is flat on one side, one value will be close to +/- 1 g while the others will be zero. If it is tilted, more than one axis acceleration will show a value. If the CubeSatSim is jolted, the blue LED on the STEM Payload board will illuminate, and be off if it is not being sharply moved.
 
After a time, in addition to seeing data in the RT (Real-Time) column, you will see data in the MIN and MAX column, which will be the minimum and maximum values of the telemetry since power up or restart.  These values change about once every 10 seconds.
 
Similar data can be displayed in FoxTelem when the CubeSatSim is in BPSK mode and BPSK: Fox/Husky is selected for the Input.  Tuning BPSK is trickier and fewer frames will be decoded compared to FSK. Also, MIN and MAX will not show.  The WOD tab will not show any data.

Command Line Tests:

:white_square_button: Log into your Pi by either:

* Plugging an HDMI monitor (using a mini HDMI adapter) and a keyboard (using an OTG cable)
* Connecting to your Pi using SSH over your WiFi by editing the `wpa_supplicant.conf` file (https://www.raspberrypi.org/documentation/configuration/wireless/headless.md) or running `sudo raspi-config` and selecting System Options then Wireless LAN
* Connecting to your Pi using SSH over a USB cable.  The Micro USB connector plugs into the Pi Zero USB port (NOT the power port) and the USB connector into your computer which has Apple Bonjour installed.

:white_square_button: Start in the Pi home directory.  To make sure you are here, type: `cd`

:white_square_button: Verify your CubeSatSim configuration by typing: `CubeSatSim/config`  The output will tell you which mode is set and print the configuration file sim.cfg

:white_square_button: Verify you can change modes using the command line. Change to FSK mode by typing: `CubeSatSim/config -f`  Then, after verifying that it is in FSK mode, change to BPSK mode by typing: `CubeSatSim/config -b`  

:white_square_button: Change the callsign by typing: `CubeSatSim/config -c` 

:white_square_button: Change the reset count by typing: `CubeSatSim/config -r` Change it to a higher integer - changing to a lower integer will make FoxTelem think it is old data and it won't display it properly.

:white_square_button: Change the latitude and longitude by typing: `CubeSatSim/config -l`  Change to AFSK mode to verify

:white_square_button: Test manually reading the sensors by typing: `CubeSatSim/telem`

:white_square_button: Generate a log file: `CubeSatSim/log`  Verify it is stored in a file by clearing any existing log files `rm CubeSatSim/log.txt` then  `CubeSatSim/log`  then `cat CubeSatSim/log.txt`  

:white_square_button: If you have a CubeSatSim (and not a Lite), check the status of I2C Bus 3 by typing `i2cdetect -y 3 ` You should see sensors listed at 40, 41, 44, and 45.

:white_square_button: Turn on Simulated Telemetry by typing `CubeSatSim/config -m` then typing `y` for yes. In FoxTelem you will see Simulated Mode ON and also the values changing.

:white_square_button: Turn on Simulated Telemetry by typing `CubeSatSim/config -m` then typing `n` for no.

Hardware Tests:

:white_square_button: If the CubeSatSim was shut down using the button and the RBF switch is not inserted, pressing and releasing the button will power it up.  

:white_square_button: Red LED will illuminate when charging cable plugged in. Note: On some older CubeSatSim hardware, the Red LED will illuminate when a solar panel is illuminated.

:white_square_button: Pressing and releasing button will reboot, and CubeSatSim will start back up in 40 seconds in the same mode.  

:white_square_button: Pressing and holding the button until the green LED blinks slowly will shut down the CubeSatSim.  To power back up, either press and release the button, or insert then remove the RBF switch.
 
