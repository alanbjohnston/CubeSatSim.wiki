Schematic:

![CubeSat Simulator Solar Panel Board Schematic](https://raw.githubusercontent.com/alanbjohnston/CubeSatSim/master/kicad/cubesatsim_solar_board.png)

Note The Raspberry Pi has 3 I2C buses, and I am using two of them, /dev/i2c-1 and /dev/i2c-3.  On /dev/i2c-1, J7, J8, J9, and J10 are addresses 0x40, 0x41, 0x44, and 0x45. These are a minimal set of sensors on the X+, Y+, and Z+ solar panels and the NiMH battery. The Digital Transceiver board uses address 0x48 on this bus as a temperature sensor which is used in the telemetry.  If a X- and Y- solar panel is present, then J11 and J12 are used on the /dev/ic2-3 bus with addresses 0x40 and 0x41.  The addresses are set on the INA219 boards by solder jumpers - see the Addressing the Boards section of  [https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout/assembly](https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout/assembly).  I don't know why the addressing skips 0x42 and 0x43.



Building Information:

KiCad files [https://github.com/alanbjohnston/CubeSatSim/tree/master/kicad](https://github.com/alanbjohnston/CubeSatSim/tree/master/kicad)

Here are some mockups of the PCB layout showing how I plan to mount the INA219 boards vertically

![PCB Mockup](https://countingfromzero.net/amsat/board_mockup.jpg)
![](https://countingfromzero.net/amsat/board_mockup2.jpg)

Here is a preliminary (untested) PCB board design:

![PCB Layout](https://raw.githubusercontent.com/alanbjohnston/CubeSatSim/master/kicad/PCB.png)


