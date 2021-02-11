The four boards in the board stack are shown here along with the 2.5mm nylon spacers:

![Board Parts](https://countingfromzero.net/amsat/vb7/stack1.jpg)

Standoffs are described by the thread size (M2.5 in this case), length of the standoff (6, 10, and 15mm), and length of the standoff threads if any (+6mm). Also M2.5 screws and nuts are used.  Here are the standoff pieces needed for the three board stack along with their names:

![Board Parts](https://countingfromzero.net/amsat/vb7/standoffs.jpg)

Start by adding standoffs to the bottom of the Pi Zero W board next to the GPIO header (2x M2.5 6mm+6mm):

![Pi](https://countingfromzero.net/amsat/vb7/stack2.jpg)

Next, add spacers to the top of the Pi Zero W board next to the GPIO header (2x M2.5 10mm):

![Pi](https://countingfromzero.net/amsat/vb7/stack3.jpg)

Now, put the Main Board on top of the Pi Zero W while also adding two spacers under the main board (2x M2.5 10mm, 2x M2.5 nuts, 2x M2.5 6mm+6mm):

![Pi](https://countingfromzero.net/amsat/vb7/stack4.jpg)

At this point, you can still plug a Pi power supply micro USB connector directly into your Pi and run the Pi and the Main Board. If, however, you plug the Pi power supply into the Main Board, the Pi will not boot - the board does not run without the batteries connected.

When the Pi powers up, and you have done the [software installation](Software-Install), you will hear your Morse Code (CW) callsign then you will hear telemetry radio signals.  Note that the pushbutton will not function yet to shutdown or reboot the Pi. 

Why?

To continue your build, add four spacers on top of the Main Board (4x M2.5 15mm+6mm, 4x M2.5 10mm+6mm).  Note that an extra stacking GPIO header is used to increase the space between boards:

![Pi](https://countingfromzero.net/amsat/vb7/stack5.jpg)

Make sure the Remove Before Flight (RBF) pin is inserted and the Pi power supply is not connected directly to the Pi. This will ensure that the Pi will not power up before you are ready.  Plug in the JST 2.0 connector from the Battery Board into the Main Board then plug the Battery board on top.

![Pi](https://countingfromzero.net/amsat/vb7/stack6.jpg)

Now add more standoffs (4x M2.5 15mm+6mm, 4x M2.5 10mm+6mm):

![Pi](https://countingfromzero.net/amsat/vb7/stack7.jpg)

Plug the STEM Payload Board on top and secure with four screws (4x M2.5 screws):

![Pi](https://countingfromzero.net/amsat/vb7/stack8.jpg)

You can test the CubeSatSim by removing the RBF pin.  Unless the batteries are fully depleted (NiMH batteries normally come charged up), the green light on the Pi will flicker and the CubeSatSim will boot up and start running.  

The green LED on the Main Board will be lit up after booting is complete and the software is running.  The blue LED on the Main Board will be lit up when the CubeSatSim is transmitting.  The red LED on the Main Board will be lit up when the battery is being charged by either the micro USB power supply or by the solar panels.

The pushbutton on the Main Board can now be used to reboot or shutdown the CubeSatSim.  Pressing and releasing the pushbutton will cause the green LED to turn off and the Pi to reboot. Pressing and holding the pushbutton for 3 seconds will cause the green LED to flash three times then go out.  This will shutdown the Pi.  Once it has shutdown, it is safe to plug the RBF pin back in.  Pressing the pushbutton with the RBF pin inserted will not turn on the Pi.

Make the six JST 2.0 to JST JCY cables that connect the solar panels to the main board as shown here:

![Pi](https://countingfromzero.net/amsat/vb7/stack9.jpg)

Plug them into each of the JST 2.0 connectors for +X, +Y, -X, -Y, +Z, and -Z.  Using a sharpie to label the solar panel identifier on the JST JCY connector is a good idea. Route all the connectors out the -X side of the board stack, as shown here:

![Pi](https://countingfromzero.net/amsat/vb7/stack10.jpg)

The Board Stack is now ready to go into the Frame.  See the Frame page for instructions to build the frame.  Slide the Board Stack into the frame.  Connect the SMA coax to the SMA connector on the Main board. Unscrew the thread on the SMA cable and insert it through the circular hole in the frame top: 

![Pi](https://countingfromzero.net/amsat/vb7/stack11.jpg)

On the bottom of the frame, use four M2.5 screws to secure the stack to the frame. Then connect the -Z solar panel to the right JST JCY connector:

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
