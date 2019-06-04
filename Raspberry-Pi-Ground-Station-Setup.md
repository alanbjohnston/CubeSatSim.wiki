A Raspberry Pi 3B or 3B+ can be used as a Ground Station for the CubeSat Simulator.

This assumes you have a Pi running Raspbian Stretch.  If not, see the instructions here on how to setup and configure your Pi: https://projects.raspberrypi.org/en/pathways/getting-started-with-raspberry-pi  Note that unless you change it, the default login is username pi and password raspberry.

The Raspberry Pi Ground Station can do the following:
* Use an RTL-SDR to receive telemetry from the CubeSat Simulator.  We use OpenWebRX software.  This software also allows others to receive the telemetry using just a web browser.
* Do automatic decoding of the AFSK 1200 AX.25 telemetry.  This uses multigen-ng software.
* Analyze the CubeSat Simulator telemetry data using LibreOffice Calc
* Connect to the CubeSat Simulator by using the Raspberry Pi as a WiFi hub

## SSH Access to the Raspberry Pi

If it isn't already enabled, you need to enable SSH access to the Pi.  With a connected HDMI monitor, keyboard, and mouse, run `sudo raspi-config`

And under `Interface Options` select `SSH` then `Enable`.

![raspi-config](https://countingfromzero.net/amsat/raspi-config-1.png)
![raspi-config](https://countingfromzero.net/amsat/raspi-config-2a.png)
![raspi-config](https://countingfromzero.net/amsat/raspi-config-3a.png)
![raspi-config](https://countingfromzero.net/amsat/raspi-config-3b.png)
![raspi-config](https://countingfromzero.net/amsat/raspi-config-4.png)

Say yes to rebooting if prompted, otherwise type `sudo reboot now`.

In order to connect to the Raspberry Pi, you will need SSH client software.  This is built in to Linux and Mac computers, but on Windows, you will need to download and install PuTTY.  Follow the instructions here https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Make sure your GL AR-150 WiFi hub is powered up and the CubeSatSim WiFi is active.  Connect your Raspberry Pi power supply.  If you have a wired Ethernet connection, connect it to the Ethernet jack on the Pi.  Your Pi will turn on as soon as power is supplied.  After about 30 seconds, you will be able to login using SSH.

In order to login to the Pi, you will need to join the same WiFi network as the Pi and you will need to know the IP address of the Pi.  On a PC or laptop, join the CubeSatSim WiFi network.  The password is written on the WiFi hub.  On the Pi case will be written the IP address of the Pi - it will be in the form of 192.168.8.xxx where xxx is a number from 0 to 255.  The login password will also be written there.

Run your SSH client or open PuTTY.  In the Hostname or IP Address field, type in the address of the Pi.  Leave the port at the default of 22.  Click the Open button, and a black window will open and prompt you for a username.  Type pi then hit enter.  Next, enter the password.  You should see a login screen - you are now connected to the Pi.

## SSH Access to the Raspberry Pi

VNC gives you a remote graphical interface to the Raspberry Pi.  You need to enable it by typing

`sudo raspi-config`

and selecting Interface Options then Enable VNC.

You will also need to install VNC software by typing:

`sudo apt-get install realvnc-vnc-server realvnc-vnc-viewer`

Also, the /boot/config.txt file needs to have these two lines added, otherwise, the screen resolution of the VNC screen is only 480x320 pixels.  

`hdmi_group=2`

`hdmi_mode=16`

Note that VNC does not give you access to the sound from the Raspberry Pi.

From VNC, you can run a terminal window by clicking on a black window icon at the top.

## Installation of Software on the Raspberry Pi

Here are the steps to install the Ground Station software on the Raspberry Pi

First install OpenWebRX (using the instructions at http://www.n8mdp.com/openwebrx.php), which are reproduced here.  You should copy and paste this commands to avoid typing mistakes.  Note that to paste in PuTTY is a right mouse click.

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

Next, install multimon-ng from http://tubbyaustin.blogspot.com/2013/03/compiling-multimon-ng-for-raspberry-pi.html

`sudo apt-get update`

`sudo apt-get install libpulse-dev libx11-dev qt4-qmake qt4-default`

`sudo apt-get install git cmake build-essential`

`git clone https://github.com/alanbjohnston/multimon-ng.git`

`cd`

`cd multimonNG/`

Edit the hdlc.c file by running `vi hdlc.c` and change the following line:

`verbprintf(0, ":\n");`

Save the file, then compile it:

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

Download a copy of the telemetry decoding spreadsheet into the directory by typing:

`wget https://github.com/alanbjohnston/CubeSatSim/blob/master/spreadsheet/CubeSatSim%20TLM%20Analysis.xlsx?raw=true -o "CubeSatSim TLM Analysis.xls"`

create a file called `sdr.sh` and put in it:

`#!/bin/bash`

`# script to run OpenWebRX SDR`

`echo -e "Script to run OpenWebRX SDR for CubeSat Simulator Ground Station\n\n"`

`echo -e "Connect to CubeSatSim WiFi and open browser to http://192.168.8.245:8073\n"

`cd ../openwebrx`

`sudo python openwebrx.py`

Save this file, then type

`chmod 755 sdr.sh`

Test the SDR by typing

`./sdr.sh`





