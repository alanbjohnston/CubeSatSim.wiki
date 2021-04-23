There are two ways to get the CubeSatSim software for your Pi.

One option is to download the disk image file and write it to a 16GB or larger micro SD card.  The image is based on Raspberry Pi OS (Rasbian) Lite, dated November 2020. All the software is installed, you just need to login to change your password and set your amateur radio callsign if you have one.  You can run the ./update.sh script to update all packages and update and compile the latest CubeSatSim software.

The other option is to start with any Raspberry Pi OS (Rasbian) image and run the installation script ./install.sh which will install and compile all the related software.  This includes the following packages:
- wiringpi
- git
- libasound2-dev
- pi-power-button
- Direwolf
- rpitx
- python3-pip 
- python-smbus

## Disk Image Option Steps

You can write a pre-built Raspberry Pi disk image to your SD card.  Your Pi then should boot up immediately and run the CubeSatSim software.  You can configure a few settings, but it will run right away.

You will need a micro SD card with at least 16GB of capacity and a micro SD card writer and free software such as balenaEtcher: https://www.balena.io/etcher/ You will need to have administrator privileges on your computer in order to do this.

The image file is larger than 1GB, but with balenaEtcher you can write it from the URL without having to download it first.  When you run balenaEtcher, select the Flash from URL option with this URL: https://cubesatsim.org/cubesatsim.iso.gz  Insert your micro SD card - the card will be erased in the process of writing.  Click on Select Target and select your SD card writer.  The Size shown here should match the size of your micro SD card.

