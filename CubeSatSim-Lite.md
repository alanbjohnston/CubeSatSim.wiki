Coming soon is the new CubeSatSim Lite - an all new board that provides the functionality of the CubeSatSim but without the cost and complexity of batteries and solar panels.

# CubeSatSim Lite

The circuit board for the CubeSatSim Lite vB3 is shown here

![CubeSatSim Lite](https://countingfromzero.net/amsat/cubesatsim_lite_vB3.jpg)

The CubeSatSim Lite board has all SMD components except for the GPIO connector and will be available at the AMSAT Store fully assembled.

The BOM is available here: https://docs.google.com/spreadsheets/d/1aipwo_GPjR6v25ptgmX-ytKo2cidzvXjQHHQDvVWahU/edit?usp=sharing



[Pi Test](Testing#pi-test)

Adding the following components provides additional functionality to the CubeSatSim Lite:

- Green (Power) and Blue (Transmit) LEDs D6 and D7, and 470 Ohm resistors R1 and R2 - this provides the Power and Transmit lights
- Push button S1 - this allows you to start up and shutdown the CubeSatSim Lite, and also change telemetry modes using the Green LED
- RBF switch, USB connector, diode D9, and USB to micro USB cable - this allows you to use an RBF pin to start up the CubeSatSim by powering the Pi through the Lite board

With these components, you can perform these tests:

[Green LED Test](Testing#green-led-test)

[Push Button Test](Testing#push-button-test)

[Blue LED Test](Testing#blue-led-test)

[Transmit Test](Testing#transmit-test)

A CubeSatSim Lite board with this functionality is shown here:

![CubeSatSim Lite](https://countingfromzero.net/amsat/cubesatsim_lite_complete.jpg)

Here is one with a small USB power pack, Pi Camera, and mounted in a 3D printed 1U frame:

![CubeSatSim Lite](https://countingfromzero.net/amsat/lite_in_frame1.jpg)![CubeSatSim Lite](https://countingfromzero.net/amsat/lite_in_frame2.jpg)

Here is the schematic for the CubeSatSim Lite Board

https://countingfromzero.net/amsat/cubesat-sim-lite-0.1_schematic.pdf


Back to the [CubeSat Simulator Wiki Home](Home)