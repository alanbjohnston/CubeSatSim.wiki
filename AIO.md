# MQTT with Adafruit AIO

AMSAT CubeSatSim – MQTT Activity Guide

Introduction:

In this activity, you will extend the CubeSatSim to support the MQTT protocol and view sensor data over WiFi.

Materials:

Most of the activities can be done with a fully assembled CubeSatSim with a solar panel removed to connect your computer to the micro USB port on the Raspberry Pi Pico W microcontroller on the Main board.

Alternatively, these activities can also be performed with just the Board Stack or even just the Main board powered through the micro USB into the Raspberry Pi Pico microcontroller.

You will need to be able to configure the Raspberry Pi Pico W to connect to your WiFi network and access the internet.

You will need the Arduino IDE software installed on your computer and an account on [adafruit.io](http://adafruit.io/) to view the sensor data published using MQTT.  The code can be modified to use other IDEs.

Having places that have different temperatures and humidity, such as indoors, outdoors inside a refrigerator or freezer  Always place the CubeSatSim inside a plastic bag so that it doesn’t touch any food.

A. Adding MQTT Support to the Pico W

MQTT is a protocol that makes it easy for Internet of Things (IoT) sensors to publish data to the internet cloud, where it can be stored and displayed.

You will need to follow the steps here to get the Arduino IDE installed and libraries loaded so you can modify the code for the Raspberry Pi Pico W: [Adding New Sensors](https://github.com/alanbjohnston/CubeSatSim/wiki/Adding-New-Sensors)

Instead of adding a new sensor, you should compile and upload this code: https://github.com/alanbjohnston/CubeSatSim/tree/master/stempayload/Payload_BME280_MPU6050_AIO which supports the built-in BME-280 and MPU-6050 sensors on the Main board and adds support for Adafruit.io

To use this code, you will need to create a Free account at https://io.adafruit.com/ 

<img src="https://CubeSatSim.org/v2/aio/aio5.jpeg" />

You will need to configure your Adafruit.io account information and your WiFi credentials.  When you open the Payload_BME280_MPU6050_AIO.ino file inside the Arduino IDE v1.8 application, select the tab labeled edit_this_config_and_rename.h  



Select the pulldown arrow and select Rename



At the bottom, edit the filename until it just says config.h




Then select OK.

Now edit these lines with your account info:

#define IO_USERNAME "your_username"
#define IO_KEY "your_key"

And

#define WIFI_SSID "your_ssid"
#define WIFI_PASS "your_pass"





You will need a micro USB cable to connect your computer to the Raspberry Pi Pico W.  Under Tools and Port, select your Pico from the list.

Compile and Upload the code using the Right Arrow icon in the top right.

If you open the Serial Monitor (Magnifying Glass icon in the top right of the window) you should see these messages, in addition to the usual payload and squelch messages:

Connecting to Adafruit IO…

Successfully connected to Adafruit IO! Status: Adafruit IO connected.

Waiting to send Adafruit IO

Sending to Adafruit IO -> 25.11 1013.85 -5.01 56.93 0.02 -0.08 1.03 



That indicates that your Pico W has connected to your WiFi and uploaded the sensor data using MQTT to the [Adafruit.io](http://adafruit.io/) cloud.

B. [Adafruit.io](http://adafruit.io/) Dashboard

To display the data, follow these steps to setup your Dashboard:


TBD


C. Sensor Data Collection

You can use this to collect sensor data over long periods of time, such as overnight.

You could place your CubeSatSim in a container to protect it from the environment, then place it outdoors overnight to see changes in weather.

To extend battery life, you can keep the USB-C cable plugged in when indoors or the cable could be plugged into an external battery if outdoors

Alternatively, you could shutdown the CubeSatSim by using the push button, but if you don’t plug the RBF plug in, the Pico W will continue to be powered and will run on the batteries for at least twice as long as the CubeSatSim.

You can get graphs such as these:

TBD
D. Using another MQTT Client

You can get your feed data using any standard MQTT client.

Download a free MQTT client for your phone or computer (e.g. MQTTool for iOS)

Configure the Adafruit MQTT server and your login info.

Subscribe to all feeds (e.g.  username/feeds/# ) or a particular feed (e.g.  username/feeds/temperature) and see the data arrive in realtime.