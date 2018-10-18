Welcome to the CubeSatSim wiki!

Here you will find documentation about this project and detailed install instructions.

Hardware:

Raspberry Pi Zero W (Any Pi 3 will also work although it will draw much more current from your solar panels)
MoPower UPS V2 
Brandenburg Tech Raspberry Pi Digital Transceiver Board
RTL-SDR with antenna (or other SDR dongle such as FUNcube, AirSpy, LimeSDR Mini, etc)

Software Install Instructions

These instructions assume we are starting with a new Raspberry Pi, out of the box.  If you are using an existing Pi with software installed, you need to be careful of resource conflicts.  This software uses both IC2 buses, the SIP bus, and the UART.  Any software that uses them could potentially conflict. Also, the boards used assume a particular GPIO pin mapping, so any software that remaps them could cause failures.

Start by going through the initial Pi install steps covered here.

    https://www.raspberrypi.org/help/

If you are using a Raspberry Pi Zero W, then you will most likely need a mini HDMI to HDMI adapter, and a micro USB to USB adapter so you can connect a monitor and a keyboard/mouse (to plug both in, you will need a USB hub.  Alternatively, it is possible to switch them, unplugging and plugging as necessary).  Also, the Pi Zero W usually comes without the GPIO pins installed.  In order to stack all the boards, don't install these pins.  Instead, install a stackable header.

Once your Pi is setup and configured for your locality, we suggest connecting it to a WiFi network so you can SSH into it.  Note that you will need to know the IP address of the Pi in order to connect. Sometimes this means logging into your router config page and looking at a list of connected devices for the Pi. To enable SSH, run:

sudo raspi-config

And under User Interface Options select SSH then Enable.

Next shutdown the Pi and disconnect your USB power source.  From now on, you will use the MoPower UPS board which supplies 5V power through pin 2 of the GPIO board.  DO NOT plug in the USB power source as well!

Plug in the MoPower V2 UPS board into the GPIO connector. Carefully connect the NiMH battery (could be a 9V or six AA or AAA batteries in series).  Follow the software install instructions from http://www.allspectrum.com/mopower/ which are reproduced here:

# wget desired client software (make sure you are in /home/pi/ directory)
	$ wget http://www.allspectrum.com/mopower-hw2/mopower-ups-v0.94-build-07-07-2018.tar
# UNTAR FILE
	$ tar -xf mopower-ups-v0.94-build-07-07-2018.tar
# You will now have a mopower directory, cd to it and run the install program, reboot when asked..
	$ cd mopower
	$ sudo ./INSTALL-Raspbian.sh
# A manual install can be done by following instructions in INSTALL-Raspbian.txt
# This was tested on RASPBIAN STRETCH versions up to 2018-06-27, others may need 
# modification per the requirements of your operating system.

# CURRENT SENSOR OPTION - Run the following to install the INA219 libraries.
	$ sudo apt-get -y install python-pip
	$ sudo pip install pi-ina219==1.1.0
		# NOTE the above command installs version 1.1.0 of the pi-ina219 libraries, version 1.2.0 currently has a problem with i2c bus numbers on the Pi
		# You can check your currently installed version by running "sudo pip show pi-ina219"

	$ sudo raspi-config
    		# under interface options enable I2C

# This was tested on RASPBIAN STRETCH version up to 2018-06-27, others may be similar

Next, follow the instructions in https://brandenburgtech.files.wordpress.com/2018/05/getting-started-with-the-digital-transceiver-for-the-raspberry-pi.pdf  You don't have to clone the examples archive, but you can if you want to play around with the Digital Transceiver board and write your own code.

The main steps are listed here:


