This page describes how to add a sensor to the Pi Zero 2.  The normal way to add new sensors is to add them to the Main board so they are read by the Raspberry Pi Pico microcontroller as described here:

For the Lite board, the only way to add sensors is to have the Pi Zero 2 read them.

The sensors are added to the I2C Bus 1 on the Raspberry Pi Zero 2.  This can be done using the GPIO pins, but it is easiest to use the Qwiic connector on the Lite.

If you have the v2.2 software, a BME280 or MPU6050 will be automatically detected and configured on power up.  Automatic simulated telemetry will be turned off if a BME or MPU sensor is plugged into the Lite.

You can read the sensors with these commands:

      cd
      raspberry-pi-bme280/bme280
      MPU6050-C-CPP-Library-for-Raspberry-Pi/mpu6050


The MPU should be calibrated by having it not moving in the horizontal position (+Z facing up) and type this command:

      MPU6050-C-CPP-Library-for-Raspberry-Pi/mpu6050 c



