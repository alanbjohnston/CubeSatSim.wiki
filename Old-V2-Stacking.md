### Stacking the Boards

**If the images fail to load, download this PDF with all the images** http://cubesatsim.org/pages/beta/V2%20Stacking.pdf

If the [V2 Flat Sat Testing](V2-Flat-Sat-Testing) has completed successfully, you can stack the boards.

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/F2iXMHBw13v_vNGuKRW70vCXWkIE-bwqV7SU4lSzsVs3EYsGWZlnkdz0KeEil56TXHBLTDGrZm8IdXWv.3dYuihJN1WP2NMx3?autoplay=true&startTime=1707682275000)

You will need:

* STEM Payload Board with sensors and RBF plug inserted
* Solar Board
* Battery Board
* Pi Zero W
* two GPIO stacking headers (short version)
* two JST jumper cables
* various 2.5mm standoffs

The four boards in the board stack are shown here: 

![CubeSatSim Board Stack v1.3](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/cc721ca9-ae91-4263-bfa5-4b26efd656b3)


# 8.2 Stacking the Boards

This step will stack the three boards and the Pi Zero.

## Video

Here is a [video of stacking the boards](https://villanova.zoom.us/rec/play/GRGX91be_nW_mDqPL_2KWZoSziuqe8zdnfJiX4n1XZkMJZ0WpLucB7mtMCuo9CTWGRcT_Q-JChma7xh5.8mS2zI0fXfh6x9I-?autoplay=true&startTime=1707682275000)

In order to stack the boards, we will need a set of 2.5mm steel, brass, or nylon spacers and two GPIO stacking headers.

Standoffs are described by the thread size (M2.5 in this case), length of the standoff (6, 10, and 15mm), and length of the standoff threads if any (+6mm). Also M2.5 screws and nuts are used.  Here are the standoff pieces needed for the three board stack along with their names in their correct order and orientation.  On the left is if you order the individual pieces using the BOM.  On the right is if you buy a standoff set such as https://www.amazon.com/gp/product/B08HS7MFYZ/ and combine them.  These instructions will describe the BOM parts with the kit combined parts in parentheses.  The photos may show the combined parts.

![275285798-235e8919-c375-4184-9b94-0055ff5023ca](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/37834eef-de17-4a1d-a268-14269ee2a79b)

If you use the standoff kit, you will need 8x M2.5 screws, 10x M2.5 nuts, 12x 6+6mm, 8x 15+6mm, and 4x 10mm.

You will also need two stacking GPIO headers to give extra spacing between the boards.  They are identical to the ones soldered onto the Battery and STEM Payload boards.

Start with the Pi Zero and two 11mm and 6+6mm standoffs (or wo 10mm and 6+6mm standoffs):

![IMG_5969](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8c20ef0b-cd45-437e-b394-2bbcf65064d7)

The 11mm goes on top, the 6+6mm goes on the bottom.  They go in the holes closest to get GPIO header pins

![IMG_5965](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/13072932-a018-42d8-bcf3-f98932f48363)

Next, take the Battery board. You will use 4x 23+6mm standoffs, and 2x 18mm standoffs (from the kit, make two sets of 10mm and a nut and a 6+6mm, and four sets of 6+6mm and a nut and a 15+6mm standoff). 
  
![IMG_5962](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8bad5fdb-6a99-480c-b0f4-f4ab2961ed99)

Plug the Pi Zero into the bottom of the Battery board.  The two 18mm standoffs (10mm, nut, and 6+6mm standoffs) will go under the other two corners of the Battery board

![IMG_5960](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/42731e92-7e03-471b-a81d-b22b16d9b8ec)

Screw the four 23+6mm standoffs (6+6mm, nut, and 15+6mm standoffs) into the top of the Battery board

![IMG_5959](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/fdd5b4d7-3fc8-430b-a6f9-c15a3ccd0222)

Next, put a stacking GPIO header onto the Battery board so the STEM Payload board can be plugged on top:

![IMG_5937](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/bf0fa329-a1e4-4c1d-98cf-98d107d6b466)

If you are building the tape measure antenna version, it will look like this:

![t_IMG_5935](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/07970b70-b7a4-4f26-b362-259cc3bdd676)

Next, use four 23+6mm standoffs (make up four more  6+6mm, nut, and 15+6mm standoffs) and screw them into the top of the STEM Payload board.  If the SMA antenna is in use, make sure the coax cables are screwed in.

![IMG_5941](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/cefd4735-99d5-475b-aa76-b3acdc9327ac)

Here's how it looks from the sides:

![IMG_5943 2](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/019e1348-d0ca-4c44-b89b-e3050615459c)

![IMG_5944](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d21c1ca6-d727-4507-85e6-c495b020857c)

Another stacking GPIO header is plugged into the top of the STEM Payload board so that the Solar board can be plugged in on top

![IMG_5947](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/418aa147-e607-42d1-8fc3-937ce8b0ad11)

If you are building the tape measure antenna version, it will look like this:

![t_IMG_5933](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8de88ada-721c-4453-b32b-f0ab2e79756d)

Now plug the Solar board on top.  Connect the JST cable from the Battery board and the JST cable from the STEM Payload board.  It doesn't matter which connector you use.

![IMG_5949](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/fec1b884-9954-4911-9163-9adb44be4a60)

Use four M2.5 screws to secure the board

![IMG_5952](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8948f11d-9ed9-4b35-9ee1-652d8f2cd3b8)

If you are building the tape measure antenna version, here's how it looks:

![t_IMG_5929](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/767f3bac-6e07-4ce8-9acd-25d4e450db7a)

Here's how it looks from the side with the SMA antennas:

![IMG_5954](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/0ccec5b0-70e6-4fd1-bc6b-e0bf1f63aa26)

![IMG_5955](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/421ace29-3615-49fc-939b-3969c7440b55)

![IMG_5957](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/2b588a39-e9b2-4cbd-ad8f-f7d9f2e673b5)

You can test the CubeSatSim by removing the RBF pin.  Unless the batteries are fully depleted (NiMH batteries normally come charged up), the green light on the Pi will flicker and the CubeSatSim will boot up and start running.  

The green LED on the Main Board will be lit up after booting is complete and the software is running.  The blue LED on the Main Board will be lit up when the CubeSatSim is transmitting.  The red LED on the Main Board will be lit up when the battery is being charged by either the micro USB power supply.

The pushbutton on the Main Board can be used to reboot or shutdown the CubeSatSim.  Pressing and releasing the pushbutton will cause the green LED to turn off and the Pi to reboot. Pressing and holding the pushbutton until the green LED flashes three times slowly then releasing will shutdown the Pi.  Once it has shutdown, it is safe to plug the RBF pin back in.  Pressing the pushbutton with the RBF pin inserted will not turn on the Pi.

You should now test thoroughly the board stack by running these tests: [V2 CubeSatSim Test Plan](V2-CubeSatSim-Test-Plan)

The stack is now ready to be installed in the Frame in [V2 Final Integration](V2-Final-Integration)
