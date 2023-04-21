### Stacking the Boards

If the [V2 Flat Sat Testing](V2-Flat-Sat-Testing) has completed successfully, you can stack the boards.

## Video

Here is a [video of this step.](https://villanova.zoom.us/rec/play/eGJ2vn1m5GbB0hyGKlWO7AyqMDr4M1jjNdpObXVxOvqZqlxYxkGSV3W7cc2Yf5yj8WX_73lYFIsnp6aV.d5SDB49FOYO8xaZx?autoplay=true&startTime=1680353692000)

You will need:

* Pico Board with sensors and Canera installed and RBF plug inserted
* Solar Board
* Battery Board
* two GPIO stacking headers (short version)
* various 2.5mm standoffs

he three boards in the board stack are shown here:

![IMG_6963](https://user-images.githubusercontent.com/25288070/221390480-304f6e49-53f8-4d0c-b4dd-313e3c7018d5.jpeg)

The stacking order is (from the bottom, left to right in the above image) [Batt board](V2-Batt), [Pico board](V2-Pico), [Solar board](V2-Solar).  The [ESP32-CAM](ESP32-CAM-for-Pico) plugs into the Pico board. The extra stacking headers are already plugged into the Batt board and the Pico board in this photo.

The standoffs to use are M2.5.  screws are used on the top and on the bottom through the bottom frame.

This image shows the hardware with the left side at the top:

![IMG_0293](https://user-images.githubusercontent.com/25288070/229292396-405633ad-c977-47b0-a56e-8184e6d1942d.jpeg)

![IMG_0292](https://user-images.githubusercontent.com/25288070/229292410-33a48662-8e8e-46f3-a9ea-222a7989b08d.jpeg)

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

You should now test thoroughly the board stack by running these tests: [V2 CubeSatSim Test Plan](V2-CubeSatSim-Test-Plan)

The stack is now ready to be installed in the Frame in [V2 Final Integration](V2-Final-Integration)
