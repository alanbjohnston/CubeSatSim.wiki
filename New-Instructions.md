The PCB has components on both sides. This is the top of the PCB, with the AMSAT logo.

1

This is the bottom of the PCB.

2

The silkscreen markings indicating which side to mount the parts.    The exception is the three LEDs which are marked on the top side but should be mounted on the bottom side.

Before any components are soldered onto the board, the Surface Mound Device (SMD) components for the Band Pass Filter (BPF) must be soldered, if they aren't already soldered on. Here's the board with the SMD components:

3

The first step is the solder the resistors onto the top of the PCB, as shown here.

4

Note that R5, R7, and R9 should be left unconnected.  Next, the micro USB connector, RBF switch, pushbutton switch, and three LEDs should be soldered on the bottom of the PCB.  The micro USB board is first soldered to the 1x5 pin header that came with the board.  One way to easily solder this straight is to use the STEM Payload board along with a 1x6 pin header from one of the INA219 boards as shown here:

5

Solder the 1x5 pin header as shown:

6

Next, trim the excess length of the 1x5 pin headers

7

Then, solder the RBF switch (3.5mm audio jack), push button switch, micro USB header, and the three LEDs.  The longer leg on the LED is usually the '+' and should be away from the edge of the PCB:

8

Next, solder the stacking GPIO header.  The female side of the connector should be on the bottom of the PCB.  The pins are soldered on the top PCB:

9

Next, solder the 1x6 pin headers on four of the INA219 boards, using the same approach as for the micro USB board:

10

Trim the excess pin header leads.  Then, set the I2C addresses to all four combinations of solder bridges on the A0 and A1 bridge pads.  This will give four I2C addresses: 0x40 (no bridges), 0x41 (A0 bridge only), 0x44 (A1 bridge only), and 0x45 (A0 and A1 bridges) as shown:

11

The four INA219 boards should be soldered onto the bottom of the PCB - the correct address for each one is labeled on the PCB, which are, clockwise from the top right, 0x45, 0x40, 0x41, and 0x44.

12

This completes the bottom of the PCB.  The top of the PCB will look like this:

13

Next, solder the 7 1N517 diodes.  Pay attention to the polarity, as shown in this closeup of the three diodes D5, D12, and D13, showing how to mount them so they do not get in the way of the -Y INA219 board:

14

With all the diodes soldered in:

15 

Next, solder the 8 JST 2.0 connectors, the PTC, and the zener diode, as shown:

16

Then, prepare four more INA219s, setting the four possible addresses as before.  Solder them in, paying attention to the labels on the PCB, which is from top right going clockwise: 0x45, 0x44, 0x41, and 0x40:

17

Cut 8 individual pin headers, and insert in the board (do not solder yet) for the 5V boost converter board and NiMH charger board as shown:

18

Then, place the 5V boost converter board and NiMH charger board on the pins:

19

Solder the top of the pins:

20

Then solder the bottom of the pins.  The bottom of the PCB should look like this:

21

And the top should look like this:

22

The main PCB is now complete!











