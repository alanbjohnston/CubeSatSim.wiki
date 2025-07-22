This page describes how to modify the CubeSatSim Solar board to give access to the +X solar panel so that additional solar panel activities can be performed.

This modification is valid on the CubeSatSim v2 and v1.3.2 PCB (blue boards).  Here is the Solar PCB fully assembled:

![Solar Complete](http://cubesatsim.org/v2/solar/IMG_1048.jpg)

### Materials


![Parts](http://cubesatsim.org/v2/extra/IMG_3768.jpeg)

You will need:
* Solar PCB v2 or v1.3.2 outside of the frame so you can cut a trace and solder wires
* male breakaway pin headers, at least 3 pins.  For example https://www.digikey.com/en/products/detail/metz-connect-usa-inc/PR20204VBNN/12342903 provides 4 pins
* female to female and male to male jumper wires, at least 20cm in length (sometimes called Dupont Cables).  You can buy them in sets such as: https://www.amazon.com/dp/B07GD2BWPY 

Note: in place of the pin headers and jumper wires, you can just use three wires, and then twist wires together or use a small wire nut.  But the pin headers and jumper wires are much easier to work with.

Tools:
* You will need soldering tools including an iron, solder wire, blue putty to hold parts, etc
* pliers or side cutters to break pin headers into individual pins
* box cutter or X-ACTO knife

Here are images of the Solar PCB. Pictured is the v2, but the v1.3.2 looks very similar:

<img width="607" alt="Solar PCB v2.0 Top" 
src="https://github.com/alanbjohnston/CubeSatSim/blob/567ccb5032782358cfb48306dd1e93bf72ee8e5a/hardware/v2.0/cubesatsim-solar-v2.0.1_top.png">

<img width="652" alt="Solar PCB v2.0 Bottom" src="https://github.com/alanbjohnston/CubeSatSim/blob/567ccb5032782358cfb48306dd1e93bf72ee8e5a/hardware/v2.0/cubesatsim-solar-v2.0.1_bottom.png">

Here is the schematic:

![Solar Schematic](https://cubesatsim.org/v2/solar/solar_schematic.jpg)

https://github.com/alanbjohnston/CubeSatSim/blob/42b777577a17e1c3bdc2f7bfbf3d5b9bec08124d/hardware/v2.0/cubesatsim-solar-v2.0_schematic.pdf

### Steps

First, find the jumper JP9 on the bottom of the Solar PCB.  Here it is on the upper right side of the PCB if the GPIO header is the top.

![Img](http://cubesatsim.org/v2/extra/jp9.jpeg)

Using the boxcutter or knife, cut the trace by making several cuts on the PCB.  Angling the blade slightly can help. A close-up inspection should show that there is no longer a connection between the two nodes.

![Img](http://cubesatsim.org/v2/extra/IMG_3763%202.jpeg)

Cut or break the pin header so you have three individual pin headers.  Note that pin headers have a longer pin length on one side, and a shorter one on the other side as labeled in the photo above.  Insert two of them into JP8 on the top of the PCB with the shot pin length into the PCB - the longer side facing up:

![Img](http://cubesatsim.org/v2/extra/IMG_3772%202.jpeg)

Secure in place with blue putty to hold in place.  On the PCB bottom, solder the pins.  Plug the red jumper wire (Dupont cable) into the top pin of JP8, the black jumper wire into the bottom pin of JP8.

![Img](http://cubesatsim.org/v2/extra/IMG_3795%202.jpeg)

On the top of the PCB, find the JP13 pin (bottom right side if the GPIO header is on the top).  

TBD

If you have a v1.3.2 board, there won't be a JP13, but instead look for J4 in the same place.  One pin is labeled GND.  Insert the pin there:

TBD

Secure in place with blue putty:

TBD

On the PCB bottom, solder the pins.

Now you will have three new individual pin headers on your Solar board.

TBD

Use three female to female jumper wires (Dupont Cables), preferably a red wire, black wire, and green wire.  If you use other wire colors, just make sure they are different and when following other instructions, use that color.

TBD

Plug the red jumper wire into the top pin of JP8, the black jumper wire into the bottom pin of JP8, and the green wire into JP13 (or if you have the v1.3.2 board, the GND pin of J4).

TBD

Now plug a male to male jumper wire (Dupont Cable) between the red and black wires.

TBD

Secure all three wires together with tape, velcro, or a rubber band.

When installing the Solar Board in the frame, make sure all three wires are at the top and easily accessible without removing the frame top with tweezers or pliers:

TBD

To do some other solar panel activities, when you stack the boards, it is a good idea to plug the Battery JST jumper into the Main board (the Main board will need to have JST connectors J6 and J7 installed:

TBD

Then, the Solar board will have just one JST jumper to the Main board:

TBD

Your Solar board is now ready for solar panel activities!

