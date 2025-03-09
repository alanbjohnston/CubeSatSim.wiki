# Step 7b: Frame Print and Partial Assembly

**If the images fail to load, download this PDF with all the images.** http://cubesatsim.org/pages/beta/V2%20Frame.pdf

In this step, you will 3D print the CubeSatSim frame and partially assemble it.

## Frame Print

Here are the v2 Frame STL files: https://github.com/alanbjohnston/CubeSatSim/tree/master/hardware/frame/v2.0

You need to print two of the top/bottom part and one of each side part.  

## Frame Test Assembly with Solar Panels

In this step, we will do a Frame test assembly and mount some of the Solar Panels on the Frame.

## Video

A video of [this step is available here.](https://villanova.zoom.us/rec/play/OG9frBdgA2RA0dOLK2X6tfLH1q1bGtPj7CTUXIFjljkmVIU9kkuN3sUoTpgie4PjPP9bGU0F6H4Vr9PM.CrPcEasxBYkkpmti?autoplay=true&startTime=1702835516000)

Note that the video and the photos here show velcro to attach the solar panels, the new recommendation is to use clear double stick tape https://www.amazon.com/dp/B00004Z4BU It is easier to remove with velcro, but with the double stick tape, the solar panels are held more securely.

Here's the frame parts with the ten Solar panels, plastic screws and nuts, and tape/velcro to secure the panels to the frame:

![IMG_4859](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/9d81c5be-0306-4bfe-8679-32db75ef21f7)

Here's the frame when it is put together:

![new_frame](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a09916a0-2279-463a-a5c5-21afec61cc77)

The 1U frame of the CubeSatSim has solar panels on each face, which are labeled by the Cartesian axes X, Y, and Z. For the sides that face in the direction of the axes (see https://en.wikipedia.org/wiki/Cartesian_coordinate_system#/media/File:Coord_system_CA_0.svg), they are labeled +X, +Y, and +Z.  For the sides that face in the opposite direction, they are labeled -X, -Y, and -Z.  The CubeSat Design Specification (CDS) standard also has drawings showing the X, Y, and Z sides of a 1U CubeSat https://www.cubesat.org/cds-announcement. Here is a figure from that document:

![X Y Z Coordinates](http://countingfromzero.net/amsat/camera/X_Y_Z_CubeSat.PNG)

On the CubeSatSim, the **+Z side** is the top of the CubeSatSim, the **+X side** has the pushbutton, micro USB connector, and the LEDs.  The Main printed circuit board has the axes labeled on it as well.

Start with the top and bottom of the frame (the +Z and -Z sides).  One solar panel is mounted on each.  Cut four strips of velcro or double stick tape. Peel the backing on one side and stick them on the ribs on the frame:

![IMG_4856](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/2b56baab-3230-43cf-a358-9ee64af61cbb)

Peel the backing on the other side and stick the solar panels onto the frame, making sure the JST connectors go to the inside of the frame. Here's how they look when mounted:

![IMG_4852](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d4fdd2e6-e4fe-4c3b-a162-40dc258476e1)

You can use a small amount of hot glue to mount the nuts in the top and bottom frame as you attach them.  This prevents the screws from falling out when you disassemble the frame later in this step.  However, be careful not to get glue in the threads.

![IMG_0532](https://user-images.githubusercontent.com/25288070/232533521-326eb468-47a4-4668-8eb7-ca4263bb8791.jpg)
![IMG_0530](https://user-images.githubusercontent.com/25288070/232533534-82e75f29-2df8-4597-b292-596ba50ace3d.jpg)

Attach the two sides to the frame bottom.  Don't tighten the four screws since you are going to be taking the frame a part at the end of this step.

![IMG_4865](http://github.com/alanbjohnston/CubeSatSim/assets/25288070/99aca11c-8289-41e6-a3eb-c178dd4cc271)

We will start with the -X side.  Cut four pieces of velcro and peel one side of the backing and attach to the rows of the frame piece with the camera mount.  Don't stick to the frame bottom, just the side frame:

![IMG_4849](http://github.com/alanbjohnston/CubeSatSim/assets/25288070/a981a41d-6c84-4d40-b699-a3b4fbe602fb)
![IMG_4851](http://github.com/alanbjohnston/CubeSatSim/assets/25288070/b4bba8ae-1321-4410-89b3-a52a1f320452)

Then peel the other backing and attach the solar panels, again making sure the JST cables go the inside of the frame:

![IMG_4844](http://github.com/alanbjohnston/CubeSatSim/assets/25288070/f2e27b90-528b-4c75-a5b0-9f3d8e9577af)
![IMG_4836](http://github.com/alanbjohnston/CubeSatSim/assets/25288070/9dea4ec9-6766-42b4-9da2-3ed1c4d491bd)

Here's how the panels look if they are removed:

![IMG_4846](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/af2511da-6a04-4301-a3ae-1336308d5398)

Now do the same for the +X side. Cut four velcro strips and attach to the frame.  Then attach the solar panels to the frame:  

![IMG_4838](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c7c81c7f-a406-4c78-bf24-a16a2842a25b)

We will mount the Solar Panels on the +Y and -Y sides when do our Final Assembly.

![IMG_4833](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/db8e405e-9c14-4443-90bf-cebc38614e8b)

![IMG_4834](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/3acfac58-f23f-4386-8106-9752ecfab698)

Remove the screws holding the frame together and separate the four sides.

The frame is now ready for the Final Assembly in [V2 Final Integration](Old-V2-Final-Integration)