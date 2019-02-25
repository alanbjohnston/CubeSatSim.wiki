# Solar Power Board Assembly Instructions

## Steps:

1. Break 40 pin extra long male breakaway header into two 20 pin headers, and use for GPIO connector.  Solder into place, being careful that the two rows are parallel and at right angle to the board (A 2x20 pin stackable header could be inserted into them a short way to ensure this).  After it cools, test plugging Pi Zero W board with stackable header into the PCB. Note: not every pin needs to be soldered: required pins: 1,2,3,4,5,6,9,14,20,25,27,28,30,34,39.

![PCB with GPIO header installed](https://countingfromzero.net/amsat/steps/0a.jpg)

2. Break 40 pin regular length male breakaway header into 1x 12 pin (A combined J1 and J2 connector), 2x 2 pin (J3, J4), and 1x 5 pin (J5). Solder J1/J2, and J3, J4, and J5 into board.

![PCB with J1 - J5 installed](https://countingfromzero.net/amsat/steps/1a.jpg)

4. Break off 4 single pins from the regular length male breakaway header and solder into the four terminals of the PCB U1 for the Boost Converter Module for IN+, IN-, OUT+, and OUT-.  

![PCB with U1 headers installed](https://countingfromzero.net/amsat/steps/2a.jpg)

3. Solder resistors R1 and R2 vertically.

![PCB with R1 and R2 installed](https://countingfromzero.net/amsat/steps/3a.jpg)

Mount Boost Converter Module U1 onto the pins and solder in place.

![PCB with Boost Converter installed](https://countingfromzero.net/amsat/steps/4a.jpg)

5. Solder diodes D1, D2, D3, D4, and D5 vertically.  Cathode (marked by a band on diode package) goes into the square hole (on left), while the Anode goes into the round hole (on right). Note: some solar panels have a built in diode, in which case the diode can be replaced with a jumper wire.

![PCB with Diodes installed](https://countingfromzero.net/amsat/steps/5a.jpg)
![PCB with Diodes Closeup](https://countingfromzero.net/amsat/steps/7.jpg)

6. Cut 90 degree breakaway headers into 6x 6 pin lengths.  

![PCB with 90 Degree Headers](https://countingfromzero.net/amsat/steps/8.jpg)

7. Set the correct I2C bus address on the 6x INA219 boards by adding solder to jumpers to bridge A0 and A1 as needed.  See instructions at https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout/assembly (Note: do not use the pins and connectors that came with the INA219 board).  Set the jumpers using this list:
* J7 X+ Board: Bus /dev/i2c-1 Address = 0x40 Offset = binary 00000 (no jumpers required)
* J8 Y+ Board: Bus /dev/i2c-1 Address = 0x41 Offset = binary 00001 (bridge A0)
* J9 Z+ Board: Bus /dev/i2c-1 Address = 0x44 Offset = binary 00100 (bridge A1)
* J10 Vbatt Board: Bus /dev/i2c-1 Address = 0x45 Offset = binary 00101 (bridge A0 and A1)
* J11 X- Board: Bus /dev/i2c-0 Address = 0x40 Offset = binary 00000 (no jumpers required)
* J12 Y- Board: Bus /dev/i2c-0 Address = 0x41 Offset = binary 00001 (bridge A0)

8. Solder the 6 pin 90 degree headers into the boards so the pins face downward.

![PCB with Diodes Closeup](https://countingfromzero.net/amsat/steps/9.jpg)

9. Cut two 40 pin female headers into 1x 5 pin (J6), 6x 6 pin (J7, J8, J9, J10, J11, J12).  See https://www.instructables.com/id/How-to-cut-pin-headers/ for good tips on how to sacrifice one pin to ensure the cut header has full stregth. 

![PCB with Female Headers](https://countingfromzero.net/amsat/steps/10.jpg)

Solder J7-J12 onto the board.

![PCB with J7-J12](https://countingfromzero.net/amsat/steps/11.jpg)

10. Test fit the INA219 boards vertically into connectors J7 through J12, but do not leave them plugged in.

![PCB with Sensor Boards](https://countingfromzero.net/amsat/steps/12.jpg)
![PCB with Sensor Boards](https://countingfromzero.net/amsat/steps/13.jpg)
