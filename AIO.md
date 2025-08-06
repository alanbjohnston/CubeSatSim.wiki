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

<img width="500" src="https://CubeSatSim.org/v2/aio/aio1.jpeg" />

Note: You might need to widen the window to see this tab.

Select the pulldown arrow and select Rename.

<img width="650" src="https://CubeSatSim.org/v2/aio/aio2.jpeg" />

At the bottom, edit the filename until it just says config.h

<img width="500" src="https://CubeSatSim.org/v2/aio/aio3.jpeg" />

<img width="500" src="https://CubeSatSim.org/v2/aio/aio4.jpeg" />

Then select OK.

Open the Adafruit.io Overview page (The URL will be io.adafruit.com/your_username/overview where your_username is your Adafruit login ID):

<img src="https://CubeSatSim.org/v2/aio/aio6.jpeg" />

Click on the yellow key icon in the upper right to show you API key:

<img width="300" src="https://CubeSatSim.org/v2/aio/aio7.jpg" />

Copy the two lines listed under "Arduino" that have these two lines:

`#define IO_USERNAME "your_username"`

`#define IO_KEY "your_key"`

Paste them into the config.h file in Arduino:

<img width="500" src="https://CubeSatSim.org/v2/aio/aio8.jpeg" />

Scroll down in the file and put your WiFi login information by editing these two lines:

`#define WIFI_SSID "your_ssid"`

`#define WIFI_PASS "your_pass"`

<img width="500" src="https://CubeSatSim.org/v2/aio/aio9.jpeg" />

Connect your computer running the Arduino IDE to your Raspberry Pi Pico W on the Main PCB with a micro USB Cable.  

Under Tools and Port, make sure your Pico W is selected.

Compile and Upload the code using the Right Arrow icon in the top right.  If it works, you should end up with this message or something similar:

<img width="500" src="https://CubeSatSim.org/v2/aio/aio10.jpeg" />

If you get errors, it probably means you haven't selected the right Port or you are missing a required Arduino Library.  Go back to the [Adding New Sensors](https://github.com/alanbjohnston/CubeSatSim/wiki/Adding-New-Sensors) instructions and make sure you can upload code starting with Blink.

If you open the Serial Monitor (Magnifying Glass icon in the top right of the window) you should see these messages, in addition to the usual payload and squelch messages:

`Connecting to Adafruit IO…`

Then:

`Successfully connected to Adafruit IO! Status: Adafruit IO connected.`

And then:

`Waiting to send Adafruit IO`

And:

`Sending to Adafruit IO -> 25.11 1013.85 -5.01 56.93 0.02 -0.08 1.03 `

These messages will scroll by quickly, so you might need to uncheck the Autoscroll box in the Serial Monitor window to see them.

<img width="700" src="https://CubeSatSim.org/v2/aio/aio11.jpeg" />

If you see these messages, it indicates that your Pico W has connected to your WiFi and uploaded the sensor data using MQTT to the [Adafruit.io](http://adafruit.io/) cloud.

B. [Adafruit.io](http://adafruit.io/) Dashboard

To display the data, follow these steps to setup your Dashboard:

Open your Adafruit.io account and go to the Overview page.  Scroll down and you should see your CubeSatSim sensor data under `Live Data`.  You shouldn't see any errors under `Live Errors`:

<img src="https://CubeSatSim.org/v2/aio/aio12.jpeg" />

Now we need to create a Dashboard to display the data.  Click on the Dashboards tab:

<img src="https://CubeSatSim.org/v2/aio/aio13.jpeg" />

Click the `New Dashboard` button:

<img width="500" src="https://CubeSatSim.org/v2/aio/aio14.jpeg" />

Give your Dashboard and name and a Description then select Create:

<img src="https://CubeSatSim.org/v2/aio/aio15.jpeg" />

Select `New Block` to display data:

<img width="500" src="https://CubeSatSim.org/v2/aio/aio16.jpeg" />

Select `Line Chart` for a moving graph:

<img width="500" src="https://CubeSatSim.org/v2/aio/aio17.jpeg" />

Select at least one Feed from the list, for example select `temperature` from the BME 280 sensor and select `Next step`:

<img width="500" src="https://CubeSatSim.org/v2/aio/aio18.jpeg" />

Give it a title, and select the Period or leave the default of 24 hours:

<img width="500" src="https://CubeSatSim.org/v2/aio/aio19.jpeg" />

Scroll down and select Create Block and you will see it in the Dashboard:

<img src="https://CubeSatSim.org/v2/aio/aio20.jpeg" />

I found I needed to reload the Dashboard to start to see live data being displayed:

<img src="https://CubeSatSim.org/v2/aio/aio21.jpeg" />

If you want the Dashboard to be visible to anyone else, you need to change the Privacy setting in the Dashboard Settings by selecting the Gear icon in the upper left:

<img src="https://CubeSatSim.org/v2/aio/aio22.jpeg" />

Select the `Dashboard Privacy` slider and you will get this confirmation box:

<img width="400" src="https://CubeSatSim.org/v2/aio/aio23.jpeg" />

<img src="https://CubeSatSim.org/v2/aio/aio24.jpeg" />

After you select `Confirm`, the Dashboard will be visible to anyone on the internet with the URL:

<img src="https://CubeSatSim.org/v2/aio/aio25.jpeg" />

You can share the URL as adafruit.io/your_username/dashboards/dashboard_name where your_username is your Adafruit login and dashboard_name is what you called the Dashboard.  For my account ku2y for dashboard named CubeSatSim the URL would be:

<img src="https://CubeSatSim.org/v2/aio/aio26.jpeg" />

Here's how it looks in another browser:

<img src="https://CubeSatSim.org/v2/aio/aio27.jpeg" />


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