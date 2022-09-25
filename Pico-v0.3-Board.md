# Building the Pico v0.3 Board

These are the instructions for building the STEM Payload board.


You will need these tools:

- Safety glasses (to protect eyes while soldering or trimming leads) 
- Soldering iron with fine tip and very thin solder (I use lead-free solder, but leaded solder is easier to work with)
- Flux pen
- Tweezers
- Needle nose pliers (to bend leads and hold parts)
- Side cutters (to trim leads)

Other tools that are helpful:
- Blue mounting putty (to hold components in place while soldering)

## Checklist

The BOM has a sheet "By Steps" which lists the parts needed for each step in order. http://cubesatsim.org/bom  If you have a Google account, you can make a copy of this spreadsheet ("File" then "Make a Copy") and check off each part as you install it.

For example, here is the checklist for this step:



## Assembly

### Video

Here is a video of the assembly part of this step: 

Here is the Pico v0.3 PCB:

First solder the surface mount parts. You will need these tools:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3729.jpeg)

Start with the SAW Filter and the SR_FRS board.  

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3728.jpeg)

Apply liquid flux to the footprint, 

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3731.jpeg)

then place the SAW filter with tweezers. 

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3732.jpeg)

While soldering the first pin, hold the part in place by pressing down with the tweezers.  Once one pin is soldered, the part should stay in place as you solder the remaining parts.  Be careful not to apply too much solder.  If there are any bridges, apply lots of liquid flux then drag the soldering iron across the pins and the bridge should go away.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3735.jpeg)

Next solder the SR_FRS board.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3741.jpeg)

Apply plenty of liquid flux to all pins, then place the part on the pads. Again, solder one pin while holding down the part with the tweezers. Here, I solder the pin on the lower left.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3743.jpeg)

Then, solder one pin on the other side of the part, in this case the lower left pin.  You may need to apply more liquid flux. Keep applying soldering until the whole pad is filled and the solder is a nice triangle that bridges the pin and the pad.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3746.jpeg)

Continue soldering the rest of the pins.  

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3754.jpeg)

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3757.jpeg)

This image shows a good solder joint on the right and a bad one on the left.  On the right see the triangular shape that covers the pad and connects to the pin. On the left, the solder is in a ball and does not make good contact with the pin.  Apply lots of liquid flux and reheat, making sure the pin gets heat. 

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3762.jpeg)

Now, both pins are fixed.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3774.jpeg)

A closeup.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3765.jpeg)

Next, solder the three integrated circuits (IC):

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3775.jpeg)

You will need to bend the pins slightly to insert them in the PCB.  Pay attention to the "dot" on the IC that marks pin 1, and make sure it is in the upper left when the board is in this position.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3783.jpeg)

Solder only one pin on each IC, then double check the pin 1 mark and the IC is inserted correctly before soldering the rest of the pins.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3784.jpeg)

Now, solder the Adafruit Si5351 breakout board using a female socket:

![Si5351](http://countingfromzero.net/amsat/pico0v3/IMG_4093.jpeg)

Solder the 1x7 pin female socket, the insert the 1x7 male pin header and solder onto the Si5351 board

![Si5351](http://countingfromzero.net/amsat/pico0v3/IMG_4094.jpeg)

Next, mount the 1x20 female sockets for the Pico.  NOTE: You can also solder the Pico directly onto the board if you are comfortable drag soldering SMD parts.

![Pico socket](http://countingfromzero.net/amsat/pico0v3/IMG_4095.jpeg)

You can use the male pin headers to space and align the sockets for the Pico.  Or, if you have a Pico with the male headers already soldered in (Pico H), you can plug in the Pico to set the socket spacing and alignment while you solder the first pins.  Solder one pin on each side of the socket, then check alignment before soldering the remaining pins.

For the antenna, either mount the SMA connector, X11, a chip antenna, E1, and a 0 Ohm jumper R28, or cut a length of tape measure to be 1/4 wavelength of 434.9 MHz (16.4cm) as shown here:

![antenna](http://countingfromzero.net/amsat/pico0v3/IMG_4096.jpeg)

Use the screw and nut to secure the tape measure length to the antenna connector:

![Pico socket](http://countingfromzero.net/amsat/pico0v3/IMG_4097.jpeg)

The CubeSatSim can now be tested in FSK and BPSK modes.  The Raspberry Pi Pico needs to be programmed.  Download the latest .UF2 file here:

https://github.com/alanbjohnston/CubeSatSim/releases

To install it, follow these steps:

* Plug your Raspberry Pi Pico into your computer using the micro USB port while holding down the BOOTSEL button (white button on the Pico). It should mount as a drive RPI-RP2.
* Drag the .UF2 file from this release to the Pico flash drive
* You can monitor the serial output using Arduino or a terminal emulator such as PUTTY to see the log files or make configuration changes.

![Testing FSK and BPSK](http://countingfromzero.net/amsat/pico0v3/IMG_4100%202.jpeg)

You should receive a radio signal on 434.9 MHz.  If you have a Ground Station with FoxTelem, you can decode the packets.  You can change modes by typing on the serial port (FSK is f while BPSK is b) or by pressing and holding the BOOTSEL button on the Pico (FSK is two blinks while BPSK is 3 blinks).

Next, install the stacking GPIO header J1:

![stacking GPIO header](http://countingfromzero.net/amsat/pico0v3/IMG_4146.jpeg)

It is inserted on the bottom as shown here:

![stacking GPIO header on bottom](http://countingfromzero.net/amsat/pico0v3/IMG_4147.jpeg)

Flip the PCB over and solder all 40 pins on the top, being careful not to let the solder climb up the pin.  Next, install the 68 Ohm 1/2 Watt resistors R26 and R31.  These resistors are fatter and longer than the other resistors since they have to attenuate the transmitter power. Also install the 180 Ohm R29.

![stacking GPIO header on bottom](http://countingfromzero.net/amsat/pico0v3/IMG_4148.jpeg)

Here's how the look when they are installedL

![attenuator](http://countingfromzero.net/amsat/pico0v3/IMG_4150.jpeg)

Next install the and the J2 1x8 female header for the MPU6050, and the J3 1x4 female header for the BME280.  Solder just one pin, then check to make sure it is straight and fully inserted: 

![headers](http://countingfromzero.net/amsat/pico0v3/IMG_4151.jpeg)

Here's how it looks with the Si5351, BME, and MPU plugged in:

![stacking GPIO header on bottom](http://countingfromzero.net/amsat/pico0v3/IMG_4159.jpeg)

If they aren't already soldered, solder the male pins to the Pico board.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3804.jpeg)

Insert the male pin header into the sockets.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3805.jpeg)

Place the Pico board on top and solder the pins.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3806.jpeg)

Here's how it looks when fully soldered:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3807.jpeg)

Next, install the stacking GPIO header.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3809.jpeg)

The stacking GPIO pin header is inserted on the bottom of the PCB

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3811.jpeg)

and soldered on the top.  Solder one pin on either side, then carefully check that it is fully inserted and straight and mounted on the correct side.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3813.jpeg)

Then solder the remaining pins.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3818.jpeg)

Now install a bunch of resistors:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3819.jpeg)
