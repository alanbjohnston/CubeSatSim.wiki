The ARISS Radio Pi is a Raspberry Pi image that can be used for various educational radio activities.

It works on any Pi including Pi 4's, 3's, and 2's, and even Zeros.  However, it runs best on a 3B or 4B.

You will need a micro SD card to write this image onto.  Any 8GB or larger card will work.

First, download the .img.gz file using the URL you have been given. The file is many gigabytes so it will take a while to download.  Don't unzip or extract the file - it can be written to the card as is.

Next, download belana Etcher software here https://www.balena.io/etcher/  It runs on Windows, Mac, and Linux.  You can also use the Linux command line or on Windows Win32DiskImager.

In Etcher, you will need to select the image (the .img.gz file you downloaded), the drive (containing the 8GB or larger micro SD card that you will write the image to), then select Flash:

![balena Etcher flashing Pi image](http://countingfromzero.net/amsat/ariss/ariss-radio-14.png)

This will take a few minutes, and then the card will be ready to put in your Pi.  Make sure power is off to your Pi before you insert the card.

When the Pi is running, you will have a number of ways of using the Pi:

1. You can plug an HDMI monitor, USB keyboard and mouse into the Pi. You may need an HDMI or USB adapter depending on your model of Raspberry Pi. You will then use the graphica user interface.

2. If you can connect your Pi to your network, you can run VNC on a computer and connect to the Pi to get a graphical user interface. I recommend Real VNC Viewer https://www.realvnc.com/en/connect/download/viewer/ which runs on many platforms including iPhone and Andriod phones.  See below for connecting the Pi to your network.

3. If you can connect your Pi to your network, you can run an SSH client on a computer and connect using a command line interface.  You can use the built-in ssh client in Mac or Linux, or the PuTTY client for Windows https://www.putty.org/. See below for connecting the Pi to your network.

## Connecting to Your Network

There are multiple ways to connect your Pi to your network. 

1. If you have a router with an Ethernet port, you can connect your Pi using an Ethernet cable.

2. The Pi is pre-configured for the CubeSatSim WiFi network with a network name SSID of CubeSatSim and a password of amsatao7  If you have this network, or can configure an existing network for this SSID and password, then you will automatically connect.

3. If you have an HDMI monitor, USB keyboard and mouse, you can use them to bring up the graphical user interface.  Click on the WiFi icon in the top left of the screen and select your WiFi network and enter the password.

4. If you know the default private IP address of your Pi, then you can connect your Pi to your PC via an Ethernet cable.  The private IP address will begin with 169 such as 169.254.159.107  You can find this IP address by plugging the Ethernet cable into your computer then mousing over the WiFi icon in the top right corner of the Pi graphical user interface, as shown here:

![Pi Private IP Address](http://countingfromzero.net/amsat/ariss/ariss-radio-private-ip.PNG)

You can then connect to it over the Ethernet cable using this IP address.

## VNC Connection 

To connect to the Pi using VNC, your computer or phone needs to be on the same network as the Pi.  Then, you just enter the hostname (ariss-radio) or IP address (you can get by mousing over the WiFi icon in the top right of the Pi graphical user interface) - the port (5900) and all other parameters can be the default.  For example, to connect using Real VNC Viewer on Windows:

![Real VNC Viewer](http://countingfromzero.net/amsat/ariss/ariss-radio-vnc.png)

You will be prompted for the username, pi, and the password, default raspberry.

## SSH Connection

To connect to the Pi using SSH, your computer or phone needs to be on the same network as the Pi.  Then, you just enter the hostname (ariss-radio) or IP address (you can get by mousing over the WiFi icon in the top right of the Pi graphical user interface).  You can leave the port the default (22).  You might have to enter the username pi and the the password, default raspberry.

## Changing the Password

The first time you login you will get a warning about the default password. 

![Pi Change Password](http://countingfromzero.net/amsat/ariss/ariss-radio-1.png)

You should do is change the password to something unique.  To do this, run the Raspberry Pi Configuration tool by clicking on the Pi in the top left, then selecting Preferences then Raspberry Pi Configuration

![Pi Change Password](http://countingfromzero.net/amsat/ariss/ariss-radio-2.png)

Select the Change Password option and put in your new password:

![Pi Change Password](http://countingfromzero.net/amsat/ariss/ariss-radio-3.png)



