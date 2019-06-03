A Raspberry Pi 3B or 3B+ can be used as a Ground Station for the CubeSat Simulator.

This assumes you have setup and configured your Raspberry Pi Ground Station.

a Pi running Raspbian Stretch.  If not, see the instructions here on how to setup and configure your Pi: https://projects.raspberrypi.org/en/pathways/getting-started-with-raspberry-pi

The Raspberry Pi Ground Station can do the following:
* Use an RTL-SDR to receive telemetry from the CubeSat Simulator.  We use OpenWebRX software.  This software also allows others to receive the telemetry using just a web browser.
* Do automatic decoding of the AFSK 1200 AX.25 telemetry.  This uses multigen-ng software.
* Analyze the CubeSat Simulator telemetry data using LibreOffice Calc
* Connect to the CubeSat Simulator by using the Raspberry Pi as a WiFi hub

## SSH Access to the Raspberry Pi

If it isn't already enabled, you need to enable SSH access to the Pi.  With a connected HDMI monitor, keyboard, and mouse, run sudo raspi-config and set Interface Options to enable SSH.  Reboot.

In order to connect to the Raspberry Pi, you will need SSH client software.  This is built in to Linux and Mac computers, but on Windows, you will need to download and install PuTTY.  Follow the instructions here https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Make sure your GL AR-150 WiFi hub is powered up and the CubeSatSim WiFi is active.  Connect your Raspberry Pi power supply.  If you have a wired Ethernet connection, connect it to the Ethernet jack on the Pi.  Your Pi will turn on as soon as power is supplied.  After about 30 seconds, you will be able to login using SSH.

In order to login to the Pi, you will need to join the same WiFi network as the Pi and you will need to know the IP address of the Pi.  On a PC or laptop, join the CubeSatSim WiFi network.  The password is written on the WiFi hub.  On the Pi case will be written the IP address of the Pi - it will be in the form of 192.168.8.xxx where xxx is a number from 0 to 255.  The login password will also be written there.

Run your SSH client or open PuTTY.  In the Hostname or IP Address field, type in the address of the Pi.  Leave the port at the default of 22.  Click the Open button, and a black window will open and prompt you for a username.  Type pi then hit enter.  Next, enter the password.  You should see a login screen - you are now connected to the Pi.

## Automatic Telemetry Decoding 

Once you have used PuTTY to SSH into the Raspberry Pi, you can run the auto decode script.  When you have a command prompt, such as  `pi@pi-003:`  type 

`cd telem`

then type

![Auto Decode Starting](https://countingfromzero.net/amsat/AutoDecodeStarting.PNG)

`./autodecode.sh`

and you will see the startup results:

![Auto Decode Started](https://countingfromzero.net/amsat/AutoDecodeStarted.PNG)

If the CubeSat Simulator is transmitting telemetry, you will see packets decoded like this:

![Auto Decoding Telemetry](https://countingfromzero.net/amsat/AutoDecodeDecoding.PNG)

You can select and copy and paste them into a spreadsheet for analysis.


## VNC Graphical Remote Access to the Raspberry Pi

VNC is a great way to remotely access your Pi Ground Station.  Download and install the software from https://www.realvnc.com.  Run Real VNC after joining the CubeSatSim Wifi. On the Connect line, enter the IP address of the Pi, a colon, then 5900 then enter:

![VNC Client](https://countingfromzero.net/amsat/VNCClient.PNG)

You will get a Connecting message

![VNC Connecting](https://countingfromzero.net/amsat/VNCConnecting.PNG)

If this is your first time connecting, you will be prompted for the username (pi) and password of the Pi:

![VNC Auth](https://countingfromzero.net/amsat/VNCAuth.PNG)

Once connected, you will see the Raspberry Pi deskop as if you have an HDMI monitor connected!

![VNC Connected](https://countingfromzero.net/amsat/VNCConnected.PNG)



On the Raspberry Pi, the /boot/config.txt file needs to have these two lines added, otherwise, the screen resolution of the VNC screen is only 480x320 pixels.  

`hdmi_group=2`

`hdmi_mode=16`

You also need to install these packages:

`sudo apt-get install realvnc-vnc-server realvnc-vnc-viewer`



Note that VNC does not give you access to the sound from the Raspberry Pi.

From VNC, you can run a terminal window by clicking on a black window icon at the top and run ./autodecode.sh to decode the telemetry.

![VNC Telemetry Received](https://countingfromzero.net/amsat/TelemReceiving.PNG)

After enough telemetry has been decoded, type Control-C to stop the decoding.  Then highlight the desired telemetry, and right click and select Copy.

![VNC Copying Telemetry](https://countingfromzero.net/amsat/TelemCopy.PNG)

Click on LibreOffice Calc (or open) and select the Data Input tab, top left cell.  Right click and select Paste

![VNC Telemetry Paste](https://countingfromzero.net/amsat/TelemPaste.PNG)

Click on OK to select the default options:

![VNC Paste OK](https://countingfromzero.net/amsat/TelemPasteOK.PNG)

The telemetry data will be pasted in the spreadsheet:

![VNC Telemetry Pasted](https://countingfromzero.net/amsat/TelemPasted.PNG)

Click on the Current tab, and wait for the graphs to be drawn and displayed:

![VNC Current Graph](https://countingfromzero.net/amsat/TelemCurrent.PNG)

To graph new data, you will need to highlight the old data in the Data Input tab and right click to Clear Contents:

![VNC Clear Contents](https://countingfromzero.net/amsat/TelemClearContents.PNG)

Click OK to accept the defaults and clear the contents:

![VNC Cleared Contents](https://countingfromzero.net/amsat/TelemClearedContents.PNG)



## Installation of Software on the Raspberry Pi

Here are the steps to install the Ground Station software on the Raspberry Pi

First install OpenWebRX (using the instructions at http://www.n8mdp.com/openwebrx.php):

`sudo apt-get install build-essential git libfftw3-dev cmake libusb-1.0-0-dev nmap`

`git clone git://git.osmocom.org/rtl-sdr.git`

`cd rtl-sdr`

`mkdir build`

`cd build`

`cmake ../ -DINSTALL_UDEV_RULES=ON`

`make`

`sudo make install`

`sudo ldconfig`

`cd ../..`

`sudo bash -c 'echo -e "\n# for RTL-SDR:\nblacklist dvb_usb_rtl28xxu\n" >> /etc/modprobe.d/blacklist.conf'`

`sudo rmmod dvb_usb_rtl28xxu # disable that kernel module for the current session`

`git clone https://github.com/simonyiszk/openwebrx.git`

`git clone https://github.com/simonyiszk/csdr.git`

`cd csdr`

`make`

`sudo make install`

Edit the configuration file:

`vi ../openwebrx/config_webrx.py`

`cd ../openwebrx`


# Running OpenWebRX SDR on Raspberry Pi

`cd telem`

`./sdr.sh`

You will see the script startup:

![SDR Starting](https://countingfromzero.net/amsat/SDRStarting.PNG)

On your laptop connected to the CubeSatSim WiFi, or another laptop, open a web browser such as Chrome or Firefox.  In the address bar type the IP address of the Pi from before (192.168.8.xxx) then type :8073 then hit enter.  The OpenWebRX web page should load as shown here.

![OpenWebRX Starting](https://countingfromzero.net/amsat/OpenWebRXStarting.PNG)

Click on the triangle to start, and you should see the waterfall.  If your CubeSat Simultor is running and transmitting telemetry, you should see data packets arriving, looking like this:

![OpenWebRX Started](https://countingfromzero.net/amsat/OpenWebRXStarted.PNG)

Click on the middle of the packets to move the tuner (Yellow line near the frequency) to tune the telemetry.

![OpenWebRX Tuned](https://countingfromzero.net/amsat/OpenWebRXTuned.PNG)

If your Speaker or headphone is the Default Playback Device in the Windows Sound control panel, you will hear each data packet as it arrives.  If you have VBCable installed and configured, if you make the Cable Input the Default Playback Device in the Sound control panel, and the Cable Output the Default Recording Device in the Sound control panel, then AFSK 1200 Decoder should decode the telemetry packets.

If the python process closes while the web page is open, the waterfall will stop moving, and you will get the WebSocket error in red in the bottom left corner

![OpenWebRX Stopped](https://countingfromzero.net/amsat/OpenWebRXStopped.PNG)

Next, install multimon-ng from http://tubbyaustin.blogspot.com/2013/03/compiling-multimon-ng-for-raspberry-pi.html

`sudo apt-get update`

`sudo apt-get install libpulse-dev libx11-dev qt4-qmake qt4-default`

`sudo apt-get install git cmake build-essential`

`git clone https://github.com/EliasOenal/multimonNG.git`

`cd multimonNG/`

Edit the hdlc.c file by `vi hdlc.c` and change the following line:

`verbprintf(0, ":\n");`

`mkdir build`

`cd build`

`qmake ../multimon-ng.pro`

`make`

`sudo make install`

`cd`

`mkdir telem`

`cd telem`

create a file called `autodecode.sh` and put in it:

`#!/bin/bash`

`# script to auto decode CubeSat Simulator telemetry`

`echo "Script to auto decode CubeSat Simulator telemetry"`

`sudo sudo rtl_fm -f 440.386M -s 22050 -g 48 - | multimon-ng -a AFSK1200 -A -t raw -`

Save this file, then type

`chmod 755 autodecode.sh`

Test the decoder by typing

`./autodecode.sh`

and you should see the decoder running.

Download a copy of the telemtry decoding spreadsheet into the directory:

wget https://github.com/alanbjohnston/CubeSatSim/blob/master/spreadsheet/CubeSatSim%20TLM%20Analysis.xlsx?raw=true -o "CubeSatSim TLM Analysis.xls"

## Decoding Telemetry on the Raspberry Pi

Since the Raspberry Pi comes with LibreOffice Calc pre-installed, you can use the spreadsheet directly in the Raspberry Pi.  You will need to use the Raspberry Pi Desktop, so you will either need to use VNC to login (see above) or connect an HDMI monitor, and USB mouse and keyboard to the Raspberry Pi.

Run Office/LibreOffice Calc using the Desktop by clicking on the Raspberry, Office, LibreOffice Calc:

![LibreOffice Calc Starting](https://countingfromzero.net/amsat/LibreOfficeCalcOpening.PNG)

Open the CubeSat Simulator Telemetry spreadsheet by clicking Open, Recent Documents, and opening any TLM spreadsheet.

![LibreOffice Calc Opening Spreadsheet](https://countingfromzero.net/amsat/LibreOfficeCalcOpeningFile.PNG)

Save the spreadsheet under a different filename, and you are ready to paste in decoded telemetry.

![LibreOffice Calc Ready](https://countingfromzero.net/amsat/LibreOfficeCalcReady.PNG)



Open pi/telem



