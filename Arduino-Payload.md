An Arduino can act as a payload for the CubeSat Simulator.  It can communicate with the Command and Data Handling (C&DH), i.e. the Raspberry Pi CPU, using the I2C bus 0. This bus and 5 V power and Ground are available on the expansion connector J6.

Many different sensors can be interfaced with the Arduino.

To test this functionality, if you have two Arduinos, you can use a Master sketch on one (emulates the C&DH) and a Slsve sketch on the other. Here is one.

 [https://www.arduino.cc/en/Tutorial/MasterReader](https://www.arduino.cc/en/Tutorial/MasterReader)


Here is simple code which implements I2C register reads and is based on [http://nilhcem.com/android-things/arduino-as-an-i2c-slave](http://nilhcem.com/android-things/arduino-as-an-i2c-slave)




