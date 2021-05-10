The four boards in the board stack are shown here: 

![Board Parts](https://countingfromzero.net/amsat/stack/boards_before_stack.jpg)

In order to stack the boards, we will need a set of 2.5mm nylon spacers and two GPIO stacking headers:

![Pi](https://countingfromzero.net/amsat/stack/standoffs_gpios.jpg)

Standoffs are described by the thread size (M2.5 in this case), length of the standoff (6, 10, and 15mm), and length of the standoff threads if any (+6mm). Also M2.5 screws and nuts are used.  Here are the standoff pieces needed for the three board stack along with their names in their correct order and orientation:

![Board Parts](https://countingfromzero.net/amsat/vb7/standoffs.jpg)

Start by adding standoffs to the bottom of the Pi Zero W board next to the GPIO header (2x M2.5 6mm+6mm).  As shown in the previous image, the threads should go through the Pi Zero holes:

![Pi](https://countingfromzero.net/amsat/vb7/stack2.jpg)

Next, add spacers to the top of the Pi Zero W board next to the GPIO header (2x M2.5 10mm):

![Pi](https://countingfromzero.net/amsat/vb7/stack3.jpg)

Here's how it looks from another angle:

![Pi](https://countingfromzero.net/amsat/stack/stack3a.jpg)

Make two of these standoff stacks with a M2.5 6mm+6mm spacer, a nut, and a M2.5 10mm spacer in this order: 

![Pi](https://countingfromzero.net/amsat/stack/stacka.jpg)

Now, plug the Pi Zero W into the bottom of the Main board. 

![Pi](https://countingfromzero.net/amsat/vb7/stack4.jpg)

Flip the Main board right side up and put each spacer stack under the other two holes in the Main board:

![Pi](https://countingfromzero.net/amsat/stack/stack1s.jpeg)

Create four of these spacer stacks using a M2.5 15mm+6mm and a M2.5 10mm+6mm spacer.

![Pi](https://countingfromzero.net/amsat/stack/stackb.jpg)

Insert the threaded end of each spacer stack through one of the holes, screwing it into the spacer underneath.   

![Pi](https://countingfromzero.net/amsat/stack/stack2s.jpeg)

Plug a stacking GPIO header into the board to give the necessary spacing:

![Pi](https://countingfromzero.net/amsat/stack/stack3s.jpeg)

Here is how it looks from another angle:

![Pi](https://countingfromzero.net/amsat/stack/stack4s.jpeg)

Make sure the Remove Before Flight (RBF) pin is inserted. This will ensure that the Pi will not power up before you are ready.  Plug in the JST 2.0 connector from the Battery Board into the Main Board then plug the Battery board on top.

![Pi](https://countingfromzero.net/amsat/stack/stack6s.jpeg)

Here is how it looks from another angle:

![Pi](https://countingfromzero.net/amsat/stack/stack5s.jpeg)

Now create four more of the standoff stacks with the M2.5 15mm+6mm and M2.5 10mm+6mm spacers and insert the threaded end into the holes on the Battery board:

![Pi](https://countingfromzero.net/amsat/stack/stack7s.jpeg)

Plug another stacking GPIO header into the Battery board to give the necessary clearance:

![Pi](https://countingfromzero.net/amsat/stack/stack8s.jpeg)

Here is how it looks from another angle:

![Pi](https://countingfromzero.net/amsat/stack/stack9s.jpeg)

Plug the STEM Payload Board on top:

![Pi](https://countingfromzero.net/amsat/stack/stack10s.jpeg)

Secure with four screws (4x M2.5 screws):

![Pi](https://countingfromzero.net/amsat/stack/stack11s.jpeg)

Here's how the board stack should look from the side:

![Pi](https://countingfromzero.net/amsat/stack/stack12s.jpeg)

You can test the CubeSatSim by removing the RBF pin.  Unless the batteries are fully depleted (NiMH batteries normally come charged up), the green light on the Pi will flicker and the CubeSatSim will boot up and start running.  

The green LED on the Main Board will be lit up after booting is complete and the software is running.  The blue LED on the Main Board will be lit up when the CubeSatSim is transmitting.  The red LED on the Main Board will be lit up when the battery is being charged by either the micro USB power supply.

The pushbutton on the Main Board can be used to reboot or shutdown the CubeSatSim.  Pressing and releasing the pushbutton will cause the green LED to turn off and the Pi to reboot. Pressing and holding the pushbutton until the green LED flashes three times slowly then releasing will shutdown the Pi.  Once it has shutdown, it is safe to plug the RBF pin back in.  Pressing the pushbutton with the RBF pin inserted will not turn on the Pi.

Make the six JST 2.0 to JST JCY cables that connect the solar panels to the main board as shown here:

![Pi](https://countingfromzero.net/amsat/vb7/stack9.jpg)

Plug them into each of the JST 2.0 connectors for +X, +Y, -X, -Y, +Z, and -Z.  Using a sharpie to label the solar panel identifier on the JST JCY connector is a good idea. Route all the connectors out the -X side of the board stack, as shown here:

![Pi](https://countingfromzero.net/amsat/vb7/stack10.jpg)

The Board Stack is now ready to go into the Frame.  See the Frame page for instructions to build the frame.  Slide the Board Stack into the frame.  

If you are using the SMA antenna, you will need the SMA cable and the SMA antenna:

![Pi](https://countingfromzero.net/amsat/stack/sma_antenna.jpg)

Connect the SMA coax to the SMA connector on the Main board. Unscrew the thread on the SMA cable and insert it through the circular hole in the frame top: 

![Pi](https://countingfromzero.net/amsat/vb7/stack11.jpg)

On the bottom of the frame, use four M2.5 screws to secure the stack to the frame. 

![Underside of Frame](http://countingfromzero.net/amsat/vb5/underside.JPG)

Then connect the -Z solar panel to the right JST JCY connector:

![Pi](https://countingfromzero.net/amsat/stack/stack13.JPG)

Attach the -Z solar panel:

![Pi](https://countingfromzero.net/amsat/stack/stack14a.JPG)

Flip the Frame and Board Stack right side up:

![Pi](https://countingfromzero.net/amsat/stack/stack15.JPG)

Connect up the solar panels to the correct JST JCY connector:

![Pi](https://countingfromzero.net/amsat/stack/stack16.JPG)

The threads on the coax on the top frame allow the antenna to be connected:

![Pi](https://countingfromzero.net/amsat/vb7/stack12.jpg)

The top and solar panel can be connected:

![Pi](https://countingfromzero.net/amsat/vb7/stack13.jpg)

Put the top of the Frame on:

![Pi](https://countingfromzero.net/amsat/vb7/stack_complete.jpg)

The Board Stack is now complete!
