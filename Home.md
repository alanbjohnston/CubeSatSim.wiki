# Welcome to the CubeSatSim wiki!

Here you will find documentation about this project and detailed install instructions.

## Hardware:

Raspberry Pi Zero W (Any Pi 3 will also work although it will draw much more current from your solar panels)
MoPower UPS V2 
Brandenburg Tech Raspberry Pi Digital Transceiver Board
RTL-SDR with antenna (or other SDR dongle such as FUNcube, AirSpy, LimeSDR Mini, etc)

## Software Install Instructions

These instructions assume we are starting with a new Raspberry Pi, out of the box.  If you are using an existing Pi with software installed, you need to be careful of resource conflicts.  This software uses both IC2 buses, the SIP bus, and the UART.  Any software that uses them could potentially conflict. Also, the boards used assume a particular GPIO pin mapping, so any software that remaps them could cause failures.

Start by going through the initial Pi install steps covered here.

    https://www.raspberrypi.org/help/

If you are using a Raspberry Pi Zero W, then you will most likely need a mini HDMI to HDMI adapter, and a micro USB to USB adapter so you can connect a monitor and a keyboard/mouse (to plug both in, you will need a USB hub.  Alternatively, it is possible to switch them, unplugging and plugging as necessary).  Also, the Pi Zero W usually comes without the GPIO pins installed.  In order to stack all the boards, don't install these pins.  Instead, install a stackable header.

Once your Pi is setup and configured for your locality, we suggest connecting it to a WiFi network so you can SSH into it.  Note that you will need to know the IP address of the Pi in order to connect. Sometimes this means logging into your router config page and looking at a list of connected devices for the Pi. To enable SSH, run:

``sudo raspi-config``

And under User Interface Options select SSH then Enable.

Next shutdown the Pi and disconnect your USB power source.  From now on, you will use the MoPower UPS board which supplies 5V power through pin 2 of the GPIO board.  DO NOT plug in the USB power source as well!

Plug in the MoPower V2 UPS board into the GPIO connector. Carefully connect the NiMH battery (could be a 9V or six AA or AAA batteries in series).  Follow the software install instructions from http://www.allspectrum.com/mopower/ which are reproduced here:

``cd /home/pi/``

``wget http://www.allspectrum.com/mopower-hw2/mopower-ups-v0.94-build-07-07-2018.tar``

`tar -xf mopower-ups-v0.94-build-07-07-2018.tar`

`cd mopower`

`sudo ./INSTALL-Raspbian.sh`

`sudo apt-get -y install python-pip`

`sudo pip install pi-ina219==1.1.0`

`sudo raspi-config`

under Interface Options enable I2C


Next, follow the instructions in https://brandenburgtech.files.wordpress.com/2018/05/getting-started-with-the-digital-transceiver-for-the-raspberry-pi.pdf  You don't have to clone the examples archive, but you can if you want to play around with the Digital Transceiver board and write your own code.

The main steps are listed here:

`sudo raspi-config`

 • Change User Password – always a good idea, especially if SSH is enabled

 • Boot Options → Desktop / CLI – set to your preferences

 • Boot Options → Wait for Network at Boot – turning this on will slow the boot process but ensures the network is available for any applications that start

 • Localisation Options → Change Locale – set to en_US.UTF-8 UTF-8

 • Localisation Options → Change Timezone – set to desired timezone

 • Localisation Options → Change Keyboard Layout – set to Generic 104-key PC → Other → English (US) → English (US) then accept the default keyboard 

 • Localisation Options → Change Wi-fi Country – set to desired location 

 • Interfacing Options  → SSH – enable

 • Interfacing Options → SPI – enable

 • Interfacing Options → I2C – enable 

`cd /boot `

`sudo cp config.txt config.txt.0 # create a backup before changing the file `

`sudo vi config.txt # you may use nano or another text editor `

Search for overlays to find this line:

`# Additional overlays and parameters are documented /boot/overlays/README `

Add the following line under it:

`dtoverlay=i2c-gpio `


