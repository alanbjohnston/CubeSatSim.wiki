## Stacking the Boards

The three boards in the board stack are shown here:

![IMG_6963](https://user-images.githubusercontent.com/25288070/221390480-304f6e49-53f8-4d0c-b4dd-313e3c7018d5.jpeg)

The stacking order is (from the bottom, left to right in the above image) Batt board, Pico board, Solar board.  The ESP32-CAM board plugs into the Pico board. The extra stacking headers are already plugged into the Batt board and the Pico board in this photo.

The standoffs to use are M2.5.  screws are used on the top and on the bottom through the bottom frame.

This image shows the hardware with the left side at the top:

![IMG_6712](https://user-images.githubusercontent.com/25288070/214889286-8af291f9-6ffd-4069-beb5-bcaaf95ddc8e.jpg)

The standoffs at the bottom are 4 M2.5 15mm.

The standoffs between each the three boards are made up M2.5 20mm+6mm and M2.5 6mm+6mm.  There are 8 of these.

Start stacking with the Batt board. The 15mm standoffs go underneath the board, and the four 20mm+6mm, nut, and 6mm+6mm stacks goes on the top.  The resulting stack looks like this:

![IMG_6965](https://user-images.githubusercontent.com/25288070/221390584-3bbc76dd-a3e1-4963-b7b2-0bf693759840.jpeg)

From the side, it looks like this:

![IMG_6964](https://user-images.githubusercontent.com/25288070/221390593-7a25863f-d24f-4cff-996d-a901fc233a5b.jpeg)

Next, plug the Pico board on top, making sure there is a stacking header in between the boards.  Make sure the RBF plug is inserted, otherwise the CubeSatSim will power up.

![IMG_6966](https://user-images.githubusercontent.com/25288070/221390629-358e3cce-f2c5-4d02-87af-2a9670c66d01.jpeg)

Plug the ESP32-CAM board into the side of the Pico board:

![IMG_6967](https://user-images.githubusercontent.com/25288070/221390640-bac5ff0d-b418-460f-b061-b0729e1e260a.jpeg)

Screw the four 20mm+6mm, nut, and 6mm+6mm stack into the board:

![IMG_6968](https://user-images.githubusercontent.com/25288070/221390673-8c92bbbd-16d6-4ed1-ae70-e97e0ef8b2f3.jpeg)

Next, plug the Solar board on top, meowing sure there is a stacking header in between:

![IMG_6969](https://user-images.githubusercontent.com/25288070/221390684-55c43618-4aca-45cd-a13c-45db5b4ba6cc.jpeg)

Secure the Solar board with four screws:

![IMG_6970](https://user-images.githubusercontent.com/25288070/221390691-af0df0fe-de1e-4d69-8c34-ace99e32d4a2.jpeg)

The four remaining screws are to secure the stack to the bottom of the frame.

The resulting stack looks like this:

![IMG_6660](https://user-images.githubusercontent.com/25288070/214890335-71688aa8-e91b-49f6-b0cc-8a8b9df09509.jpg)

The stack is now ready to be installed in the Frame

## Camera

The instructions for the ESP32-CAM are here: [ESP32 CAM for Pico](ESP32-CAM-for-Pico)

## Solar Panels

Any solar panel that is 5V - 6V and less than 90mm in length will work.  For side with the camera and the side with the pushbutton, USB-C charging port, and the LEDs, the longest dimension of the solar panel is 45mm.

The recommended solar panels are 72mm x 45mm, and there are two mounted on each side, except the top and bottom that have just one.  (You can also mount two solar panels on the top and bottom, although the solar panels are commonly sold in batches of 10.

The 10 solar panels need to have the JST 2.0 connectors soldered on:

![IMG_6954](https://user-images.githubusercontent.com/25288070/221390966-00cf4dce-36ae-4146-8301-1430d372fafa.jpeg)

Some liquid flux can be applied to each pad of the solar panels to make soldering easier.  Also, hot glue can be used to stick the insulation of the wires to the panel to provide extra strength.

![IMG_6955](https://user-images.githubusercontent.com/25288070/221390998-13524770-cdf4-483d-9a36-1ecdf8da08d4.jpeg)

Here's how the panels look after the protective film is removed:

![IMG_6956](https://user-images.githubusercontent.com/25288070/221391009-f9acb34d-fad1-4cba-8474-730e5e3d14ec.jpeg)


## Frame

Here are the v2 Frame STL files: https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/framev2

You need to print two of each.  Here's the frame parts with the ten Solar panels, plastic screws and nuts, and velcro to secure the panels to the frame:

![IMG_6957](https://user-images.githubusercontent.com/25288070/221391021-7436155e-d7e3-4fb2-978e-771d46ae45a2.jpeg)

The 1U frame of the CubeSatSim has solar panels on each face, which are labeled by the Cartesian axes X, Y, and Z. For the sides that face in the direction of the axes (see https://en.wikipedia.org/wiki/Cartesian_coordinate_system#/media/File:Coord_system_CA_0.svg), they are labeled +X, +Y, and +Z.  For the sides that face in the opposite direction, they are labeled -X, -Y, and -Z.  The CubeSat Design Specification (CDS) standard also has drawings showing the X, Y, and Z sides of a 1U CubeSat https://www.cubesat.org/cds-announcement. Here is a figure from that document:

![X Y Z Coordinates](http://countingfromzero.net/amsat/camera/X_Y_Z_CubeSat.PNG)

On the CubeSatSim, the **+Z side** is the top of the CubeSatSim, the **+X side** has the pushbutton, micro USB connector, and the LEDs.  The Main printed circuit board has the axes labeled on it as well.

Start with the top and bottom of the frame (the +Z and -Z sides).  One solar panel is mounted on each.  Two strips of velcro or double stick tape are used to secure them, aligned with the ribs on the frame:

![IMG_6982](https://user-images.githubusercontent.com/25288070/221391047-bd55ac7c-3e9a-4909-b278-1913935a7edd.jpeg)

Here's how they look when mounted:

![IMG_6983](https://user-images.githubusercontent.com/25288070/221391074-184322fa-f78e-47ee-8724-7c46238af6d7.jpeg)

Now get ready to attach the two sides to the frame bottom:

![IMG_6986](https://user-images.githubusercontent.com/25288070/221391088-16f126a3-0e71-44ba-a79c-761715a68abb.jpeg)

The sides of the frame with supports that go all the way across are the +X and -X sides:

![IMG_6981](https://user-images.githubusercontent.com/25288070/221391203-bb76a25a-386c-4d82-b6e4-02e45d0692d2.jpg)

The sides of the frame with supports that are in a "D" shape, are the +Y and -Y sides:

![IMG_7007 2](https://user-images.githubusercontent.com/25288070/221391208-7fec3f55-1c2e-4ec8-897f-c2df6b8a10ea.jpg)




