## Pico Board Testing

For this test, you will need: 
* A computer with the Arduino IDE software installed
* Micro USB cable to connect the Pico to your computer.
* Fully assembled CubeSatSim Pico board.
* Ground Station with FoxTelem and SSTV software (MMSSTV on Windows or QSSTV on Raspberry Pi)

## Video

A video of this step is [available here.](https://villanova.zoom.us/rec/play/kIYxyqB1qfT_1S_RC2DvUTthKGyewCUgAUFRg3j0I5VrfjJJlH9rXoPeVjupqqSztoIIqcrbMBzYH8nL.gwbJyWQkW6l6Ml0d?autoplay=true&startTime=1680106391000)

## Testing Pico Board

In this step, you will look at the log output of the Pico board to verify correct operation.

You will need the fully built Pico PCB with a fully programmed Pico plugged into your computer running the Arduino IDE. If your Pico hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

Plug the Pico into the PCB power it up via the micro USB cable connected to your computer. The red and green LEDs should illuminate. If the Pico isn't programmed with the CubeSatSim software, only the red LED will illuminate.  After about twenty seconds, the blue LED on the Pico should flash a Morse Code message.  After that, the blue LED should mostly be on, blinking off for a moment every 4 seconds. 
![IMG_0513](https://user-images.githubusercontent.com/25288070/232235472-a575d3b0-0222-476c-8e0e-6e771da49cb2.jpeg)

Here is what the log output will look like:

<img width="982" alt="Screen Shot 2023-04-01 at 11 13 42 PM" src="https://user-images.githubusercontent.com/25288070/229329160-e5ba0530-0b04-418e-b317-f1d5e7f84f5c.png">

    Reading mode
    CubeSatSim Pico v0.39 starting...

    Pico W detected!

    Pi 3.3V: 0
    Blinking pins
    BPF present - transmit enabled
    SR_FRS present
    Diode voltage (temperature): 167
    CPU Temperature: 94.4
    Audio In: 32
    ADC3: 8
    Starting Si5351 Library v0.2
    Starting clockgen frequency 434.9 MHz
    Starting payload!
    Could not find a valid BME280 sensor, check wiring!
    Could not find a valid MPU6050 sensor, check wiring!
    No payload sensors detected
    Reading config file
    Valid latitude and longitude in config file

    Lat/Lon updated to: 39.027702/-77.078064
    Writing /sim.cfg file
    Writing string
    AMSAT 27 39.027702 -77.078064 no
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
    batt: 4.070000 speed: 2.030000 eclipse_time: -132.625000 eclipse: 0.000000 period: 285.250000 temp: 44.880001 max: 62.869999 min: 15.930000
    Starting pushbutton ISR
    10772861
    picosstvpp v0.5 starting
    Deleted .bin and .pwm files
    FS directory:
    .mode 1
    sim.cfg 32
    > 
    Enabling ESP32-CAM
    No camera detected!
    Programming SR_FRS!
 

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
    Config file /sim.cfg contains AMSAT 27 39.027702 -77.078064 no

    FSK mode

    Transmitting CW id:  HI HI DE AMSAT
    ++
    Configuring for FSK
    Configuring radio
    Config clock for FSK
    Enable clock outputs
    Starting ISR for BPSK/FSK
    35316755

    R Microseconds: 41409.89

    ++++


## Testing the Pico Board with the Ground Station

Make sure your CubeSatSim is in FSK mode (hold down the pushbutton and release during two blinks of the Green LED, or by typing the `f` command in the Serial Monitor)

With your Ground Station running FoxTelem in DUV/FSK mode, you should see the radio signal around 434.9 MHz and you should see telemetry payloads being received and decoded.

![Capture23](https://user-images.githubusercontent.com/25288070/230781047-d531281b-8c6e-4ecf-a268-62aefd1d7062.JPG)

If you don't see anything, make sure the blue transmit LED on the Pico Board is on, occasionally blinking off.  Try unplugging the USB cable then plugging it back in.  Watch the red line in FoxTelem as it powers up.  When the blue LED flashes at the start, you should see a signal turning on and off - this is the Morse Code transmission.  After that, you should see the continuous signal as shown above.  If you don't, look back closely at the log output in the Serial Monitor in the Arduino IDE and see if you see these two errors:

    No Si5351 detected on bus 1 ... Check your wiring or I2C ADDR!

If you do, run an I2C bus scan by typing S and you should see this in the Serial Monitor:

    S
    I2C scan
    I2C scanScanning I2C Bus 1
    I2C device found at bus 1 address 0x60  !
    done
    
    +Scanning I2C Bus 2
    No I2C devices found on bus 2
    
    complete

If you see instead `No I2C devices found on bus 1` then this means there is a problem with your clockgen IC U10.  This sometimes happens.  If this happens, let your instructor know as you will need to solder the following parts and also upgrade to the v0.41 software using these instruction: [V2 Software](V2-Software)

![IMG_0215](https://user-images.githubusercontent.com/25288070/232235819-ba4e039b-4cc3-4bfb-90ef-5e4112c1f0d3.jpeg)
![IMG_0216](https://user-images.githubusercontent.com/25288070/232235824-59101318-a824-4e78-8de9-20c427e537d6.jpeg)


In the Health tab for CubeSatSim-FSK you should see simulated telemetry displayed.

![Capture24](https://user-images.githubusercontent.com/25288070/230781082-24d9d9f5-68cc-4a3b-870a-1763c8a64950.JPG)


## Testing the Pico Board with Sensors

First, plug the tested BME280 and MPU6050 sensors into the Pico board when it is powered off.

Plug a micro USB cable into the Pico and into your computer to power the boards.

![IMG_0517](https://user-images.githubusercontent.com/25288070/232235808-55800033-b01a-4401-9fe4-2d005b106ab0.jpeg)

The Pico board should power up normally.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a ? and return in the Serial Monitor and check for sensor output.  You should get similar to the results in [V2 Sensors](V2-Sensors)

Using the Ground Station, verify that FoxTelem says "Payload OK" and displays the sensor data.


## Testing the Pico Board with Camera

Plug the Camera into the Pico Board when it is powered down.

Plug a micro USB cable into the Pico and into your computer to power the boards.

![IMG_0361](https://user-images.githubusercontent.com/25288070/230093238-11349637-c06a-4556-9a22-9a7540d70d02.jpg)

The Pico board should power up normally.  You should see the red LED on the camera blink once, then twice, then repeat about every 5 seconds.

Run the Arduino IDE on your computer and open the Serial Monitor.

If you catch the opening log messages, you should see something like this:

    Enabling ESP32-CAM
    File length: 11686
    CRC check succeeded!
    Received a JPEG! Writing to file.
    Camera detected!


Put your CubeSatSim in SSTV mode (four blinks of the Green LED or by typing the `s` command in the Serial Monitor) and verify an image is received by the Ground Station.

Unplug the USB cable to your computer.


If you have completed all these tests, the Pico Board is fully tested and ready for [Flat Sat Testing!](V2-Flat-Sat-Testing)
