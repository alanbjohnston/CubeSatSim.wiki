These instructions are for the CubeSatSim software for the Raspberry Pi Pico processor.

They include how to install the software, check the software log, and do various debugging.

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/pkRaLOhVt7UtOx_pVWrADokj6eF4wynQ8r6GzR7WiWpFuARf9__RyNq9Ycu1V-9twrJhF3V-2dXteKUU.dWDcDTxSqbp3Bd3A?autoplay=true&startTime=1680193028000)

### Software installation

You will need:
* Raspberry Pi Zero W
* micro USB cable to connect to your computer
* Computer with Arduino IDE running
* micro SD card
* Computer with micro SD card reader or USB adapter

Here are the steps to install the software image:

## Installation Script Option Steps

You can start with any version of Raspberry Pi OS (Desktop or Lite), although a Pi Zero or Pi Zero W should only run Lite.  Your Pi will need to have internet access to update settings and install packages.

### Pi Imager Steps

First, you will need to download and install the Pi Imager software onto your computer https://www.raspberrypi.com/software/

You will then insert the micro SD card into the SD card reader on your computer.

Then, run the Pi Imager and select the Pi Zero as the computer and the Pi OS Lite as the operating system.  You need to create the user `pi` and password `raspberry`.  You will select the WiFi country to `US` and the SSID to `CubeSatSim` and the password to `amsatao7` (note it is the letter O not the number zero in this password).  Set the hostname to cubesatsim plus letter of your group.  For instance, if you are Group A, set the hostname to `cubesatsima`

After Pi Imager is complete, remove the micro SD card from your computer and insert it in the Pi Zero and power the Pi Zero with a micro USB cable and it will boot up.

## Logging into your Raspberry Pi

You can customize your software by logging into the Pi.  If you put in the WiFi information in the Pi Imager, the Pi Zero should automatically join the CubeSatSim WiFi network.  You will need your computer to also join this WiFi network using the same SSID and password.

If you have an HDMI monitor (and mini HDMI adapter or cable) and a USB keyboard (and micro USB to USB adapter or OTG cable), you can access the console directly.

If not, you can access your Pi from a computer using just a USB cable.  This Ethernet over USB service is known as RNDIS on Windows and USB Gadget on Linux. 

On Mac or Linux, you don't need to install any software to use this.  On Windows, you need the mDNS discovery program Bonjour.  If you already have iTunes installed, you should have it.  If not, you can download it from Apple here:

https://support.apple.com/kb/dl999?locale=en_US

Note that it is called Bonjour Printer Services, since that is the most common standalone use for the application. Run the installer and reboot. 

On your Pi Zero, connect a micro USB cable to the inner micro USB connector which is labeled "USB", not the one on the edge labeled PWR IN (Power In).

When you connect the other end of the USB cable to your computer, it will power up the Pi.  After a few moments, you will have network connectivity to your Pi.  For example, in the Terminal Window or Windows Command Prompt, you can type (if you are Group A):

`ssh pi@cubesatsima.local`

and you can login using the default password `raspberry`.  

Sometimes, this doesn't work on Windows - if you are unable to connect after installing the software, try the steps described here: https://fredricraab.wordpress.com/cubesat-simulators/raspberrypi-zero-windows-10-rndis- driver-problems/

Alternatively, you can use a free application such as PuTTY on Windows. Download it here https://www.putty.org/ and open it, setting the Host Name to `cubesatsim.local` and then click Open to connect:

![Pi SSH Login](http://countingfromzero.net/amsat/image/PuTTY.JPG)

 Here is how it looks when you login on Windows using PuTTY after entering the default username `pi` and password `raspberry`

![Pi SSH Login](http://countingfromzero.net/amsat/vb7/pi_ssh_login.JPG)

To install the software, type these commands (or cut and paste to avoid typos):

`sudo apt-get update && sudo apt-get dist-upgrade -y`

`sudo apt-get install -y git`

`git clone http://github.com/alanbjohnston/CubeSatSim.git`

`cd CubeSatSim`

`git checkout beta`

You are now ready to install the software.  

`./install`

You will be prompted for your amateur radio callsign.  Check your Wiki to see what to enter. If you don't have one or just hit Return, the default AMSAT will be used.  The Callsign is transmitted as a CW ID (Morse code) each time the CubeSatSim software starts up.

You will also be prompted for your latitude and longitude - look it up and enter it for the APRS data packets.

After you enter the information, the installation script will run for quite a while.  It will prompt you if you want to modify /boot/config.txt file.  Type a `y` and the script will complete.  You will need to reboot.  After the reboot, you will have to login again using SSH.

## Configure Transmit Frequency

Check your Wiki to see if you need to change the default transmit frequency so it won't interfere with another CubeSatSim in the room. If you do, you will type the command `CubeSatSim/config -F `to change the transmit frequency from the default 434900 kHz.   







