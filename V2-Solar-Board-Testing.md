## Solar Board Testing

For this test, you will need a computer with the Arduino IDE software installed and the setup used to test the sensors with the solderless breadboard.

Here are the parts you need:

* Fully built Solar Board
* Raspberry Pi Pico or Pico W
* Micro USB Cable for programming Pico
* Jumper wires (female to male or female to female)
* Solar Panel with connector
* LED lamp

![IMG_0348](https://user-images.githubusercontent.com/25288070/230094137-f09a3330-6aef-4729-8767-182935ac48fd.jpg)

You will need the programmed Raspberry Pi Pico processor connected via micro USB cable to your computer running the Arduino IDE.  If the Pico is programmed, when you power it up, after about twenty seconds, the green LED on the Pico should flash a Morse Code message.  If your Pico hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

## Video

A video of [this step is available here.](https://villanova.zoom.us/rec/play/4Bo_SHHZuzILGIkYBYfGoUVhnQx41o3hGEUl1Lg6DFXD8W2saQnwBHW2oMhAOwDRM2v1duV2AhpBK9hT.l5LMTDsZlCuxq3N4?autoplay=true&startTime=1680626775000).

## Testing Solar Board

In this step, you will look at the log output of the Pico board to verify correct operation.

Here is the Solar Board schematic:

[cubesatsim-solar-0.2_schematic.pdf](https://github.com/alanbjohnston/CubeSatSim/files/10047820/cubesatsim-solar-0.2_schematic.pdf)

Here is the pins of the Solar Board, with pin 2 being on the top left in the photos on this page.

![image](https://user-images.githubusercontent.com/25288070/230798182-ad1d0727-ba94-4c54-b4d2-d141a024ca99.png)

Here is a map of the Pico pins as viewed from the top: https://pico.pinout.xyz

Make these jumper connections between the Pico and the Solar Board:

* Connect the pico pin 3V3 (pin 36) to the Solar Board pin 1
* Connect the pico pin GP4 (pin 6) to the Solar Board pin 3
* Connect the pico pin GP5 (pin 7) to the Solar Board pin 5 
* Connect the pico pin GND (pin 38) to the Solar Board pin 9

Here is how this should look.


![IMG_0344](https://user-images.githubusercontent.com/25288070/230094256-f67cbd6e-3517-4a4c-b778-01819bf27881.jpg)

Here is a closeup:

![IMG_0346](https://user-images.githubusercontent.com/25288070/230094277-e50c2e94-293b-4d35-9957-35c52e771e97.jpg)

![IMG_0347](https://user-images.githubusercontent.com/25288070/230094298-60eec0a9-216d-4d59-a454-40eb41f795da.jpg)

Now plug the micro USB cable to the Pico into your computer to power the board.

The Pico board should power up normally.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a `v` in the Serial Monitor then return and look for this output showing the sensors.

    Read INA219 voltage and current
    Querying INA219 voltage and current sensors
    +X   (1 0x40) Voltage:  0.95V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.99V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  1.02V  Current: 0.20 mA

You can then plug a Solar Panel into the +X connector on the Solar Board and type a `v` again to see the voltage.

![IMG_0340](https://user-images.githubusercontent.com/25288070/230094463-6314f261-eee6-4a0e-8220-3589c74de9b9.jpg)

Do the same thing for a Solar Panel in the +Y connector on the Solar Board and see the voltage.

Unplug the USB cable to the computer to power down the Pico and the Solar Board.


Next, move two of the jumpers on the Solar Board:

* Connect the pico pin GP2 (pin 4) to the Solar Board pin 16
* Connect the pico pin GP3 (pin 5) to the Solar Board pin 18


Plug the USB cable back into your computer to power up the Solar Board.

![Picture23jpg](https://user-images.githubusercontent.com/25288070/230101222-a8327ce7-15d4-423b-a47e-0e9c1dab2bb4.jpg)


Run the Arduino IDE on your computer and open the Serial Monitor.

Type a `v` in the Serial Monitor then return and look for this output showing the sensors.

    Read INA219 voltage and current

    Querying INA219 voltage and current sensors

    +X   (1 0x40) Voltage:  0.95V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.99V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  1.02V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: -0.30 mA
    -X   (2 0x41) Voltage:  0.95V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.95V  Current: -0.10 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.10 mA

Just as before, plug a Solar Panel into each of the +Z, -X, -Y, and -Z connectors on the Solar Board and verify you see the voltage.

The Solar Board has now been tested and is ready for the Flat Sat Testing!

The full log output on the Serial Monitor is shown below:

    Reading mode

    CubeSatSim Pico v0.39 starting...


    Pico W detected!

    Pi 3.3V: 0`

    Blinking pins`

    BPF not present - no transmitting after CW ID`

    SR_FRS not present`

    Diode voltage (temperature): 183`

    CPU Temperature: 89.3 `

    Audio In: 174`

    ADC3: 8`

    No Si5351 detected ... Check your wiring or I2C ADDR!`

    Starting payload!`

    Could not find a valid BME280 sensor, check wiring!`

    Could not find a valid MPU6050 sensor, check wiring!`

    No payload sensors detected`

    Reading config file`

    Valid latitude and longitude in config file`

    Lat/Lon updated to: 39.027702/-77.078064`

    Writing /sim.cfg file`

    Writing string `

    AMSAT 7 39.027702 -77.078064 no `

    Starting INA219`

    I2C bus 1: 1 I2C bus 3: 1`

    Starting pushbutton ISR`

    10763261`

    picosstvpp v0.5 starting`

    Deleted .bin and .pwm files`

    FS directory:`

    .mode 1`

    cam.jpg 13062`

    sim.cfg 31`

    >

    Enabling ESP32-CAM`

    No camera detected!`

    Change settings by typing the letter:`

    h  Help info`

    a  AFSK/APRS mode`

    m  CW mode`

    f  FSK/DUV mode`

    F  Format flash memory`

    b  BPSK mode`

    s  SSTV mode`

    S  I2C scan`

    i  Restart`

    c  Change CALLSIGN`

    C  Debug Camera`

    t  Simulated Telemetry`

    r  Reset Count`

    p  Reset payload and stored EEPROM values`

    l  Change Lat and Lon`

    ?  Query sensors`

    v  Read INA219 voltage and current`

    o  Read diode temperature`

    d  Change debug mode`

    w  Connect to WiFi`

    Software version v0.39 `

    Config file /sim.cfg contains AMSAT 7 39.027702 -77.078064 no`

    FSK mode`

    Transmitting CW id:  HI HI DE AMSAT `

    No Si5351 detected ... Check your wiring or I2C ADDR!`

    No Si5351 detected ... Check your wiring or I2C ADDR!`

    Config clock for CW without SR_FRS!`

    +

    Configuring for FSK`

    Radio not configured since no BPF present - no transmitting after CW ID`

    Starting ISR for BPSK/FSK`

    29873860`
 
    R Microseconds: 35798.65`

    +v`

    Read INA219 voltage and current`

    Querying INA219 voltage and current sensors`

    +X   (1 0x40) Voltage:  0.88V  Current: 0.10 mA`

    +Y   (1 0x41) Voltage:  0.88V  Current: -0.10 mA`

    +Bat (1 0x44) Voltage:  0.88V  Current: 0.10 mA`

    +Z   (2 0x40) Voltage:  0.88V  Current: 0.00 mA`

    -X   (2 0x41) Voltage:  0.88V  Current: 0.00 mA`

    -Y   (2 0x44) Voltage:  0.88V  Current: -0.10 mA`

    -Z   (2 0x45) Voltage:  0.88V  Current: 0.00 mA`


With a Solar Panel plugged into the +X connector under normal room lighting, you will see something like this:


`Read INA219 voltage and current`

`Querying INA219 voltage and current sensors`

`+X   (1 0x40) Voltage:  3.79V  Current: 0.40 mA`

`+Y   (1 0x41) Voltage:  0.95V  Current: -0.50 mA`

`+Bat (1 0x44) Voltage:  3.64V  Current: 0.00 mA`

`+Z   (2 0x40) Voltage:  0.95V  Current: 0.00 mA`

`-X   (2 0x41) Voltage:  0.95V  Current: 0.30 mA`

`-Y   (2 0x44) Voltage:  0.96V  Current: -0.20 mA`

`-Z   (2 0x45) Voltage:  0.94V  Current: -0.40 mA`

With a Solar Panel plugged into the +X connector under direct LED lamp illumination, you will see something like this:


`Read INA219 voltage and current`

`Querying INA219 voltage and current sensors`

`+X   (1 0x40) Voltage:  6.12V  Current: 0.30 mA`

`+Y   (1 0x41) Voltage:  0.97V  Current: 0.10 mA`

`+Bat (1 0x44) Voltage:  6.00V  Current: 0.20 mA`

`+Z   (2 0x40) Voltage:  0.97V  Current: -0.20 mA`

`-X   (2 0x41) Voltage:  0.97V  Current: -0.10 mA`

`-Y   (2 0x44) Voltage:  0.98V  Current: 0.20 mA`

`-Z   (2 0x45) Voltage:  0.97V  Current: -0.10 mA`


If you get these results, the Solar Board is fully tested and ready for [Flat Sat Testing](V2-Flat-Sat-Testing)!


