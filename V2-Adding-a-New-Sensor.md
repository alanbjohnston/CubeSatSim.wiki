# Testing the New Sensor

You are now ready to start adding sensors to the code.  

For your sensor, look for example code on the Sparkfun website.  You will most likely have to install some libraries.

First, you will need to wire the sensor to your Pico and try the example code for the sensor.

If your STEM Payload board is built, you can plug the sensor into the Qwiic connector.  If it isn't, you will need to test it using jumper wires on the breadboard.  The Qwiic connector to jumper wires will allow you to connect to the sensor.

After you have tested the example code and verified then sensor works, you are ready to add the new sensor.

## Adding the New Sensor

In the Arduino IDE, open the Payload_BME280_MPU6050_XS.ino code and click on the tab "payload_extension.cpp" and you will see where you add the code for your sensor:

<img width="533" alt="Screenshot 2024-01-06 at 6 35 29 AM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/07c551c7-6bc8-42ea-99c5-6b54bfa3976a">

There is an example in [Payload_BME280_MPU6050_XS_Extended](https://github.com/alanbjohnston/CubeSatSim/tree/beta/stempayload/Payload_BME280_MPU6050_XS_Extended) that you can use as a template.

Once you have added your code, simply compile and Upload to your Pico.  You should see the new sensor at the end of the string in the Serial Monitor and in the APRS packet when it is decoded.

On the Raspberry Pi, you can also use the `CubeSatSim/config -p` command to see the sensor data from the Pico.
