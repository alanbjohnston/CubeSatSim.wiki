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

## VNC Connection 

