These instructions are to build a Raspberry Pi Touch Screen Ground Station based on the Fox-in-a-Box v4 disk image.

If images on this page fail to load, you can [download this PDF](https://cubesatsim.org/pages/Raspberry%20Pi%20Touch%20Screen%20Ground%20Station%20-%20alanbjohnston:CubeSatSim%20Wiki.pdf).

## Video

Here is a [video of this](https://youtu.be/8kgpkz_UZQw).

## Parts

Here's what you need:

* Raspberry Pi 4 (or Raspberry Pi 5) Single Board Computer.  Any RAM amount is fine.
* Micro SD card with Fox-in-a-Box v4 disk image (FIABv4)
* Sunfounder 7" Touch Screen with Speakers
* RTL-SDR radio dongle
* Antenna for RTL-SDR
* USB extender cable
* Raspberry Pi power supply
* Wireless mouse
* two AAA batteries for mouse

Here's how the parts look:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9967.jpeg)

## Steps

Here's the parts to put together the Touchscreen:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0008.jpeg)

The first step is to plug the Pi 4 (or Pi 5) into the back of the touch screen:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0007.jpeg)

Here's how it looks:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0001.jpg)

Next plug the HDMI adapter and the USB adapter into the Pi and the touch screen as shown:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0006.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0005.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0002.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9992.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9995.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9996.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9999.jpeg)

Next, attach four nylon standoffs to the touchscreen back using four screws:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9991.jpeg)

Here's how it looks:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9990.jpeg)

Then place the screen on top and secure with four screws:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9989.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9988.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9987.jpeg)

Here are the rest of the parts that we will plug in:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0009.jpeg)

Start with the USB extender cable:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9986.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9985.jpeg)

Then plug the RTL-SDR into the USB cable and screw the SMA antenna into the RTL-SDR:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9979.jpeg)

Flip the mouse upside and remove the plastic cover:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9982.jpeg)

Unplug the colored USB receiver and plug it into a USB port on the Pi:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0145.jpeg)

Put two AAA batteries into the mouse:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9980.jpeg)

Put the cover back on and slide the switch to the ON position:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9983.jpeg)

Plug the micro SD card into the Pi:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9979.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_0143.jpeg)

Plug the USB-C power supply into the Pi:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9978.jpeg)

Power up the Pi and you will see the AMSAT background then FoxTelem will run:

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9973.jpeg)

![Ground Station](https://cubesatsim.org/v2/gs/IMG_9974.jpeg)

The Ground Station is now ready to use!

If you are running on a Pi 4, you should open a command line (black rectangle icon in top left) and type this command:

       sudo raspi-config nonint do_browser chromium

If you don't have a USB keyboard to plug in, you can use the built-in soft keyboard under the Raspberry Menu / Accessories / Keyboard.  Here's a [video of typing this command](https://drive.google.com/file/d/1IbL8-Q4Krx2pz7OYAPIjAxZLa7a0ifHx/view?usp=sharing) the result where the WebSDR runs as Chromium instead of Firefox (which runs too slowly on a Pi 4).

When your Raspberry Pi is connected to the internet, type these three commands to update the software to the latest:

        cd
        cd CubeSatSim
        git pull

Here's a [video of testing it](https://youtu.be/KMjQzJLp0A8).

