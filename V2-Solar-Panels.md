## Solar Panels

Any solar panel that is 5V - 6V and less than 90mm (45mm if two panels are used) in length will work.  For side with the camera and the side with the pushbutton, USB-C charging port, and the LEDs, the longest dimension of the solar panel is 45mm.

The recommended solar panels are 72mm x 45mm, and there are two mounted on each side, except the top and bottom that have just one.  (You can also mount two solar panels on the top and bottom, although the solar panels are commonly sold in batches of 10.

Your set of solar panels may contain a mix of panels.

The 10 solar panels need to have the JST 2.0 connectors soldered on:

![IMG_6954](https://user-images.githubusercontent.com/25288070/221390966-00cf4dce-36ae-4146-8301-1430d372fafa.jpeg)

Some liquid flux can be applied to each pad of the solar panels to make soldering easier.  Also, hot glue can be used to stick the insulation of the wires to the panel to provide extra strength.

![IMG_6955](https://user-images.githubusercontent.com/25288070/221390998-13524770-cdf4-483d-9a36-1ecdf8da08d4.jpeg)

Here's how the panels look after the protective film is removed:

![IMG_6956](https://user-images.githubusercontent.com/25288070/221391009-f9acb34d-fad1-4cba-8474-730e5e3d14ec.jpeg)

##Solar Panel Testing

The solar panels are tested with the Digital Multi Meter (DMM).  They should be tested in constant illumination such as from the LED lamp.

###Open Circuit Testing

Open circuit testing measures the maximum voltage output.  Put the DMM on the DC volts scale and measure while illuminated. 

Test each panel to make sure they work.  

Note down the maximum voltage for each size of solar panel.

###Short Circuit Testing

Short circuit testing measures the maximum current output from the solar panel.  Put the DMM in DC Current (or Amps) mode and measure across the red and black leads while illuminated.

Test each panel to make sure they work.  

Note down the maximum voltage for each size of solar panel.

### Solar Panel Planning

The 1U frame of the CubeSatSim has solar panels on each face, which are labeled by the Cartesian axes X, Y, and Z. For the sides that face in the direction of the axes (see https://en.wikipedia.org/wiki/Cartesian_coordinate_system#/media/File:Coord_system_CA_0.svg), they are labeled +X, +Y, and +Z.  For the sides that face in the opposite direction, they are labeled -X, -Y, and -Z.  The CubeSat Design Specification (CDS) standard also has drawings showing the X, Y, and Z sides of a 1U CubeSat https://www.cubesat.org/cds-announcement. Here is a figure from that document:

![X Y Z Coordinates](http://countingfromzero.net/amsat/camera/X_Y_Z_CubeSat.PNG)

On the CubeSatSim, the **+Z side** is the top of the CubeSatSim, the **+X side** has the pushbutton, micro USB connector, and the LEDs.  The Main printed circuit board has the axes labeled on it as well.

If you have a mix of different solar panels, plan how they will be placed on the six sides of the CubeSat.  Keep in mind that the +X side needs an opening in the middle for the LEDs, pushbutton, and USB-C charging port.  Also, the -X side needs an opening in the middle for the Camera.



