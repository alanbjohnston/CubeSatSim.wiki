The CubeSatSim software requires Raspbian Stretch or Buster, full desktop or Lite and the following packages:
- wiringpi
- git
- libasound2-dev
- pi-power-button
- Direwolf
- rpitx

 You will need the following:

- Pi Zero W with 2x20 male pin header soldered in, or Pi Zero WH (Note the software will will work on any Pi except the Pi 4B will work - rpitx does not yet work on the Pi 4B)
- Pi Power supply ( or micro USB cable and wall plug)
- micro SD card 8GB or larger
- HDMI monitor, USB keyboard and mouse (to config WiFi and turn in SSH)
- WiFi access point so you can access the Pi once SSH is enabled.

Setup your Pi using [these instructions](Raspberry-Pi-Configuration) 

Once you have imaged your micro SD card, insert it into the Pi Zero W and connect your power supply.
Perform these steps with just the Pi - don't plug in the Main Board and the other boards until you have completed these steps:

![Pi and Power Supply](http://countingfromzero.net/amsat/vb5/PiZeroPS.JPG)

### Configuring Raspbian Operating System

Once it has connected to the network, log into the Pi using SSH and type:

`sudo apt-get install -y wiringpi git libasound2-dev i2c-tools`

Run raspi-config and enable the I2C bus by selecting Option 5 Interfacing Options and then Option 5 I2C and selecting Y to enable the ARM I2C bus:

`sudo raspi-config`

Select Finish at the bottom to exit raspi-config. Then type:

`sudo cp /boot/config.txt /boot/config.txt.0`

`sudo nano /boot/config.txt`

Use the down arrow key to go down in the file until you find this line:

`# Additional overlays and parameters are documented /boot/overlays/README `

Add the following two lines under it: (NOTE: there seems to be an issue with the i2c-gpio.dtbo file in the latest kernal.  I'm investigating this temporary fix: https://github.com/raspberrypi/firmware/issues/1401.  If adding dtoverlay=i2c-gpio in this step causes your Pi not to boot, then you are encountering this issue)

`dtoverlay=i2c-gpio`

`dtoverlay=pi3-miniuart-bt`

Press Ctrl-X then type `y` then hit Enter to save the file and exit the editor. You should back at the pi@... prompt.

Edit the cmdline.txt file by typing:

`sudo cp /boot/cmdline.txt /boot/cmdline.txt.0`

`sudo nano /boot/cmdline.txt`

Remove the following text in cmdline.txt to prevent a console from running on the serial port:

`console=serial0,115200`

Press Ctrl-X then type `y` then hit Enter to save the file and exit the editor. You should back at the pi@... prompt.

Reboot by typing:

`sudo reboot now`

### Installing Software

After logging back into the Pi, type:

`ls -a /dev/i2c*`

you should see two I2C buses:

`i2c-1  i2c-3`

Continue the install by typing:

`cd`

Then type:

`git clone http://github.com/alanbjohnston/CubeSatSim.git`

`cd CubeSatSim`

`git checkout master`

Create a sim.cfg configuration file with your amateur radio callsign (in place of CALLSIGN in the command below, in all caps, no lower case letters!) by typing:
     
`echo "CALLSIGN" >> sim.cfg`

`echo "ARG1=f" >> .mode`

This will set the telemetry mode to FSK. To set it to AFSK telemetry or BPSK telemetry, change it to `ARG1=a` or `ARG1=b`.  For SSTV mode, change it to `ARG1=s`

Compile the code:

`make rebuild`

`cd`

`git clone https://github.com/alanbjohnston/direwolf.git`

`cd direwolf`

`make -j`

(takes a while)

`sudo make install`

`make install-rpi`

Note that this last command may fail if you are using Raspbian Lite since there is no Desktop (you may get an error such as this "ln: failed to create symbolic link '/home/pi/Desktop/direwolf.desktop': No such file or directory
make: *** [Makefile.linux:727: install-rpi] Error 1"

`cd`

`git clone https://github.com/F5OEO/rpitx.git`

`cd rpitx`

`./install.sh`

(Takes a while).  It will prompt you if you want to modify /boot/config.txt file.  Type a `y` and the script will complete.

`cd`

`git clone https://github.com/alanbjohnston/pi-power-button.git`

`cd pi-power-button`

`./script/install`

To make the demo.sh script run automatically on boot:

`sudo cp ~/CubeSatSim/systemd/cubesatsim.service /etc/systemd/system/cubesatsim.service`

`sudo systemctl enable cubesatsim`

`sudo cp ~/CubeSatSim/systemd/rpitx.service /etc/systemd/system/rpitx.service`

`sudo systemctl enable rpitx`

### Optional Increasing the Swap Space

If you plan to only run your CubeSatSim for short periods of time, you can skip the two steps below.  However, if you plan to do extended demos of more than 30 minutes of continuous transmission, then you should follow the steps below to increase the disk swap space.  These instructions are based on https://arcanesciencelab.wordpress.com/2019/08/03/increasing-swapfile-space-on-the-raspberry-pi-4/  Increasing the swap size on a file system on an SD card is, in general, not a good idea.  However, I have found that the rpitx library stops transmitting within an hour (with no error messages) unless the swap size is increased. This swap increase may shorten the life of your SD card, since an SD card has a limited number of write cycles, and excessive swapping will increase the number of writes.  However, I have so far had no issues.  If you suffer SD card failures that you think are related to this, I would appreciate you letting me know.

To increase the swap size, you need to edit the file /etc/dphys-swapfile using any editor (for example, to use nano type `sudo nano /etc/dphys-swapfile`) and make two changes:

1. On the line beginning `CONF_SWAPSIZE=` remove any value listed here.  This will let linux set the value.
2. Uncomment the line `CONF_SWAPFACTOR=2` by deleting the `#` character at the start of the line.

Then save the file (if using the nano editor, press Ctrl-X then type `y` then hit Enter to save the file and exit the editor).  

On my Pi Zero, after reboot, this increased the swap size from 100M to 883M and allows the rpitx library to run for multiple hours without interruption.  You can check the swap size before and after by using the command `free -h ` You can use any editor, such as nano:

### Completing the Installation

Now reboot for all the changes to take effect:

`sudo reboot now`

After rebooting, tune your radio or SDR to 434.9 MHz FM, and you should receive a signal.  If you are testing with only the Pi, you will just hear Morse Code (CW) of your callsign once.  If you have build the [Main Board](Main-Board) and plugged it in or have build the [TFB](TFB) and plugged it into your Pi, you will hear telemetry as well.

The demo.sh script always starts with the Morse Code callsign, then either sends telemetry in DUV FSK continuously, or it alternates between AFSK 1200 bps telemetry, DUV FSK telemetry, and BPSK telemetry.  On the next reboot of the Pi, the demo.sh script will do the other function.

You can stop the service: 

`sudo systemctl stop cubesatsim`

After rebooting, it will start unless you disable it:

`sudo systemctl disable cubesatsim`
