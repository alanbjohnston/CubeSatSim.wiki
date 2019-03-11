The 1U frame for the CubeSat Simulator is 3D printed. You will also need to mount the antenna on the top and the push button switch on the top as well.

Here are the 3D printed parts:

![3D printed parts](https://countingfromzero.net/amsat/3D_parts.JPG)

You will likely need to clean out some of the holes and notches with a knife or file before assembly.  

Here are the steps for the a particular printer (Lulzbot TAZ 6) - the steps for your printer will be similar.

1. Download and install [Cura for Lulzbot](http://lulzbot.com/Cura)

2. When you run Cura the first time, it will prompt you to install a printer - select Lulzbot TAZ 6.

3. On the upper right side of screen, it should say Lulzbot TAZ 6.  Under catagory choose All.  Under Material choose PLA (Verbatim).  Under Profile, choose Standard - 0.25mm

4. Download the STL files for frame.  We print the rails in grey and the remaining sides, top, and bottom in translucent.  Click on the Open File on the right hand side and select your downloaded file.

5. Next to Print Setup, click the Custom button .  Scroll down and click on Material.  Scroll down to Diameter and set it to 1.75mm.  Scroll down and click on Support.  Make sure support is not enabled.

6. Click Save to File and save your gcode file.  

7. On the printer, load the PLA material (grey or translucent, depending on the part).  Put your gcode file on the SD card (you might need a USB SD Card reader.

8. Print!


Carefully identify the parts.  The bottom has the + shaped opening, and the top is identified by a "T".  The side with the "T" must face the side panel with the hole for the RBF switch in it.  The sides snap into the post pieces after the bottom has been put in place.  Once the four sides have been snapped in place, test fit the top, but do not finally snap it in place.

Solder the male JST connectors onto each of the solar cells, red to +, black to - side.  You might want to test the solar cells before soldering and mounting them.  Cut four small 3mm square pieces of the mounting square for each cell and stick on the back of the four corners.  Remove the paper and stick them onto the panel.  The panels can be centered, except for the +X panel (with the hole for the RBF) which will need to be raised slightly or the holes will be covered.  Also make sure the holes and slots on the top are not covered.  The JST connector wires should feed inside the frame.

Attach the SMA male to female coax and the right angle SMA adapter to the Digital Transceiver Board. 

Solder the push button switch to the MoPower UPS V2 board.

Make sure the nut is not present on the RBF switch.

The board stack should have standoffs installed.

Follow the [Assembly Instructions](CubeSat-Disassembly-and-Reassembly-Instructions)

