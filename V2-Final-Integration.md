# Step 8: Final Integration

* If the images fail to load, download this PDF with all the images * http://cubesatsim.org/pages/beta/V2%20Final%20Integration.pdf

If you have completed all three boards, Flat Sat testing, and Stacking, you are ready for Final Integration

You will need:

* Board Stack of three boards, fully tested
* Frame parts and hardware and solar panels, with test fit complete

## Video

A video of [this step is available](https://villanova.zoom.us/rec/play/LdkgtsyjOpDn15pW68ttbLsNNSVbhu3_VaL7eeFSZy39_VaUWICW8cn1LCbcq1iFijgWoNWMG7hPWrQ.5xbQyurD4pF_Lhuq?autoplay=true&startTime=1703097553000).


The Board Stack is now ready to go into the Frame.  

## Video

Here is a [video of the frame assembly](https://villanova.zoom.us/rec/play/LdkgtsyjOpDn15pW68ttbLsNNSVbhu3_VaL7eeFSZy39_VaUWICW8cn1LCbcq1iFijgWoNWMG7hPWrQ.5xbQyurD4pF_Lhuq?autoplay=true&startTime=1703097553000)

The 1U frame of the CubeSatSim has solar panels on each face, which are labeled by the Cartesian axes X, Y, and Z. For the sides that face in the direction of the axes (see https://en.wikipedia.org/wiki/Cartesian_coordinate_system#/media/File:Coord_system_CA_0.svg), they are labeled +X, +Y, and +Z.  For the sides that face in the opposite direction, they are labeled -X, -Y, and -Z.  The CubeSat Design Specification (CDS) standard also has drawings showing the X, Y, and Z sides of a 1U CubeSat https://www.cubesat.org/cds-announcement. Here is a figure from that document:

![X Y Z Coordinates](http://countingfromzero.net/amsat/camera/X_Y_Z_CubeSat.PNG)

On the CubeSatSim, the **+Z side** is the top of the CubeSatSim, the **+X side** has the pushbutton, micro USB connector, and the LEDs.  The **-X side** has the Camera.  The STEM Payload printed circuit board has the axes labeled on it as well.

In the [Step 6. Solar Panels and Frame](v1.3-6.-Solar-Panels-and-Frame) you soldered the JST connectors to the solar panels, did a test fit of the frame parts, and mounted the solar panels on the top (+Z), bottom (-Z), and sides (+X and -X).

To build the frame, we will now attach the board stack to the bottom frame, then attach the two sides, then the top.   

![292069094-f5535e82-49a3-46b0-96d9-933eb7f3b628](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b658e314-dc55-4373-b0db-ea51c5fceb60)
 
Four screws mount the bottom of the board stack to the frame bottom. In this photo, the LEDs and other connectors are facing to the left. The Pi Camera ribbon cable is routed as shown here:

![IMG_4901](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/f81d271d-ca5a-4d1b-bc46-ce3ca3f0a2e3)

Place the -Z frame on top and secure with four screws:

![IMG_4904 2](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/64859f26-d184-4193-9dfe-928cf35c2e74)

Flip it so the -Z frame is on the bottom. Here's how it looks from the +X side, the side with the LEDs and connectors.  

![IMG_4905](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/9ecc6abd-3268-47f9-80e9-7224f35f2215)

The Pi Camera should face outward on the **-X side** opposite the LEDs and switches as shown here:

![IMG_4907](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/34c3a0ae-3d48-44a9-acec-58e1ebc3ee65)

The solar panel JST connectors plug into the Solar board on the top of the stack.  Start by plugging in the JST connector from the bottom frame into the -Z solar panel connector on the Solar board.

If you are using the SMA antennas, make sure the SMA coax cables are screwed into the STEM Payload board.

The first frame side to be mounted is the -X side which has the Pi Camera mount.  We will mount the Camera using four M2 nylon screws and four M2 nylon nuts:  

![IMG_4911](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/1160bedc-52e3-40f4-b2c1-68feecf82747)

Here's how the Camera looks from inside and outside the frame when it is mounted. 

![IMG_5522](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d89144ac-09b5-4546-9b8e-fa2e89dae8a0)
![IMG_5525](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/5b9f5b9a-75b0-4bc0-9ee3-76fb79e4c851)

Carefully stand up the frame, being careful not to stress the Pi Camera ribbon cable and snap into position on the bottom frame. Here's how it looks from the outside:

![IMG_4915](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/a2e68821-6b08-4693-9b3b-d25fabbfd678)

Here's how it looks from the top:

![IMG_4921](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/07cbbf65-cc13-452c-b05a-364e6a2a11cc)

Secure the -X frame with two nylon screws and two nuts to the -Z bottom frame. 

![IMG_4925](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c4a1c7c4-08fa-4ed4-89ce-b7051cd7a80d)

Here is how it looks from the the -X side:

![IMG_4927](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/6c221cc9-1b68-4567-99a0-c8d22f8c2978)

Plug in the two -X solar panel JST cables into the Solar board.

The next frame side to be mounted is the **+X side**.  We will use the frame without the camera mount and two nylon screws and two nylon nuts.

![IMG_4930](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/20095812-40d7-458a-87e9-db7832d258e2)

Snap the side frame onto the bottom frame:

![IMG_4931](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/dffe839a-9f0c-4eb7-b0ce-82d05b8cfe9f)

Secure the side frame to the bottom frame with the two screws and nuts:

![IMG_4932](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/680c0d77-0e1f-49ee-8308-4716d08677fa)

Plug in the two +X JST cables into the Solar board.  Here's how it looks from the top with both sides attached and the solar panels plugged in:

![IMG_4936](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/05138147-f206-425a-b281-f5002b264f7a)

Next, we will  connect the top frame +Z, but we won't secure it with screws until all the solar panels have been plugged in:

![IMG_4941](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/777832ee-e758-41fb-9c83-ab78c712404e)

If you are using the SMA antennas, remove the nuts from the coax and insert the coax through the frame, then put the nut on the other side to secure the coax.  Plug in the +Z JST cable into the Solar board:

![IMG_4951](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8b1cc65c-30b6-4077-87aa-1bf493d2d45c)

Then, carefully bend the coax so that you can put the top frame in place:

![IMG_4952](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/97d7bae0-d5e3-41cc-b8b5-e8559d9d5e33)

The two SMA antennas can now be screwed on:

![IMG_4953](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/7743cacd-2933-400b-a959-c412729b7200)

Don't secure the top frame to the sides until all the solar panel connections have been made.

Note that the video and the photos here show velcro to attach the solar panels, the new recommendation is to use clear double stick tape https://www.amazon.com/dp/B00004Z4BU It is easier to remove with velcro, but with the double stick tape, the solar panels are held more securely.

Now we will attach the -Y solar panels with three pieces of tape/velcro for each panel:

![IMG_4958](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/701a8b13-fd44-4989-bde7-c59464aa5414)

Stick the tape/velcro to the frame as shown:

![IMG_4960](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/fa096296-2678-4c00-987d-46876c8560fc)

Plug the two -Y JST solar panel connections to the Solar board.  If you need to, you can raise the top frame since it isn't secured yet:

![IMG_4966](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/392a7b0a-753e-4121-9c17-b7e087da0b2c)

Stick the two solar panels onto the frame:

![IMG_4963](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b636d28f-5a03-464a-b24c-acb8e0c656eb)

Now do the same thing for the +Y solar panels.  First stick the tape/velcro to the frame.  Then connect the +Y JST connectors to the Solar board. Then stick the panels onto the frame. 

![IMG_4967](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/143e252d-a468-4359-9c8c-259c22296d8f)

Now you can secure the top frame using four plastic screws and four nuts

![IMG_4979](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/358cbb5b-bcc5-4845-8ed4-edf8e795ab84)

Here's how it looks:

![IMG_4969](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/1d4b992c-b6f3-452d-af67-b36932e6ceb2)


Remove the RBF switch and verify operation.

Congratulations!  Your CubeSatSimm is complete!

![IMG_0332](https://user-images.githubusercontent.com/25288070/229375488-63701339-4360-4db6-be86-f8981cb8b0fb.jpeg)

You should now test thoroughly your CubeSatSim by running these tests: [V2 CubeSatSim Test Plan](V2-CubeSatSim-Test-Plan)

