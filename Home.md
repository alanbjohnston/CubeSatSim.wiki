# Welcome to the AMSAT® CubeSatSim Project Wiki, the CubeSat Simulator

There is beta release for the new CubeSatSim hardware and software.  If your PCBs are blue, then you need to follow the beta instructions.

### The beta wiki instructions are here: 
https://CubeSatSim.org/wiki-beta

### The beta Bill of Materials (BOM) is here: 
https://CubeSatSim.org/bom-beta.

### The beta hardware files are here: 
https://CubeSatSim.org/hardware-beta 

### Information about the latest beta software release is here:
https://github.com/alanbjohnston/CubeSatSim/releases

The CubeSatSim is a low cost satellite emulator that runs on solar panels and batteries, transmits UHF radio telemetry, has a 3D printed frame, and can be extended by additional sensors and modules.  This project is sponsored by the not-for-profit [Radio Amateur Satellite Corporation, AMSAT®](https://amsat.org).

![CubeSatSimu 1U Frame](https://countingfromzero.net/amsat/vb7/cubesatsim.jpg)  

Here you will find documentation about this project and detailed install instructions.

These instructions are for the v1.2 PCBs which are white in color.  If your PCBs are blue, then you need to follow the beta instructions linked above.

The CubeSatSim has the following features:

- Working solar panels and rechargeable batteries

- Multi-channel voltage, current, and temperature telemetry transmitted in the Amateur Radio UHF band

- Telemetry decoding using [FoxTelem software](https://www.amsat.org/foxtelem-software-for-windows-mac-linux/) or APRS software

- STEM Payload board with Sparkfun Pro Micro or STM32F103C8T6 “Blue Pill” microcontroller & sensors

- Tape measure monopole, dipole, or SMA antenna

- Integrated Low Pass Filter

- New 3D printed frame and solar panels

If you don't have the time or money to build a CubeSatSim that transmits real telemetry, you can build a [CubeSat Simulator Lite](CubeSatSim-Lite).

Here are the four boards that make up the complete board stack.  Left to right: Raspberry Pi Zero WH, Main Board, Battery Board, and STEM Payload Board.

![4 Boards of CubeSatSim](https://countingfromzero.net/amsat/v1/all_boards1.jpg)

Here is the built board stack:

![CubeSatSim Board Stack](http://countingfromzero.net/amsat/v1/board_stack.jpg)

There is a 3D printed frame, including solar panels:

![Frame Built](http://countingfromzero.net/amsat/vb5/frame_panels2.JPG)

Here is a block diagram of the design:

![Block Diagram](http://countingfromzero.net/amsat/block-diagram.png)

Parts List to build the CubeSatSim is available here http://cubesatsim.org/bom  
Here is a photo of a kit of parts:

![Frame Built](http://countingfromzero.net/amsat/vb7/all_parts.jpg)

Here are the steps to build a CubeSatSim:

[1. Build the Main board Part 1](1.-Main-Board-1)

[2. Install the Software](2.-Software-Install)

[3. Build a Ground Station](3.-Ground-Station)

[4. Continue Building the Main board Part 2](4.-Main-Board-2)

[5. Build the Battery board](5.-Battery-Board)

[6. Assemble the Solar Panels and Frame](6.-Solar-Panels-and-Frame)

[7. Finish the Main board Part 3](7.-Main-Board-3)

[8. Build the STEM Payload board](8.-STEM-Payload-Board)

[9. Put the Board Stack together and mount in the Frame](9.-Board-Stack)

The BOM has a sheet "By Steps" which lists the parts needed for each step in order. http://cubesatsim.org/bom  If you have a Google account, you can make a copy of this spreadsheet ("File" then "Make a Copy") and check off each part as you install it.

Here is a set of videos showing the various steps: https://cubesatsim.org/build-videos






