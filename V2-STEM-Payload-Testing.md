## STEM Payload Board Test with Pi Zero, Sensors, and Ground Station

For this test, you will need the PCB, the Raspberry Pi Pico which has been programmed and the Pi Zero W with the SD card which has also been programmed.  If your Pico or Pi Zero W hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

## Video

A video of [this step is here.](https://villanova.zoom.us/rec/play/F2iXMHBw13v_vNGuKRW70vCXWkIE-bwqV7SU4lSzsVs3EYsGWZlnkdz0KeEil56TXHBLTDGrZm8IdXWv.3dYuihJN1WP2NMx3?autoplay=true&startTime=1707682275000)

## Testing

Plug the Pi Zero W into the bottom of the PCB and plug the Pico in the top with the micro USB facing the edge of the PCB.  Plug in the USB-C power cable:

![IMG_6064](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/80689841-112e-4bbb-89ff-3dc5cc4456c7)

The red LED should immediately illuminate, followed by the green LED, then the blue LED should go on and off.  The Pico green LED should blink about once every second.

The `OK` is the status response.  The four numbers after the `BME280` are the temperature in Celsius, pressure in hPa, altitude in meters, and humidity in percentage read from the purple BME280 sensor.  The six numbers after the `MPU6050` are the X, Y, and Z axis angular rotation in degrees per second and the X, Y, and Z axis acceleration in g.  If you get a series of zeros after a sensor, it means it was not successfully read by the Pro Micro.  The three numbers after `XS` are extension sensor fields that you can set in the code by setting the Sensor1, Sensor2, and Sensor 3 variables.

If you get all zeros for a sensor, you need to determine if it is a hardware or software problem.  Running an I2C bus scanner program will tell you if the sensor can be accessed on the I2C bus.  

The blue MPU6050 should be at address 0x68 while the purple BME280 should be at address 0x76. If neither device is present on the I2C bus, make sure resistors R1 and R2 are soldered in and are 4.7k in value. If one sensor shows up but not the other, it might be due to soldering on the sensor pins or due to a bad sensor board.

If both sensors show up on the I2C bus but you get zeros in the Serial Monitor, this indicate a software problem.


### Complete Payload Test

When the Pi Zero is plugged into the STEM Payload board, the Pi will read the sensor data over the UART and report the data in telemetry.  Connect the USB-C power cable into the STEM Payload Board and remove the RBF plug to power it up.

(TBD photo showing Pi Zero plugged into the bottom of the STEM Payload board powered through the USB-C cable)


When the CubeSatSim software is running, you should see the built-in LED on the Pico blink once, then twice, then repeat.

In APRS (AFSK 1200) mode, the sensor string will be added to the end of the data.

![STEM Payload PCB](https://countingfromzero.net/amsat/vb7/payload-aprs.JPG)

In FoxTelem, in DUV/FSK mode, under the CubeSatSim-FSK tab Health tab, Experiment box, you should see STEM Payload OK and numbers for the other fields.  In addition, the rotation and acceleration will also be displayed under the +X, +Y, and +Z boxes.

![STEM Payload PCB](https://countingfromzero.net/amsat/vb7/Payload-FoxTelem-FSK.JPG)

Using the pushbutton, you can switch the CubeSatSim to BPSK mode by pressing and holding the push button until it blinks rapidly three times.  Then, if you run FoxTelem in BPSK mode, you can look under the CubeSatSim-BPSK tab and see:

![STEM Payload PCB](https://countingfromzero.net/amsat/vb7/Payload-FoxTelem-BPSK.JPG)

On the spinning turntable, you should see 7-10 degrees per second of rotation and the blue LED on the STEM Payload board illuminated.  If the CubeSatSim is accelerated greater than 1.2g, the green LED will illuminate on the STEM Payload board.

## Payload Serial Connection Troubleshooting

If you get the right output from typing a ? the Serial Monitor in the Arduino IDE, but you don't see the payload data in the APRS packet or FoxTelem says STEM Payload FAIL, here are some things you can check.

Login to your Pi and type these commands:

`cd`

`CubeSatSim/log | grep ayload`

The use of `ayload` instead of `payload` will give you the log entries for `Payload` and `payload`.  

You can also send commands over the serial port like you did with the Arduino IDE using these commands:

`sudo apt-get install -y minicom`

`sudo systemctl stop cubesatsim`

`minicom -b 115200 -o -D /dev/serial0`

Now you should see the same output you saw in the Arduino Serial Monitor.

To exit, you have to type `Control-A` then `z` then `x` then hit Return.

## Adding Additional Sensors

Here's how to [add more sensors to your STEM Payload board](1.3.2-Adding-New-Sensors-to-STEM-Payload-Board).

## Additional Sensor Info

The BME-280 Temperature Humidity Barometric Pressure Sensor (small purple board):

https://lastminuteengineers.com/bme280-arduino-tutorial/

Here is some code that displays all the values:

https://github.com/alanbjohnston/CubeSatSim/tree/master/stempayload/bme280test

The MPU-6050 (GY-521) 3-Axis Accelerometer and Gyro (larger blue board with green LED):

https://howtomechatronics.com/tutorials/arduino/arduino-and-mpu6050-accelerometer-and-gyroscope-tutorial/

Here is some code that displays all the values:

https://github.com/alanbjohnston/CubeSatSim/tree/master/stempayload/GetAllData

