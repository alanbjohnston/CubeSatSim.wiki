# Welcome to the CubeSatSim wiki!

Here you will find documentation about this project and detailed install instructions.

If you don't have the time or money to build a CubeSat Simulator that transmits real telemetry, you can build a CubeSat Simulator Lite! https://github.com/alanbjohnston/CubeSatSim/wiki/CubeSat-Simulator-Lite 

## Hardware:

Raspberry Pi Zero W (Any Pi 3 will also work although it will draw much more current from your solar panels) https://www.raspberrypi.org/products/raspberry-pi-zero-w/ Order a Pi Zero W without the GPIO header installed to save having to unsolder it.

MoPower UPS V2 board for the Pi http://www.allspectrum.com/mopower/ Order the Add-On INA219 Current Sensor so that you can monitor the 5 V power rail current supply. In your order notes, ask for a board without the GPIO header installed - this will save you having to unsolder it.  You will also need a 2x20 stackable header - see below.

Brandenburg Tech Raspberry Pi Digital Transceiver Board https://brandenburgtech.wordpress.com/

RTL-SDR with antenna (or other SDR dongle such as FUNcube, AirSpy, LimeSDR Mini, etc) https://www.rtl-sdr.com/


## Software Install Instructions

### Raspberry Pi Zero W installation

These instructions assume we are starting with a new Raspberry Pi, out of the box.  If you are using an existing Pi with software installed, you need to be careful of resource conflicts.  This application uses both IC2 buses, the SPI bus, and the UART.  Any software that uses them could potentially conflict. Also, the boards used assume a particular GPIO pin mapping, so any software that remaps them could cause failures. Bluetooth must also be disabled (see below).

Start by going through the initial Pi install steps covered here.

https://www.raspberrypi.org/help/

