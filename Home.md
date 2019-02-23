# Welcome to the CubeSatSim wiki!

Here you will find documentation about this project and detailed install instructions.

If you don't have the time or money to build a CubeSat Simulator that transmits real telemetry, you can build a [CubeSat Simulator Lite](CubeSat-Simulator-Lite)!

## Parts List

Raspberry Pi Zero W CPU (can be purchased as a kit, but don't get one with the GPIO header installed. Any Pi 3 will also work although it will draw much more current from your solar panels) https://www.raspberrypi.org/products/raspberry-pi-zero-w/ You will also need a 2x20 stackable header - see below.)

16GB micro SD Card with Raspian Stretch (we recommend Raspbian Stretch Lite version https://www.raspberrypi.org/downloads/raspbian/)

Mini HDMI to HDMI adapter cable (so you can connect your Pi to a monitor, a right angle one is handy but not necessary)

Micro USB Male to USB Female adapter cable, also known as an OTG cable (so you can connect a keyboard or mouse, a right angle one is handy but not necessary)

2x20 pin stackable header GPIO, Quantity: 2 (needed for the Pi Zero W and the MoPower V2 UPS board) 

Digital Pi Transceiver board 

MoPower V2 UPS board for Pi (http://www.allspectrum.com/mopower/ Order the Add-On INA219 Current Sensor so that you can monitor the 5 V power rail current supply. In your order notes, ask for a board without the GPIO header installed - this will save you having to unsolder it.  You will also need a 2x20 stackable header - see below.)

AC/DC power adapter 15V (order with the MoPower to ensure compatibility)

9V NiMH battery

2.5mm PCB standoff set (sizes: 2x20mm, 12x11mm,  6x5mm, 14 nuts)

OpenWrt WiFi Hub (GL-iNET GL-AR150 or similar)

RTL-SDR USB dongle for PC ( https://www.rtl-sdr.com/ or other SDR dongle such as FUNcube, AirSpy, LimeSDR Mini, etc) 

Ethernet cable

SMA Antenna 433MHz, Quantity: 2


## Software Install Instructions

### Raspberry Pi Zero W installation

[Raspberry Pi Configuration](Raspberry-Pi-Configuration)

These instructions assume we are starting with a new Raspberry Pi, out of the box.  If you are using an existing Pi with software installed, you need to be careful of resource conflicts.  This application uses both IC2 buses, the SPI bus, and the UART.  Any software that uses them could potentially conflict. Also, the boards used assume a particular GPIO pin mapping, so any software that remaps them could cause failures. Bluetooth must also be disabled (see below).

Start by going through the initial Pi install steps covered here.

https://www.raspberrypi.org/help/

Your Pi will have a username of `pi` and a default password of `raspberry` unless you change the password.

If you are using a Raspberry Pi Zero W, then you will most likely need a mini HDMI to HDMI adapter, and a micro USB to USB adapter (USB OTG micro B to A cable) so you can connect a monitor and a keyboard/mouse (to plug both in, you will need a USB hub. There is only one micro USB port on the Pi Zero, and it is next to the mini HDMI connector.  The other connector is only for micro USB power input, which we won't use since we will supply the Pi Zero through the GPIO connector.  Alternatively, it is possible to switch them, unplugging and plugging as necessary).  Also, the Pi Zero W usually comes without the GPIO pins installed.  In order to stack all the boards, don't install these pins.  Instead, install a stackable header.

Plug a monitor (through HDMI mini adapter) and a mouse (through the USB micro to USB adapter, using the connector closest to the HDMI connector) to the Raspberry Pi Zero W.  Insert the micro SD card (at least 16GB preloaded with NOOBS or Raspbian Stretch) into the Pi.  Then connect a power cord into the other micro USB connector and the Pi will turn on - the green LED will flicker.

On the monitor, after some flashing colors you will see a message saying welcome to Raspberry Pi.  You will need to to make some initial configurations using the mouse and keyboard.  Click Next to begin.  First you will need to Set the Country: select United States, American English, and New York Time Zone then click Next.  Next is a Change of Password setting, click Next.  Then you can Select a WiFi Network - choose the WiFi name from the list.  Now you will need to unplug the mouse and plug in the keyboard to enter the WiFi password.  After you click Next, you will have an option to Update Software - this will take a while and when it is finished, you will need to click OK to reboot.

After the reboot, check to see if you are connected to the WiFi and what your IP address is so you can SSH into it.  Note that you will need to know the IP address of the Pi in order to connect. 

After the reboot, you will either have a login screen (black screen with Username prompt) or the graphical user interface.  If you have the graphical user interface, click on the black Terminal icon in the top left of the screen and a black window will open. Click on that window, then unplug the mouse and plug in the keyboard.


After you are logged into your Pi using the keyboard and monitor, you can type:

`sudo raspi-config`

And under `Interface Options` select `SSH` then `Enable`.

Back at the command prompt, type

`ifconfig`

And look for the IP address (it will probably be `192.168.x.y` where x and y are numbers 0-255 although it could be `10.x.y.z` or have other forms)

Next shutdown the Pi by typing:

`sudo shutdown now`

and disconnect your micro USB power source.  


### MoPower UPS board installation

From now on, you will use the MoPower UPS board which supplies 5V power through pin 2 of the GPIO board.  **DO NOT plug in the USB power source as well!**

Since you will need to stack the Digital Transceiver for the Raspberry Pi on top of the MoPower UPS board, the MoPower UPS board needs to have a stackable header installed. If your MoPower UPS board has a 2x5 pin GPIO header installed, you will need to unsolder and remove it.  If you ordered a MoPower UPS board without a GPIO connector, then you can skip this step.

Carefully solder in a 2x20 stackable header (make sure you solder it in with the pins facing the same way!).  In order to get current telemetry on the CubeSat Sim, you will need to bend two of the GPIO connector pins (pins 3 and 5) on the MoPower UPS board so that when you plug the Digital Transceiver board into it, they do not make contact.  If you do not want to bend pins, you just won't get any current telemetry.  See this picture:

![](https://countingfromzero.net/amsat/bent_pins.jpg)

This picture also shows wires soldered to SW3 (Switch 3) on the MoPower Board.  This allows a momentary SPST push button switch to be mounted on the CubeSat frame for shutdown and reboot.  If the Solar Power Board is going to be used, the DC Input will not use the barrel connector on the MoPower board, but instead will plug into a barrel connector that connects to the Solar Power Board, connector J4.  90 degree female header pins should be installed on the Vin2 input on the MoPower Board to provide DC power input to the MoPower Board.  See this image:

![MoPower Board Vin2 Wiring](https://countingfromzero.net/amsat/MoPower_Vin2_Wiring.jpg)

Plug in the modified MoPower V2 UPS board into the GPIO connector of the Pi Zero W. Carefully connect the NiMH battery (could be a 9V or six AA or AAA batteries in series). A yellow LED will blink for a few seconds then go out.  Plug in the DC power adapter to the MoPower Board.  The Pi will boot up.  SSH into the Pi and login.

Follow the software install instructions from http://www.allspectrum.com/mopower/ which are reproduced here:

`cd `

``wget http://www.allspectrum.com/mopower-hw2/mopower-ups-v0.94-build-07-07-2018.tar``

If you get an error saying ``wget: command not found``  then you will need to install wget by typing:

`sudo apt-get install wget`

and typing `y` when prompted.

`tar -xf mopower-ups-v0.94-build-07-07-2018.tar`

`cd mopower`

`sudo ./INSTALL-Raspbian.sh`

When it prompts `You must reboot for the changes to take effect, reboot now? (y/n)`, type `y`. You will need to log back into the Pi, then type:

`sudo apt-get -y install python-pip`

`sudo pip install pi-ina219==1.1.0`

`sudo raspi-config`

under Interface Options enable I2C. Reboot:

`sudo reboot now`

After logging back in, see if the battery logging is working by typing:

`sudo cat /run/shm/mopower/mopower-upslog.detail`

You should see a series of lines like this:

`09/24/2018 18:49:11 09/24/2018 18:49:18 VIN=15.09 VBATT=7.77 5V=5.02/576/2786 UPTIME=1027,0.01 PWR_CMD=0 TMD_SHTDWN=0 CPU_TMP=50.46 CRCPASS=1 SHOW_DATA_OUTPUT=0.934 9 24 2018 18 49 18 2 1027 1 1 0 0 1 15.09 7.77 7.32 0 0 0 0 300 20 0 52 43 60 239 1 1 76 0 0 0 0.000 CRCVALUE=17674 COMPUTEDCRC=17674`

With the DC power adapter is plugged in, you will see VIN of about 15 V. If your INA219 current and voltage sensor built into the MoPower board is working, you will see the 5V= line indicating the Raspberry Pi 5V power rail voltage/current (in mA)/power (in mW).

If you unplug the DC power adapter, you will now be running on the battery alone.  The log will show VIN drop to about the same voltage as VBATT, which will gradually get lower as the battery discharges.  Plug the DC power adapter back in to save the battery. 

To set the charging settings, type:

`mpcmd CHARGE_STOP_BVOLTS=9.6`

`mpcmd CHARGE_START_BVOLTS=9.4`

`mpcmd SETTINGS_UPS_V_OR=1`

`mpcmd EEPROM SAVE`

This will save these charging settings so they will still be in effect after a reboot.  If you want a yellow LED on the MoPower board to blink a message via Morse code, for example, AMSAT or your call sign, type:

`mpcmd MORSE=AMSAT`

Note that this setting is reset after a reboot.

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

When asked if you want to reboot, select Yes.  After rebooting, log back in and type:

`sudo cp /boot/config.txt /bootconfig.txt.0`

`sudo nano config.txt`

Use the down arror key to go down in the file until you find this line:

`# Additional overlays and parameters are documented /boot/overlays/README `

Add the following three lines under it:

`dtoverlay=i2c-gpio`

`dtoverlay=pi3-disable-bt`

`dtparam=i2c_vc=on`

Type Control-X then `y` then hit Enter to save the file and exit the editor.  Reboot by typing:

`sudo reboot`

after logging back in, type:

`ls -a /dev/i2c*`

you should see three I2C buses:

`i2c-0 i2c-1  i2c-3`

Note: i2c-0 is used by Raspberry Pi HATs to access the EEPROM at address 0x50.  We use the i2c-0 bus for additional I2C sensors, avoiding the address 0x50.

Next, install I2Ctools by typing:

`sudo apt-get install -y i2c-tools`

If it is already installed, you might get a message saying `i2c-tools is already the newest version` which is fine.
 
Next install the wiringPi library. The instructions for installing the wiringPi library are at  http://wiringpi.com/download-and-install/ but are reproduced here:

`sudo apt-get purge wiringpi`

Again, if it is not installed, you might get a message saying `Package 'wiringpi' is not installed, so not removed
` which is fine.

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

`git pull origin`

`make rebuild`

To hear CW telemetry (Morse code), tune your radio or SDR to 435.297 MHz and enter:

`./radiocw`

Note: the CW telemetry should not be used, as it uses an older library and can cause the code to lock up.  If this happens, you will need to reboot the Pi.

If you don't have a Digital Transceiver board plugged into your Pi, you will get the error:

`ERROR: No AX5043 RF chip found`

To stop, Ctrl-C.  

To hear AFSK telemetry (X.25 data), your radio or SDR to 440.389 MHz FM, and you should receive telemetry from the CubeSat Sim:

`./radioafsk`

See below for SDR# decode screenshots.

### Autoboot Configuration

To make the CubeSat Simulator transmit automatically on boot, follow these steps to setup systemd, which were derived from https://www.mauras.ch/systemd-run-it-last.html

On the Pi, if you are not already in this directory:

`cd ~/CubeSatSim/systemd`

`sudo cp custom.target /etc/systemd/system/custom.target`

`sudo mkdir /etc/systemd/system/custom.target.wants`

`sudo cp cubesatsim.service /etc/systemd/system/custom.target.wants/cubesatsim.service`

`sudo systemctl isolate custom.target`

`sudo ln -sf /etc/systemd/system/custom.target /etc/systemd/system/default.target`

Now after a reboot (`sudo reboot now`), the demo.sh script will run automatically, and the console will log to ~/CubeSatSim/log.txt To see it:

`tail ~/CubeSatSim/log.txt`

You can see the service running by typing:

`sudo systemctl status cubesatsim.service`

You should see `Active: active (running)`.  Also the PID will be displayed, which you can use to kill the process if you want to stop it.  You will need to Control-C out of this screen to get back to the prompt.

If you want to make changes to the auto boot script, edit the demo.sh script.






