These instructions are for the CubeSatSim software for the Raspberry Pi Pico

They include how to install the software, check the software log, and do various debugging.

### Software installation

You will need:
* Raspberry Pi Pico or Pico W microcontroller
* micro USB cable to connect to your computer
* Computer with Arduino IDE running

Here are the steps to install the software image:

* Download the UF2 file with the latest software from here onto your computer: https://github.com/alanbjohnston/CubeSatSim/releases/download/v0.39/cubesatsim.ino.rpipicow.v0.39.uf2
* While holding down the BOOTSEL button (white button on the Pico) plug your Raspberry Pi Pico or Pico W into your computer using the micro USB port
* It should mount as a flash drive called RPI-RP2.
Drag the .UF2 file you downloaded previously to the Pico flash drive
* After a few seconds, the LED on the Pico should flash in Morse Code.  If plugged into a Pico board, the green LED on the Pico board should illuminate and the blue LED on the Pico board should turn on when it is transmitting.

### Viewing Software Logs

The software continuously writes a log file to the serial port.  You can view it on a Computer with the Arduino IDE installed with the Pico boards installed.  


