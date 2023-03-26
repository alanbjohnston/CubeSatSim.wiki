# Battery Board v0.2

These are the instructions for building the Battery board. These instructions apply to the v0.2 board.

Here is the Batt PCB v0.2:

<img width="617" alt="Screen Shot 2023-01-21 at 10 26 04 PM" src="https://user-images.githubusercontent.com/25288070/213960923-7ed11efc-94cc-4cca-ae35-bf52bc10b7e1.png">

<img width="608" alt="Screen Shot 2023-01-21 at 10 26 12 PM" src="https://user-images.githubusercontent.com/25288070/213960925-860f2db5-f12d-477e-ac29-4888720dafa8.png">

And the schematic:
<img width="1085" alt="Screen Shot 2022-09-27 at 11 06 19 AM" src="https://user-images.githubusercontent.com/25288070/192564001-d8d2b159-8a21-41a4-b2fb-f540811350da.png">

All the files for this board are here. [https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/batt/v0.2](https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/batt/v0.2)

The battery board components are:
* Batt PCB v0.2
* Stacking GPIO header
* 3 cell battery holder
* mounting square
* 3 NiMH AA batteries
* zip tie

IMPORTANT NOTE: There is a JST 2.0 connector on the board but the new design supplies power through GPIO pin 4 so this connector is only needed for other uses.

IMPORTANT NOTE: If the RBF switch is not installed (or JP5 not cut) or the RBF pin not inserted, the Pico will power up when the Batt board is plugged into the GPIO header stack.

![IMG_6576](https://user-images.githubusercontent.com/25288070/213878241-9867007e-cd49-464d-bdb6-d5ecc395c92a.jpg)

Flip the PCB over to the bottom side and install the GPIO stacking header:

![IMG_6579](https://user-images.githubusercontent.com/25288070/213876558-784de7b3-e728-48ce-8458-0dd98622e8c8.jpeg)

Flip the PCB over the top side and carefully solder only the 4 pins on either side of the GPIO connector:

![IMG_6578](https://user-images.githubusercontent.com/25288070/213876686-90f71b6c-f9be-434a-b7ed-d2b12993c5b1.jpeg)

Stick the mounting square on the PCB ready to mount the battery holder:

![IMG_6580](https://user-images.githubusercontent.com/25288070/213876705-8ab9a42a-c733-4193-9f6a-87cef234e254.jpeg)

Mount the 3 cell battery holder on the PCB top:

![IMG_6583](https://user-images.githubusercontent.com/25288070/213876725-e1ae9f2f-17f9-4538-985e-a3602ce113d1.jpeg)

Flip the PCB upside down and solder the two pins:

![IMG_6581](https://user-images.githubusercontent.com/25288070/213876756-14a5b2f3-6132-4bcc-bbfc-3ca2c2db9681.jpeg)

Trim the leads after soldering:

![IMG_6582](https://user-images.githubusercontent.com/25288070/213876768-bd3e0466-e01d-44ee-a2a8-4cb2b4c09097.jpeg)

Insert the 3 NiMH AA batteries:

![IMG_6584](https://user-images.githubusercontent.com/25288070/213876784-d88dc8fa-67cd-41b1-9fde-b87a80587b42.jpeg)

Check for a voltage around 5V with a multi meter set to DC voltage using the BAT+ and BAT- terminals on the top of the PCB:

![IMG_6588](https://user-images.githubusercontent.com/25288070/213877007-9225f377-c987-4d1e-bd4d-2e322e04b538.jpg)

Secure the batteries with the zip tie:

![IMG_6585](https://user-images.githubusercontent.com/25288070/213876814-741b9fe2-01ec-4eaa-94e3-6f4ce34de980.jpeg)

Cut off the tail of the zip tie after tightening.

The Battery board is now ready for Flat Sat Testing