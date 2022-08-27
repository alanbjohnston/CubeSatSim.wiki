# Building the Pico v0.2 Board

These are the instructions for building the Pico board.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3871.jpeg)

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

Here is the Pico v0.2 PCB:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3253.jpeg)
![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3254.jpeg)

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

Now solder the female pin headers for the Pico, BME, and MPU sensors.  NOTE: You can also solder the Pico directly onto the board if you are comfortable drag soldering SMD parts.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3794.jpeg)

You can use the male pin headers to space and align the sockets for the Pico.  Or, if you have a Pico with the male headers already soldered in (Pico H), you can plug in the Pico to set the socket spacing and alignment while you solder the first pins.  Solder one pin on each side of the socket, then check alignment before soldering the remaining pins.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3795.jpeg)

Make sure the BME and MPU female headers are in place before soldering one pin, then checking.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3800.jpeg)

Here's how it looks with the female sockets installed:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3803.jpeg)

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

Now install a bunch of resistors. Make sure the 68 Ohm resistors are rated at 1/2 W - they should be much longer and wider than the other resistors since they need to absorb power from the SR_FRS transmitter board.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3819.jpeg)

Bend the pins since all resistors are mounted vertically:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3821.jpeg)

Bend the pins over slightly and solder only one pin on each resistor, then check to make sure it is fully inserted and aligned.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3824.jpeg)

Trim the leads.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3825.jpeg)

Next, solder two capacitors and two resistors:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3826.jpeg)

The large electrolytic capacitor has one pin marked negative polarity.  Make sure it is installed this way:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3828.jpeg)

Then, install the SMA antenna connector if you are not using the tape measure antenna:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3832.jpeg)

## Initial Testing

With the antenna installed, you can now test the Pico board so far by connecting a micro USB cable:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3838.jpeg)

You can then install the Pico software by following the steps here https://github.com/alanbjohnston/CubeSatSim/releases

## Continuing the Build

Solder the 1x4 male pin header to the BME280 board.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3839.jpeg)

Do the same for the 1x8 male pin header for the MPU6050 board.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3840.jpeg)

The two boards can then be plugged in and tested.  Next, solder the right angle female camera connector

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3840.jpeg)

Then, plug the ESP32-CAM board in as shown:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3844.jpeg)

Next, install and solder the green LEDs.  Make sure the longer pin is inserted in the hole labeled '+'

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3846.jpeg)

Install and solder the blue LEDs

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3847.jpeg)

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3848.jpeg)

Then install the red LED.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3849.jpeg)

Install more resistors:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3850.jpeg)

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3851.jpeg)

Solder the switch and RBF connector.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3852.jpeg)

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3853.jpeg)

And then install the last few components:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3854.jpeg)

The USB-C breadboard is inserted on the bottom of the PCB upside down. Double and triple check this part before soldering in:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3873.jpeg)

## Final Testing

The Pico board can now be fully tested. If the Pico software is installed, you should see all four green and blue LEDs blink on startup, and the green should stay on solid and blue blink when transmitting

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3855.jpeg)


![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3871.jpeg)