![balenaEtcher](http://countingfromzero.net/amsat/image/balenaetcher.JPG)

Then select Flash to begin writing.  You will need to input your administrator password, then the write will begin.  It will take a while.

Alternatively, you can first download the disk image by opening https://cubesatsim.org/cubesatsim.iso.gz in your web browser, then choose the Flash from File option in balenaEtcher then select the image file you downloaded.

You can then insert the micro SD card in your Pi and it will boot and run the CubeSatSim software.  NOTE: in order to transmit telemetry, you will need to have your Pi plugged into the CubeSatSim Main board or CubeSatSim Lite board.  If you don't, it will only transmit the callsign in CW (Morse Code) once at the start.

You can customize your software by logging into the Pi.  If you have an HDMI monitor (and mini HDMI adapter or cable) and a USB keyboard (and micro USB to USB adapter or OTG cable), you can access the console directly.

If not, you can access your Pi from a computer using just a USB cable.  This Ethernet over USB service is known as RNDIS on Windows and USB Gadget on Linux. 

On Mac or Linux, you don't need to install any software to use this.  On Windows, you need the mDNS discovery program Bonjour.  If you already have iTunes installed, you should have it.  If not, you can download it from Apple here:

https://support.apple.com/kb/dl999?locale=en_US

Note that it is called Bonjour Printer Services, since that is the most common standalone use for the application. Run the installer and reboot.

On your Pi Zero, connect a micro USB cable to the inner micro USB connector which is labeled "USB", not the one on the edge labeled PWR IN (Power In) as shown here:  

![Pi Zero Power](http://countingfromzero.net/amsat/image/board-power.jpg)

When you connect the other end of the USB cable to your computer, it will power up the Pi.  After a few moments, you will have network connectivity to your Pi.  For example, in the Terminal Window or Windows Command Prompt, you can type:

`ssh pi@cubesatsim.local`

and you can login using the default password raspberry.  Alternatively, you can use a free application such as PuTTY on Windows. Download it here https://www.putty.org/ and open it, setting the Host Name to `cubesatsim.local` and then click Open to connect:

![Pi SSH Login](http://countingfromzero.net/amsat/image/PuTTY.JPG)

 Here is how it looks when you login on Windows using PuTTY after entering the default password raspberry

![Pi SSH Login](http://countingfromzero.net/amsat/vb7/pi_ssh_login.JPG)

You should set your amateur radio callsign which is transmitted as CW telemetry on 434.9 MHz every time the CubeSatSim software starts up. You should edit the `CubeSatSim/sim.cfg` file to set your own callsign. You can also change localization settings or configure your local WiFi network by running `sudo raspi-config`.  

The CubeSatSim software runs as a systemd service called cubesatsim.service. There is also a rpitx.service which runs as well.  See below for operating instructions.

## Installation Script Option Steps

You can start with any version of Raspberry Pi OS (Desktop or Lite), although a Pi Zero or Pi Zero W should only run Lite.  Your Pi will need to have internet access to update settings and install packages.

To get the software follow these steps:

`sudo apt-get update && sudo apt-get dist-upgrade -y`

`sudo apt-get install -y git`

`git clone http://github.com/alanbjohnston/CubeSatSim.git`

`cd CubeSatSim`

`git checkout master`

You are now ready to install the software.  In the following command, CALLSIGN is your amateur radio callsign in all capitals, if you have one.  If you don't you can put some other word which will be transmitted as a CW ID.

`./install.sh CALLSIGN`

The installation script will run for quite a while.  It will prompt you if you want to modify /boot/config.txt file.  Type a `y` and the script will complete.  You will need to reboot.

### Optional Increasing the Swap Space

If you plan to only run your CubeSatSim for short periods of time, you can skip the two steps below.  However, if you plan to do extended demos of more than 30 minutes of continuous transmission, then you should follow the steps below to increase the disk swap space.  These instructions are based on https://arcanesciencelab.wordpress.com/2019/08/03/increasing-swapfile-space-on-the-raspberry-pi-4/  Increasing the swap size on a file system on an SD card is, in general, not a good idea.  However, I have found that the rpitx library stops transmitting within an hour (with no error messages) unless the swap size is increased. This swap increase may shorten the life of your SD card, since an SD card has a limited number of write cycles, and excessive swapping will increase the number of writes.  However, I have so far had no issues.  If you suffer SD card failures that you think are related to this, I would appreciate you letting me know.

To increase the swap size, you need to edit the file /etc/dphys-swapfile using any editor (for example, to use nano type `sudo nano /etc/dphys-swapfile`) and make two changes:

1. On the line beginning `CONF_SWAPSIZE=` remove any value listed here.  This will let linux set the value.
2. Uncomment the line `CONF_SWAPFACTOR=2` by deleting the `#` character at the start of the line.

Then save the file (if using the nano editor, press Ctrl-X then type `y` then hit Enter to save the file and exit the editor).  

On my Pi Zero, after reboot, this increased the swap size from 100M to 883M and allows the rpitx library to run for multiple hours without interruption.  You can check the swap size before and after by using the command `free -h ` You can use any editor, such as nano:

### Using the CubeSatSim

Now reboot for all the changes to take effect:

`sudo reboot now`

After rebooting, tune your radio or SDR to 434.9 MHz FM, and you should receive a signal.  If you are testing with only the Pi, you will just hear Morse Code (CW) of your callsign once (or the default AMSAT if you didn't supply one to the install script or edit the CubeSatSim/sim.cfg file.  If you have build the [Main Board](Main-Board) and plugged it in or have build the [TFB](TFB) and plugged it into your Pi, you will hear telemetry as well.

On the Main Board, the green LED will be on when the CubeSatSim software is running. The red LED when charging is occurring either through the micro USB or through the solar panels. The blue LED will illuminate when the CubeSatSim is transmitting.

The push button with the pi-power-button software will cause the Pi to reboot, change telemetry mode, or shutdown. Pressing and holding the pushbutton will make the green power LED blink first once, then two times, then three times, then blinks slowly. Depending on when you release the button, different things will happen. Here's what happens if you:

Press and release (don't hold button in at all): reboots CubeSatSim. The green LED will go out, and after 30 seconds, the CubeSatSim will be transmitting again.

Press and release after one blink of green LED: switches to AFSK telemetry mode. After about 5 seconds, the telemetry mode will switch to AFSK.

Press and release after two blinks of green LED: switches to FSK mode. After about 5 seconds, the telemetry mode will switch to FSK.

Press and release after three blinks of green LED: switches to BPSK mode. After about 5 seconds, the telemetry mode will switch to BPSK.

Press and release after green LED begins slow blinking: shuts down CubeSatSim.

Once the CubeSatSim shuts down, the RBF pin can then be safely inserted. Removing the RBF pin or pressing the push button will cause the CubeSatSim to start up again. It will use the same mode it was running when it was shutdown.

You can also change the telemetry mode using the command line. Edit the `CubeSatSim/.mode` file and change the value to change the mode. A value of `ARG1=a` will give you AFSK, `ARG1=f` will give you FSK, and `ARG2=b` gives BPSK. After saving the .mode file, restart the cubesatsim service to switch the mode by typing:

`sudo systemctl restart cubesatsim`

Note that to get FoxTelem to decode BPSK, you need to be in BPSK Fox/Husky mode (depending on which version of FoxTelem). Also, you usually need to click on the center of the FFT. For the first 30 seconds, it is just a carrier, so there will be no lock. After that, it should lock and the Phasor will show a line that jumps around, and the Frame count should start increasing at the bottom of the FoxTelem window.

You can stop the service: 

`sudo systemctl stop cubesatsim`

After rebooting, it will start unless you disable it:

`sudo systemctl disable cubesatsim`
