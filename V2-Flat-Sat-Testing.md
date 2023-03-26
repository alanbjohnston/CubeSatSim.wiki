## Flat Sat Testing

Once the three boards are complete and tested, you are ready to do Flat Sat testing.  The three boards are shown here:

![IMG_6963](https://user-images.githubusercontent.com/25288070/221390480-304f6e49-53f8-4d0c-b4dd-313e3c7018d5.jpeg)

You will need:

* Pico Board with RBF plug, Solar Board, Battery Board fully assembled and tested
* Sensors and Cameras fully assembled and tested
* micro USB cable to your computer running Arduino IDE software
* USB-C charger
* solar panels with connectors soldered on
* LED lamp
* Ground Station with FoxTelem and SSTV software

## Testing the Pico Board with Sensors

First, plug the sensors and Camera into the Pico board.

Plug a micro USB cable into the Pico and into your computer to power the boards.

The Pico board should power up normally.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a ? and return in the Serial Monitor and check for sensor output.

Put in SSTV mode and verify an image is received by the Ground Station.

Unplug the USB cable to your computer.

## Testing Pico and Solar Boards

Next, test the Pico and Solar Boards together.  Connect the boards via the ribbon cable, being very careful not to rotate the boards, which would change the pins and could possibly damage the boards.  Double check the connection.

Plug the USB cable back into your computer to power the boards.

The Pico board should power up normally.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a v in the Serial Monitor then return and look for this output showing the sensors.

Note that the Batt voltage will not read correctly since the battery is not yet connected.

Using the Ground Station, check the voltages and currents in FoxTelem.

Plug a solar panel into one of the +X panels.  Type a v and return in the Serial Monitor and verify that you see a change in voltage for +X.  Plug in the LED lamp and shine it on the solar panel.   Type a v and return in the Serial Monitor and verify that you see an increase in voltage for +X. 

## Testing Pico, Solar, and Battery Boards

Next we will test the Pico, Solar, and Battery Boards together.

Unplug the USB cable from your computer and plug in the RBF plug.

Connect the Battery board to the other boards using the ribbon cable.  Again, double check the configuration.

With the RBF plug still plugged in, plug the USB cable back into your computer.

Type a v and return in the Serial Monitor and you should see the correct battery voltage.  

Plug the USB-C charger into the wall and into the USB-C connector on the Pico board.  The red LED on the Pico board should illuminate.

Type a v and return in the Serial Monitor and you should see the battery charging with a negative current.

Next, remove the RBF plug.  Type a v and return in the Serial Monitor and look at the voltages.

Next, unplug the USB-C charging cable.  Type a v and return in the Serial Monitor and look at the battery current.  

Next, unplug the USB cable from your computer. The CubeSatSim should continue to run.  The CubeSatSim is running on its own power!  Using the Ground Station, you can verify the telemetry in FoxTelem.

Next, insert the RBF plug and the CubeSatSim should power down.

Remove the RBF plug and the CubeSatSim should power up and run.  Using the Ground Station, verify the telemetry in FoxTelem and the battery voltage and current.

If you have sunlight available, plug a solar panel into +X and illuminate the solar panel with sunlight.  In FoxTelem, you should see +X panel voltage and current, and the battery current drop as the solar panel provides some power.  Try adding more solar panels until the battery current goes negative.  This indicates that all the power is being supplied by the solar panels and the battery is being charged by the solar panels.


The Flat Sat testing is complete - you are ready to stack and mount the boards.