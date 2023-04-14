These instructions are for the CubeSatSim software for the Raspberry Pi Pico processor.

They include how to install the software, check the software log, and do various debugging.

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/pkRaLOhVt7UtOx_pVWrADokj6eF4wynQ8r6GzR7WiWpFuARf9__RyNq9Ycu1V-9twrJhF3V-2dXteKUU.dWDcDTxSqbp3Bd3A?autoplay=true&startTime=1680193028000)

### Software installation

You will need:
* Raspberry Pi Pico or Pico W microcontroller
* micro USB cable to connect to your computer
* Computer with Arduino IDE running

Here are the steps to install the software image:

* Download the UF2 file with the latest software from here onto your computer: https://github.com/alanbjohnston/CubeSatSim/releases/download/v0.40/cubesatsim.ino.rpipicow.v0.40.uf2
* While holding down the BOOTSEL button (white button on the Pico) plug your Raspberry Pi Pico or Pico W into your computer using the micro USB port
* It should mount as a flash drive called RPI-RP2.
Drag the .UF2 file you downloaded previously to the Pico flash drive
* After a few seconds, the LED on the Pico should flash in Morse Code.  Here is a short [Pico Flashing Video](https://countingfromzero.net/amsat/CubeSatSim%20Pico%20Flashing.MOV)

* If plugged into a Pico board, the green LED on the Pico board should illuminate and the blue LED on the Pico board should turn on when it is transmitting.

### Viewing Software Logs

The software continuously writes a log file to the serial port.  You can view it on a Computer with the Arduino IDE by running the Serial Monitor.

The board selected doesn't really matter. It could be the Raspberry Pi Pico or Pico W if you have it installed.  If you don't, you could  just select the Arduino Uno board.

You will need to select the Port after you plug the Pico in with the micro USB cable to your computer.

Click on the Serial Monitor icon to open it.  You should set the baud rate to 115200 using the drop down menu.

Here's what you will see from the start when the Pico boots up not plugged into anything (the version number may be slightly different):

<img width="982" alt="Screen Shot 2023-04-01 at 11 13 42 PM" src="https://user-images.githubusercontent.com/25288070/229329160-e5ba0530-0b04-418e-b317-f1d5e7f84f5c.png">

`Reading mode`

`CubeSatSim Pico v0.40 starting...`

 

 

`Pico W detected!`

 

`Pi 3.3V: 0`

`Blinking pins`

`BPF present - transmit enabled`

`SR_FRS present`

`Diode voltage (temperature): 167`

`CPU Temperature: 94.4`

`Audio In: 32`

`ADC3: 8`

`+Starting Si5351 Library v0.2`

`Starting clockgen frequency 434.9 MHz`

`Starting payload!`

`Could not find a valid BME280 sensor, check wiring!`

`Could not find a valid MPU6050 sensor, check wiring!`

`No payload sensors detected`

`Reading config file`

`Valid latitude and longitude in config file`

 

`Lat/Lon updated to: 39.027702/-77.078064`

`Writing /sim.cfg file`

`Writing string`

`AMSAT 27 39.027702 -77.078064 no`

`Starting INA219`



    Reading mode
    CubeSatSim Pico v0.39 starting...

    Pico W detected!
    Pi 3.3V: 0
    Blinking pins
    BPF not present - no transmitting after CW ID
    SR_FRS not present
    Diode voltage (temperature): 183
    CPU Temperature: 89.3 
    Audio In: 174
    ADC3: 8
    No Si5351 detected ... Check your wiring or I2C ADDR!
    Starting payload!
    Could not find a valid BME280 sensor, check wiring!
    Could not find a valid MPU6050 sensor, check wiring!
    No payload sensors detected
    Reading config file
    Valid latitude and longitude in config file
    Lat/Lon updated to: 39.027702/-77.078064
    Writing /sim.cfg file
    Writing string 
    AMSAT 7 39.027702 -77.078064 no 
    Starting INA219

    Pico powering INA219s through 3.3V pin
    I2C +X sensor (bus 1 0x40) not found
    I2C +Y sensor (bus 1 0x41) not found
    I2C Batt sensor (bus 1 0x44) not found
    I2C +Z sensor (bus 2 0x40) not found
    I2C -X sensor (bus 2 0x41) not found
    I2C -Y sensor (bus 2 0x44) not found
    I2C -Z sensor (bus 2 0x45) not found
    I2C bus 1: 0 I2C bus 3: 0
    Simulated telemetry mode!!
    axis: -0.020000 angle: 0.109560 v: 5.078984 i: 180.213959
    axis: -0.110000 angle: 1.550799 v: 5.039602 i: 159.567520
    axis: -1.000000 angle: 1.390943 v: 0.692484 i: 22.122011
    batt: 4.070000 speed: 2.030000 eclipse_time: -132.625000 eclipse: 0.000000 
    period: 285.250000 temp: 44.880001 max: 62.869999 min: 15.930000
    I2C bus 0: 1 I2C bus 3: 0
    Starting pushbutton ISR
    10763261
    picosstvpp v0.5 starting
    Deleted .bin and .pwm files
    FS directory:
    .mode 1
    cam.jpg 1306
    sim.cfg 31
    >
    Enabling ESP32-CAM
    No camera detected!

    Change settings by typing the letter:
    h  Help info
    a  AFSK/APRS mode
    m  CW mode
    f  FSK/DUV mode
    F  Format flash memory
    b  BPSK mode
    s  SSTV mode
    S  I2C scan
    i  Restart
    c  Change CALLSIGN
    C  Debug Camera
    t  Simulated Telemetry
    r  Reset Count
    p  Reset payload and stored EEPROM values
    l  Change Lat and Lon
    ?  Query sensors
    v  Read INA219 voltage and current
    o  Read diode temperature
    d  Change debug mode
    w  Connect to WiFi

    Software version v0.39 
    Config file /sim.cfg contains AMSAT 7 39.027702 -77.078064 no
    FSK mode
    Transmitting CW id:  HI HI DE AMSAT 
    No Si5351 detected ... Check your wiring or I2C ADDR!
    No Si5351 detected ... Check your wiring or I2C ADDR!
    Config clock for CW without SR_FRS!
    +

    Configuring for FSK
    Radio not configured since no BPF present - no transmitting after CW ID
    Starting ISR for BPSK/FSK
    29873860
 
    R Microseconds: 35798.65

If you see this, you have successfully installed the CubeSatSim software on the Raspberry Pi Pico processor. 


