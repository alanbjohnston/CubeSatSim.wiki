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
* M: Raspberry Pi Zero WH with programmed micro SD card plugged in
* N: AMSAT Remove Before Flight tag for RBF switch

Here are the Digikey parts (H):

<img width="401" alt="image" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b0703bd0-ebce-410e-bda6-fa39959981f8">

## Kit Instructions ##

You will need to solder the pin headers on the MPU6050 (D) and BME280 (E) sensors.

Plug them into the sockets on the STEM Payload Board.

Plug the AA batteries (I) into the Battery board (M) paying attention to the polarity.  Secure with the zip ties (K) if you want.

Then do Step 7 using parts A, B, C, F, H, and L (Note that you don't need to 3D print the frame as you have all four parts):

https://github.com/alanbjohnston/CubeSatSim/wiki/v1.3.2-7.-Solar-Panels-and-Frame

Then do Step 8 using the parts from the previous step plus parts G, L, M, N, O, and P (Note that you don't need to solder the SMA connector for the SMA antenna, just connect the SMA coax cables to the STEM Payload board and to the frame and SMA antenna)

https://github.com/alanbjohnston/CubeSatSim/wiki/v1.3.2-8.-Board-Stack