If you are using a Raspberry Pi Zero W, then you will most likely need a mini HDMI to HDMI adapter, and a micro USB to USB adapter (USB OTG micro B to A cable) so you can connect a monitor and a keyboard/mouse (to plug both in, you will need a USB hub. There is only one micro USB port on the Pi Zero, and it is next to the mini HDMI connector.  The other connector is only for micro USB power input, which we won't use since we will supply the Pi Zero through the GPIO connector.  Alternatively, it is possible to switch them, unplugging and plugging as necessary).  Also, the Pi Zero W usually comes without the GPIO pins installed.  In order to stack all the boards, don't install these pins.  Instead, install a stackable header.

Once your Pi is setup and configured for your locality, we suggest connecting it to a WiFi network so you can SSH into it.  Note that you will need to know the IP address of the Pi in order to connect. Sometimes this means logging into your router config page and looking at a list of connected devices for the Pi. To enable SSH, run:

``sudo raspi-config``

And under `Interface Options` select `SSH` then `Enable`.

Next shutdown the Pi:

``sudo shutdown now``

And disconnect your micro USB power source.  


### MoPower UPS board installation

From now on, you will use the MoPower UPS board which supplies 5V power through pin 2 of the GPIO board.  **DO NOT plug in the USB power source as well!**

Since you will need to stack the Digital Transceiver for the Raspberry Pi on top of the MoPower UPS board, you will need to unsolder the 2x5 pin GPIO header on the MoPower UPS board and solder in a 2x20 stackable header (make sure you solder it in with the pins facing the same way!).  In order to get current telemetry on the CubeSat Sim, you will need to bend two of the GPIO connector pins (pins 3 and 5) on the MoPower UPS board so that when you plug the Digital Transceiver board into it, they do not make contact.  If you do not want to bend pins, you just won't get any current telemetry.  See this picture:

![](https://countingfromzero.net/amsat/bent_pins.jpg)

This picture also shows wires soldered to SW3 (Switch 3) on the MoPower Board.  This allows a momentary SPST push button switch to be mounted on the CubeSat frame for shutdown and reboot.  If the Solar Power Board is going to be used, the DC Input will not use the barrel connector on the MoPower board, but instead will plug into a barrel connector that connects to the Solar Power Board, connector J4.  90 degree female header pins should be installed on the Vin2 input on the MoPower Board to provide DC power input to the MoPower Board.  See this image:

![MoPower Board Vin2 Wiring](https://countingfromzero.net/amsat/MoPower_Vin2_Wiring.jpg)

Plug in the modified MoPower V2 UPS board into the GPIO connector of the Pi Zero W. Carefully connect the NiMH battery (could be a 9V or six AA or AAA batteries in series).  Follow the software install instructions from http://www.allspectrum.com/mopower/ which are reproduced here:

`cd `

``wget http://www.allspectrum.com/mopower-hw2/mopower-ups-v0.94-build-07-07-2018.tar``

`tar -xf mopower-ups-v0.94-build-07-07-2018.tar`

`cd mopower`

`sudo ./INSTALL-Raspbian.sh`

When it asks if you want to reboot, type `y`.

`sudo apt-get -y install python-pip`

`sudo pip install pi-ina219==1.1.0`

`sudo raspi-config`

under Interface Options enable I2C. Reboot:

`sudo reboot now`

After logging back in, see if the battery logging is working by typing:

`sudo cat /run/shm/mopower/mopower-upslog.detail`

You should see a series of lines like this:

`09/24/2018 18:49:11 09/24/2018 18:49:18 VIN=15.09 VBATT=7.77 5V=5.02/576/2786 UPTIME=1027,0.01 PWR_CMD=0 TMD_SHTDWN=0 CPU_TMP=50.46 CRCPASS=1 SHOW_DATA_OUTPUT=0.934 9 24 2018 18 49 18 2 1027 1 1 0 0 1 15.09 7.77 7.32 0 0 0 0 300 20 0 52 43 60 239 1 1 76 0 0 0 0.000 CRCVALUE=17674 COMPUTEDCRC=17674`

If your DC charger is plugged in, you will see VIN of about 15 V.  Otherwise, the VIN voltage will be near the `VBATT` voltage.  If your INA219 current and voltage sensor built into the MoPower board is working, you will see the 5V= line indicating the Raspberry Pi 5V power rail voltage/current (in mA)/power (in mW).


### Digital Transceiver for the Pi

Next, follow the instructions in https://brandenburgtech.files.wordpress.com/2018/05/getting-started-with-the-digital-transceiver-for-the-raspberry-pi.pdf  You don't have to clone the examples archive, but you can if you want to play around with the Digital Transceiver board and write your own code.

Plug the Digital Transceiver board into the MoPower UPS V2 board. **Make sure you have bent GPIO pins 3 and 5 on the MoPower board so that they do not plug into the Digital Pi GPIO connector.**  If you don't, the INA219 current and voltage sensor will stop working, and there will be no 5V= field in the detail logs.

The main steps for installing the Digital Transceiver board are listed here:

`sudo raspi-config`

 • Change User Password – always a good idea, especially if SSH is enabled

 • Boot Options → Desktop / CLI – set to your preferences

 • Localisation Options → Change Locale – set to en_US.UTF-8 UTF-8 or you locality

 • Localisation Options → Change Timezone – set to desired timezone

 • Localisation Options → Change Keyboard Layout – set to Generic 104-key PC → Other → English (US) → English (US) then accept the default keyboard or your keyboard type

 • Localisation Options → Change Wi-fi Country – set to desired location 

 • Interfacing Options  → SSH – enable

 • Interfacing Options → SPI – enable

 • Interfacing Options → I2C – enable 

When asked if you want to reboot, select Yes.  After rebooting:

`cd /boot `

`sudo cp config.txt config.txt.0 # create a backup before changing the file `

`sudo vi config.txt # you may use nano or another text editor `

Search for overlays to find this line:

`# Additional overlays and parameters are documented /boot/overlays/README `

Add the following lines under it:

`dtoverlay=i2c-gpio `

`dtoverlay=pi3-disable-bt`

`dtparam=i2c_vc=on`

Save the file and exit the editor.  Reboot using:

`sudo reboot `

after reboot

`ls -a /dev/i2c*`

you should see three I2C buses:

`i2c-0 i2c-1  i2c-3`

Note: i2c-0 is used by Raspberry Pi HATs to access the EEPROM at address 0x50.  We use the i2c-0 bus for additional I2C sensors, avoiding the address 0x50.

Install I2Ctools:

`sudo apt-get install -y i2c-tools `

Next install the wiringPi library. The instructions for installing the wiringPi library are at  http://wiringpi.com/download-and-install/ but are reproduced here:

`sudo apt-get purge wiringpi`

`hash -r`

`cd`

`git clone git://git.drogon.net/wiringPi`

`cd ~/wiringPi`

`git pull origin`

`./build`

After it compiles, the library is ready to use.  Now get the CubeSatSim code from the repository:

`cd`

`git clone http://github.com/alanbjohnston/CubeSatSim.git`

`cd CubeSatSim`

`make rebuild`

To hear CW telemetry (Morse code), tune your radio or SDR to 435.297 MHz and enter:

`./radiocw`

To stop, Ctrl-C.  To hear AFSK telemetry (X.25 data), your radio or SDR to 440.389 MHz FM, and you should receive telemetry from the CubeSat Sim:

`./radioafsk`

See below for SDR# decode screenshots.

If you want the Sim to start automatically on boot, you will need to setup the systemd by following these steps:

`sudo cp systemd/cubesatsim.service /lib/systemd/system/cubesatsim.service`

`sudo chmod 644 /lib/systemd/system/cubesatsim.service`

`sudo systemctl daemon-reload`

`sudo systemctl enable cubesatsim.service`

In order to stop, use:

`sudo systemctl stop cubesatsim`

To restart, use:

`sudo systemctl start cubesatsim`

To disable the service so it does not restart on next boot:

`sudo systemctl disable cubesatsim`

And to re-enable again:

`sudo systemctl enable cubesatsim`


## Ground Station Setup

The easiest ground station is a PC running SDR software with a RTL-SDR USB dongle.  For example, on Windows, SDR# (SDR-Sharp) can be used.  It can be downloaded for free at:

https://airspy.com/?ddownload=3130

The drivers need to be installed manually for the RTL-SDR USB dongle before you plug it in.  The instructions are:

https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/

After you have installed the drivers and plugged in the RTL-SDR, run SDR# and select the Source as RTL-SDR (USB) and click the Play icon (triangle) at the top.  On the Radio section, select CW and 435 MHz to hear the Morse, or select NFM and 440 MHz to hear the AFSK 1200 X.25 telemetry.  See the screenshots below:

![SDR# Decoding CW Telemetry](http://countingfromzero.net/amsat/sdrsharp.JPG)

![SDR# Decoding AFSK Telemetry](http://countingfromzero.net/amsat/SDR_AFSK.JPG)


Once your RTL-SDR is configured, you can share it over your network by running rtl_tcp.  To install it:

`httpget http://osmocom.org/attachments/download/2242/RelWithDebInfo.zip`

`unzip -o RelWithDebInfo.zip -d rtl-sdr`

`cd rtl-sdr`

You need to know the IP address of your PC.  If it is 192.168.1.10, then run (as administrator?) the rtl_tcp server by:

`rtl_tcp.exe -a 192.168.1.10`

On another PC connected to the same network (i.e. same WiFi or Ethernet), run SDR# and select Source of RTL-SDR (TCP).
 In the Settings (Gear icon), put in the IP address in the Host setting (e.g. 192.168.1.10).  You can then connect and tune in.





