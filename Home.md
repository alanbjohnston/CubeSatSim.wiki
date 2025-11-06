# Welcome to the AMSAT® CubeSatSim Project Wiki, the CubeSat Simulator

The CubeSatSim(TM) is a low cost satellite emulator that runs on solar panels and batteries, transmits UHF radio telemetry, has a 3D printed frame, and can be extended by additional sensors and modules.  This project is sponsored by the not-for-profit [Radio Amateur Satellite Corporation, AMSAT®](https://amsat.org).

This page is for the new v2.1 (and v2.0) hardware (blue boards, v2.0 and later).

<img width="500" alt="CubeSatSim v2" src="https://CubeSatSim.org/v2/cubesatsim%20v2%20complete.png">

If you have the v1.2 hardware (white PCBs) or earlier, then you need these wiki pages: https://CubeSatSim.org/wiki-v1

If you have the beta v1.3 hardware (blue PCBs), the v2.0 instructions are almost the same, but you can use these wiki pages: https://CubeSatSim.org/wiki-beta

Here are some **Quick Start Guides** for the operation of the CubeSatSim https://CubeSatSim.org/qsg

For information about the AMSAT STEM education program based on the CubeSatSim, see https://cubesatsim.org/EducatorsGuide

For STEM activities to do with the CubeSatSim, see the https://cubesatsim.org/ActivityGuides

The Bill of Materials (BOM) is here:

https://cubesatsim.org/bom

NOTE: If you use the Octopart links in the BOM, the Digikey parts will have the step and identifier information printed on them.

The hardware information including Gerbers is available at: https://github.com/alanbjohnston/CubeSatSim/tree/master/hardware/v2.0

Here you will find documentation about this project and detailed install instructions.

## Features

The CubeSatSim has the following features:

- Working solar panels and rechargeable batteries
- Multi-channel voltage, current, and temperature telemetry transmitted in the Amateur Radio UHF band
- Telemetry decoding using [FoxTelem software](https://www.amsat.org/foxtelem-software-for-windows-mac-linux/) or APRS software
- Payload microcontroller Raspberry Pi Pico and sensors
- Tape measure monopole, dipole, or SMA antenna
- Integrated Low Pass Filter
- 3D printed frame and solar panels

Here are the changes between the v1.2 and the v2.0 hardware and software.

- New FM transceiver module for better frequency stability and simple command and control receiver to change telemetry mode
- More modern and cheaper Raspberry Pi Pico micro controller
- Easily connect additional sensors for the Pico using the Qwiic connector system https://www.sparkfun.com/qwiic
- SSTV camera images now display callsign and battery status overlay
- Can be modified to fly as a balloon payload with 500mW FM output for SSTV, APRS, or CW transmissions with software support on Pico for a serial GPS module
- Lower parts cost and easier to source. All parts can now be sourced from electronics distributors and Amazon including easy to find solar panels.  New BOM uses Octopart electronic part inventory site with one click distributor ordering
- Redesigned for blue INA219 voltage and current sensors instead of more expensive purple ones
- Battery board now has integrated voltage and current sensor and stronger holder with better performance
- Simpler electrical power system with no boost converter or charge control circuit
- Kits can be built with through hole parts except for a few SMT parts.  Fully assembled boards will be available in the future using SMT parts
- Easily connect additional sensors for the Raspberry Pi Zero 2 the Qwiic connector system

Here are the four boards that make up the complete board stack.  Left to right: Raspberry Pi Zero 2 WH with Pi Camera, Battery Board, Main Board with FM module, and Solar Board.

<img width="1000" alt="CubeSatSim v2" src="https://CubeSatSim.org/v2/packing/BoardStack2.1.jpeg">

Here is the built board stack:

![CubeSatSim v1 3 2 Stack](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/ff7a5123-38b2-478a-ad24-7fac7755b9a2)

There is a 3D printed frame:

![new_frame](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a09916a0-2279-463a-a5c5-21afec61cc77)

## Block Diagram

Here is a block diagram of the design:

![CubeSatSim Block Diagram](https://github.com/user-attachments/assets/a09086b9-2a05-4b4e-91a7-f8360718b6ce)

## Bill of Materials

Parts List Bill of Materials (BOM) to build the CubeSatSim is available here.  Make a copy of this spreadsheet: https://CubeSatSim.org/bom

Here is a photo of a kit of parts.  Boxed in red are the parts from Digikey, yellow parts from Amazon, blue parts from AMSAT, green parts from various places (use rpilocator.com to find in stock Pi Zero 2 WH), and pink is the 3D parts you print yourself:

![parts](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/2feae1dd-438a-4923-9f9d-465522a20fdf)

## Build Steps

Here are the steps to build a CubeSatSim:

[1. Build the Main Board Part 1](1.-Main-Board-1)

[2. Install the Software](2.-Software-Install)

[3. Build a Ground Station](3.-Ground-Station)

[4. Continue Building the Main board Part 2](4.-Main-Board-2)

[5. Build the Battery board](5.-Battery-Board)

[6. Build the Solar board](6.-Solar-Board)

[7. Assemble the Solar Panels and Camera](7.-Solar-Panels-and-Camera)

[8. Put the Board Stack together and mount in the Frame](8.-Board-Stack)

[9. Final Testing](9.-Final-Testing)

Here is this [page in PDF](https://cubesatsim.org/pages/v2.0/Home%20·%20alanbjohnston-CubeSatSim%20Wiki.pdf)

Here is a single 35MB PDF with all the [Wiki Instructions for the CubeSatSim](https://cubesatsim.org/pages/v2.0/CubeSatSim%20v2.0%20Wiki%20Instructions.pdf)

## Glossary

If you are new to Amateur Radio Satellites, here is a handy [Glossary](Glossary) with common terms and acronyms.
