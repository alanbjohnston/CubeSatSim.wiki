The PCB has components on both sides. This is the top of the PCB, with the AMSAT logo.

1

This is the bottom of the PCB.

2

The silkscreen markings indicating which side to mount the parts.    The exception is the three LEDs which are marked on the top side but should be mounted on the bottom side.

Before any components are soldered onto the board, the Surface Mound Devices (SMD) components for the Band Pass Filter (BPF) must be soldered, if they aren't already soldered on. Here's the board with the SMD components:

3

The first step is the solder the resistors onto the top of the PCB, as shown here.

4

Note that R5, R7, and R9 should be left unconnected.  Next, the micro USB connector, RBF switch, pushbutton switch, and three LEDs should be soldered on the bottom of the PCB.  The micro USB board is first soldered to the 1x5 pin header that came with the board.  One way to easily solder this straight is to use the STEM Payload board along with the 1x6 pin header from one of the INA219 boards as shown here

5

Solder the 1x4 pin header as shown:

6

Next, trim the excess length of the 1x5 pin headers

7

Then, solder the RBF switch (3.5mm audio jack), push button switch, micro USB header, and the three LEDs.  The longer leg on the LED is usually the '+' and should be away from the edge of the PCB

8

Next, solder the stacking header.  The female side of the connector should be on the bottom of the PCB.  The pins are soldered on the top PCB

9

Next, solder the 1x6 pin headers on four of the INA219 boards, using the same approach as for the micro USB board

10

Trim the excess pin header leads.  Then, set the I2C addresses to all four combinations of solder bridges on the A0 and A1 leads.  This will give four I2C addresses: 0x40 (no bridges), 0x41 (A0 bridge only), 0x44 (A1 bridge only), and 0x45 (A0 and A1 bridges) as shown:

11

The four INA219 boards should be soldered onto the bottom of the PCB - the correct address for each one is labeled on the PCB.

12

This completes the bottom of the PCB.  The top of the PCB will look like:

13

Next, solder the 7 1N517 diodes.  Pay attention to the polarity

14

For the three diodes D5, D12, and D13, make sure you mount them as shown here - otherwise, the INA219 board might not sit flat.

15 (need photo)

Next, solder the JST 2.0 connectors, the PTC, and the zener diode, as shown:

16

Then, prepare four more INA219s, setting the four possible addresses as before.  Solder them in, paying attention to the labels on the PCB:

17

Cut 8 individual pin headers, and insert in the board (do not solder yet) for the boost converter board and NiMH charger board as shown:

18

Then, place the boost converter board and NiMH charger board on the pins:

19

Solder the top of the pins:

20

Then solder the bottom of the pins.  The bottom of the PCB should look like this:

21

And the top should look like this:

22

The main PCB is now complete!











