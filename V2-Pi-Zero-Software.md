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

Pi Imager Steps

First, you will need to download and install the Pi Imager software onto your computer https://www.raspberrypi.com/software/

You will then insert the micro SD card into the SD card reader on your computer.

Then, run the Pi Imager and select the Pi Zero as the computer and the Pi OS Lite as the operating system.  You need to create the user pi and password raspberry.  You will select the WiFi country to US and the SSID to CubeSatSim and the password to amsatao7 (note it is the letter O not the number zero in this password).

After Pi Imager is complete, insert the micro SD card in the Pi Zero and power the Pi Zero with a micro USB cable and it will boot up.

Run SSH to connect to the Pi and login using username pi and password raspberry.

To get the software, type these commands (or cut and paste):

`sudo apt-get update && sudo apt-get dist-upgrade -y`

`sudo apt-get install -y git`

`git clone http://github.com/alanbjohnston/CubeSatSim.git`

`cd CubeSatSim`

`git checkout beta`

You are now ready to install the software.  

`./install`

You will be prompted for your amateur radio callsign.  If you don't have one or just hit Return, the default AMSAT will be used.  The Callsign is transmitted as a CW ID (Morse code) each time the CubeSatSim software starts up.

The installation script will run for quite a while.  It will prompt you if you want to modify /boot/config.txt file.  Type a `y` and the script will complete.  You will need to reboot.

## Logging into your Raspberry Pi

You can customize your software by logging into the Pi.  If you have an HDMI monitor (and mini HDMI adapter or cable) and a USB keyboard (and micro USB to USB adapter or OTG cable), you can access the console directly.

If not, you can access your Pi from a computer using just a USB cable.  This Ethernet over USB service is known as RNDIS on Windows and USB Gadget on Linux. 

On Mac or Linux, you don't need to install any software to use this.  On Windows, you need the mDNS discovery program Bonjour.  If you already have iTunes installed, you should have it.  If not, you can download it from Apple here:

https://support.apple.com/kb/dl999?locale=en_US

Note that it is called Bonjour Printer Services, since that is the most common standalone use for the application. Run the installer and reboot. 

On your Pi Zero, connect a micro USB cable to the inner micro USB connector which is labeled "USB", not the one on the edge labeled PWR IN (Power In) as shown here: 

(TBD)

When you connect the other end of the USB cable to your computer, it will power up the Pi.  After a few moments, you will have network connectivity to your Pi.  For example, in the Terminal Window or Windows Command Prompt, you can type:

`ssh pi@cubesatsim.local`

and you can login using the default password raspberry.  

Sometimes, this doesn't work on Windows - if you are unable to connect after installing the software, try the steps described here: https://fredricraab.wordpress.com/cubesat-simulators/raspberrypi-zero-windows-10-rndis- driver-problems/

Alternatively, you can use a free application such as PuTTY on Windows. Download it here https://www.putty.org/ and open it, setting the Host Name to `cubesatsim.local` and then click Open to connect:

![Pi SSH Login](http://countingfromzero.net/amsat/image/PuTTY.JPG)

 Here is how it looks when you login on Windows using PuTTY after entering the default password raspberry

![Pi SSH Login](http://countingfromzero.net/amsat/vb7/pi_ssh_login.JPG)

You should set your amateur radio callsign which is transmitted as CW telemetry on 434.9 MHz (unless another frequency has been set using the `CubeSatSim/config -F` command)  every time the CubeSatSim software starts up. You should edit the `CubeSatSim/sim.cfg` file to set your own callsign. You can also change localization settings or configure your local WiFi network by running `sudo raspi-config`.  

The CubeSatSim software runs as a systemd service called cubesatsim.service. There is also a rpitx.service which runs as well.  

### Changing the hostname

You should change the hostname by adding your group letter to the hostname.  For example, if you are Group A, change the hostname from `cubesatsim` to `cubesatsimA`.  You can run raspi-config by typing this command:

`sudo raspi-config`

You will see menu like this:

![raspi-config](https://countingfromzero.net/amsat/raspi-config/hostname1.JPG)

Hit the Enter key to select the System Options (or use the up and down arrows if you are on a different option).  You will then see:

![raspi-config](https://countingfromzero.net/amsat/raspi-config/hostname2.JPG)

Use the down arrow to select Hostname then hit Enter.  You will then see this message saying what characters can be used:

![raspi-config](https://countingfromzero.net/amsat/raspi-config/hostname3.JPG)

Hit the Enter key to continue:

![raspi-config](https://countingfromzero.net/amsat/raspi-config/hostname4.JPG)

Now add your Group letter to the hostname then hit Enter or use the down arrow to select the OK button then hit Enter.

![raspi-config](https://countingfromzero.net/amsat/raspi-config/hostname5.JPG)

Use the right arrow to select the Finish button then hit Enter:

![raspi-config](https://countingfromzero.net/amsat/raspi-config/hostname6.JPG)

Hit Enter to select Yes to reboot.  When the Pi reboots in about 30 seconds, you will need to ssh using your new hostname.

From now on, you will need to use this new hostname to SSH into your Pi Zero.

## Configure Transmit Frequency

Use CubeSatSim/config -F to set the frequency so it won't interfere with another CubeSatSim in the room.

Set the Callsign

Set the latitude and longitude





