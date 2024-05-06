# CubeSatSim Kit Information #

This page has information about the CubeSatSim Kits.

![kit_parts_labels](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/340910de-e8db-44e5-841f-8572e73c536a)

## Kit contents ##

* A: MPU6050 IMU/gyro blue sensor and 1x6 male pin header (the right angle pin header is not used)
* B: BME280 Pressure, temperature, altitude, and humidity purple sensor and 1x4 male pin header
* C: JST wires to be soldered onto the solar panels (10x)
* D: Double stick tape for attaching solar panels to the frame
* E: Solar panels (10x)
* F: Small philips screw driver
* G: Frame, 4 parts: top/bottom (2x), side, and side with camera
* H: Digikey parts containing standoffs, nylon screws and nuts, SMA coax and antennas, etc (see below for list)
* I: USB-C cable and power plug
* J: Fully assembled Solar board
* K: Fully assembled STEM Payload board with fully programmed Raspberry Pi Pico plugged in
* L: Fully assembled Battery board
* M: Raspberry Pi Zero WH withprogrammed micro SD card plugged in and Pi Camera
* N: AMSAT Remove Before Flight plug for RBF switch

Note: Parts A, B, C, D, and F are in a zip lock bag.

Here are the Digikey parts (H):

<img width="405" alt="Screenshot 2024-05-06 at 6 29 15 PM" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c6207f10-2471-4425-bff9-ba3784839fc1">

There are 11 bags.  One bag contains both items 6 and 7, and item 11 is already assembled as the RBF switch.

## Kit Instructions ##

You will need to solder the pin headers on the MPU6050 (A) and BME280 (B) sensors.

Plug them into the sockets on the STEM Payload Board.

Then do the step below (Step 7) using parts C and E (Note you don't need to install the Pi Camera as it is already installed):

https://github.com/alanbjohnston/CubeSatSim/wiki/v1.3.2-7.-Solar-Panels-and-Frame

Then do Step 8 using the parts from the previous step plus the rest of the parts (Note that you don't need to solder the SMA connector for the SMA antenna, just connect the SMA coax cables to the STEM Payload board and to the frame and SMA antenna)

https://github.com/alanbjohnston/CubeSatSim/wiki/v1.3.2-8.-Board-Stack


