## Solar Panels

These instructions are for soldering, testing, and trial mounting on the space frame.

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/_B9VFj6EpKJnsAuHRDn5pQx4TMIe23A41Q3ejD9-OI94fu8YUG0pxH6csMrciFTz7yI8PokYqBBlKZ0U.wNl2zkZEcuJ4_jXs?autoplay=true&startTime=1680354909000)

Any solar panel that is 5V - 6V and less than 90mm (45mm if two panels are used) in length will work.  For side with the camera and the side with the pushbutton, USB-C charging port, and the LEDs, the longest dimension of the solar panel is 45mm.

The recommended solar panels are 72mm x 45mm, and there are two mounted on each side, except the top and bottom that have just one.  (You can also mount two solar panels on the top and bottom, although the solar panels are commonly sold in batches of 10.

Your set of solar panels may contain a mix of panels.

## Solar Panel Soldering.

The 10 solar panels need to have the JST 2.0 connectors soldered on:

![IMG_6954](https://user-images.githubusercontent.com/25288070/221390966-00cf4dce-36ae-4146-8301-1430d372fafa.jpeg)

Some liquid flux can be applied to each pad of the solar panels to make soldering easier.  Also, hot glue can be used to stick the insulation of the wires to the panel to provide extra strength.

![IMG_6955](https://user-images.githubusercontent.com/25288070/221390998-13524770-cdf4-483d-9a36-1ecdf8da08d4.jpeg)

Here's how the panels look after the protective film is removed:

![IMG_6956](https://user-images.githubusercontent.com/25288070/221391009-f9acb34d-fad1-4cba-8474-730e5e3d14ec.jpeg)

##Solar Panel Testing

The solar panels are tested with the Digital Multi Meter (DMM).  They should be tested in constant illumination such as from the LED lamp.

### Open Circuit Testing

Open circuit testing measures the maximum voltage output.  Put the DMM on the DC volts scale and measure while illuminated. 

Test each panel to make sure they work.  

Note down the maximum voltage for each size of solar panel.

### Short Circuit Testing

Short circuit testing measures the maximum current output from the solar panel.  Put the DMM in DC Current (or Amps) mode and measure across the red and black leads while illuminated.

Test each panel to make sure they work.  

Note down the maximum voltage for each size of solar panel.

### Solar Panel Planning

The 1U frame of the CubeSatSim has solar panels on each face, which are labeled by the Cartesian axes X, Y, and Z. For the sides that face in the direction of the axes (see https://en.wikipedia.org/wiki/Cartesian_coordinate_system#/media/File:Coord_system_CA_0.svg), they are labeled +X, +Y, and +Z.  For the sides that face in the opposite direction, they are labeled -X, -Y, and -Z.  The CubeSat Design Specification (CDS) standard also has drawings showing the X, Y, and Z sides of a 1U CubeSat https://www.cubesat.org/cds-announcement. Here is a figure from that document:

![X Y Z Coordinates](http://countingfromzero.net/amsat/camera/X_Y_Z_CubeSat.PNG)

On the CubeSatSim, the **+Z side** is the top of the CubeSatSim, the **+X side** has the pushbutton, micro USB connector, and the LEDs.  The Pico printed circuit board has the axes labeled on it as well.

Snap together the 4 frame parts and choose one of the two sides to be the +X side (the other side part will then be -X).

If you have a mix of different solar panels, plan how they will be placed on the six sides of the CubeSat.  Keep in mind that the +X side needs an opening in the middle for the LEDs, pushbutton, and USB-C charging port.  Also, the -X side needs an opening in the middle for the Camera.

Document your plan and make sure your whole team is in consensus.

Once you agree, you can cut small pieces of velcro and use them to temporarily mount the solar panels.  You will then disassemble it and reassemble it after the Flat Sat testing.

Here's how to do it for all 72mm x 45mm panels:

Start with the top and bottom of the frame (the +Z and -Z sides).  One solar panel is mounted on each.  Two strips of velcro or double stick tape are used to secure them, aligned with the ribs on the frame:

![IMG_6982](https://user-images.githubusercontent.com/25288070/221391047-bd55ac7c-3e9a-4909-b278-1913935a7edd.jpeg)

Here's how they look when mounted:

![IMG_6983](https://user-images.githubusercontent.com/25288070/221391074-184322fa-f78e-47ee-8724-7c46238af6d7.jpeg)

Now get ready to attach the two sides to the frame bottom using the four plastic screws.  Just start the screws - do not tighten them:

![IMG_6986](https://user-images.githubusercontent.com/25288070/221391088-16f126a3-0e71-44ba-a79c-761715a68abb.jpeg)

Attach the two sides to the frame bottom:

![IMG_6989](https://user-images.githubusercontent.com/25288070/221391304-b68d6ae0-cd03-4070-948c-a665e535c945.jpeg)

The sides of the frame with supports that go all the way across are the +X and -X sides:

![IMG_6981](https://user-images.githubusercontent.com/25288070/221391203-bb76a25a-386c-4d82-b6e4-02e45d0692d2.jpg)

The sides of the frame with supports that are in a "D" shape, are the +Y and -Y sides:

![IMG_7007 2](https://user-images.githubusercontent.com/25288070/221391208-7fec3f55-1c2e-4ec8-897f-c2df6b8a10ea.jpg)

Now get ready to mount the solar panels on the +X, -X, +Y, and -Y sides:

![IMG_6995](https://user-images.githubusercontent.com/25288070/221391329-fd1f71fd-8c89-4cff-b7e8-f1b6ac0512ec.jpeg)

Start with the +Y side.  Attach the velcro or double stick tape to corners of the "D":

![IMG_6996](https://user-images.githubusercontent.com/25288070/221391350-565d5115-3590-4d40-afb0-b70fef2d3ae7.jpeg)

Slide the frame top in place so the sides are spaced correctly, but do not secure it.  Attach the solar panel.  The bottom of the solar panel should go slightly beyond the bottom frame:

![IMG_6997](https://user-images.githubusercontent.com/25288070/221391378-bb8b354b-a852-4120-ae19-a8f454cf1f02.jpeg)

Do the same to the top panel:

![IMG_6999](https://user-images.githubusercontent.com/25288070/221391397-e2075c02-3089-498d-9f3f-3eac7ad7218d.jpeg)

Now do the +X side:

![IMG_7002](https://user-images.githubusercontent.com/25288070/221391404-4869c5e8-7191-416f-ab0e-450ba6d82383.jpeg)

Attach the velcro or double stick tape to the horizontal frame parts:

![IMG_7004](https://user-images.githubusercontent.com/25288070/221391414-c033efbd-0746-42c6-8e15-1253b8d3afe7.jpeg)

Then attach the solar panels:

![IMG_7005](https://user-images.githubusercontent.com/25288070/221391418-b0896b83-a2a4-4ca4-8dfa-c2ba12a4d168.jpeg)

Do the same thing for the -Y and -X sides.  Here's how it looks with all the solar panels attached:

![IMG_7012](https://user-images.githubusercontent.com/25288070/221391448-10b29fb7-9635-430d-bdb7-2b1a0ca7c943.jpeg)

![IMG_7013](https://user-images.githubusercontent.com/25288070/221391458-ddd46c67-f94f-4375-8310-56aec25ea1cf.jpeg)

Now you are ready for final integration and assembly after the Flat Sat testing is complete.

Carefully remove the solar panels and take apart the frame, labeling and documenting so you can reproduce it again.




