A Raspberry Pi 3B or 3B+ can be used as a Ground Station for the CubeSat Simulator.

This assumes you have a Pi running Raspbian Stretch.  If not, see the instructions here on how to setup and configure your Pi: https://projects.raspberrypi.org/en/pathways/getting-started-with-raspberry-pi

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


## VNC Graphical Remote Access to the Raspberry Pi

VNC is a great way to remotely access your Pi Ground Station.  Download and install the software from https://www.realvnc.com.  On the Raspberry Pi, the /boot/config.txt file needs to have these two lines added, otherwise, the screen resolution of the VNC screen is only 480x320 pixels.  You also need to install these packages:

sudo apt-get install realvnc-vnc-server realvnc-vnc-viewer

hdmi_group=2
hdmi_mode=16

Note that VNC does not give you access to the sound from the Raspberry Pi.



