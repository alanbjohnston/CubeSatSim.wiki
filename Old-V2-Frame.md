# Step 7b: Frame Print and Partial Assembly

**If the images fail to load, download this PDF with all the images.** http://cubesatsim.org/pages/beta/V2%20Frame.pdf

In this step, you will 3D print the CubeSatSim frame and partially assemble it.

## Frame Print

Here are the v2 Frame STL files: https://github.com/alanbjohnston/CubeSatSim/tree/master/hardware/frame/v2.0

You need to print two of the top/bottom part and one of each side part and a RBF plug.  

## Frame Test Assembly with Solar Panels

In this step, we will do a Frame test assembly and mount some of the Solar Panels on the Frame.

Here's the frame parts with the ten Solar panels, plastic screws and nuts, and tape/velcro to secure the panels to the frame:

![Stack and Solar Board](http://cubesatsim.org/v2/stacking/frame_parts.jpg)

Here's the frame when it is put together:

![new_frame](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a09916a0-2279-463a-a5c5-21afec61cc77)

The 1U frame of the CubeSatSim has solar panels on each face, which are labeled by the Cartesian axes X, Y, and Z. For the sides that face in the direction of the axes (see https://en.wikipedia.org/wiki/Cartesian_coordinate_system#/media/File:Coord_system_CA_0.svg), they are labeled +X, +Y, and +Z.  For the sides that face in the opposite direction, they are labeled -X, -Y, and -Z.  The CubeSat Design Specification (CDS) standard also has drawings showing the X, Y, and Z sides of a 1U CubeSat https://www.cubesat.org/cds-announcement. Here is a figure from that document:

![X Y Z Coordinates](http://countingfromzero.net/amsat/camera/X_Y_Z_CubeSat.PNG)

On the CubeSatSim, the **+Z side** is the top of the CubeSatSim, the **+X side** has the pushbutton, micro USB connector, and the LEDs.  The Main printed circuit board has the axes labeled on it as well.

Start with the top and bottom of the frame (the +Z and -Z sides).  One solar panel is mounted on each.  Cut four strips of velcro or double stick tape. Peel the backing on one side and stick them on the ribs on the frame:

![4](https://github.com/user-attachments/assets/5f37ad01-306e-4098-aa77-9cb44346fd41)

Peel the backing on the other side and stick the solar panels onto the frame, making sure the JST connectors go to the inside of the frame. Here's how they look when mounted:

![5](https://github.com/user-attachments/assets/38f85c11-3098-457a-af19-89bd88bc51d6)

Attach the two sides to the frame bottom.  Don't tighten the four screws since you are going to be taking the frame a part at the end of this step.

![6](https://github.com/user-attachments/assets/6b8abf04-1316-43fb-9137-38a222b8ac53)

We will start with the -X side.  Cut four pieces of velcro and peel one side of the backing and attach to the rows of the frame piece with the camera mount.  Don't stick to the frame bottom, just the side frame:

![8](https://github.com/user-attachments/assets/bcb22827-c33f-402d-9d24-e5abb5dcfa0f)
![7](https://github.com/user-attachments/assets/a5851a25-e7c0-4d47-8d16-a4050b2988b2)

Then peel the other backing and attach the solar panels, again making sure the JST cables go the inside of the frame:

![9](https://github.com/user-attachments/assets/eab52f4d-6b5e-4815-b908-a21a61fd6aca)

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