# Battery Board v0.2

These are the instructions for building the Battery board. These instructions apply to the v0.2 board.

Here is the Batt PCB v0.2:

<img width="617" alt="Screen Shot 2023-01-21 at 10 26 04 PM" src="https://user-images.githubusercontent.com/25288070/213960923-7ed11efc-94cc-4cca-ae35-bf52bc10b7e1.png">

<img width="608" alt="Screen Shot 2023-01-21 at 10 26 12 PM" src="https://user-images.githubusercontent.com/25288070/213960925-860f2db5-f12d-477e-ac29-4888720dafa8.png">

And the schematic:
<img width="1085" alt="Screen Shot 2022-09-27 at 11 06 19 AM" src="https://user-images.githubusercontent.com/25288070/192564001-d8d2b159-8a21-41a4-b2fb-f540811350da.png">

## Video

A video of this step is [here.](https://villanova.zoom.us/rec/play/3_yN-EUKhhDQsvn5ILA48wZxsriO_k4XboKdu3KvTKidkMKCEEXye9bt1M3o6k4Wjde5ewhxtA9jV3xw.Uk3VLnjEX97NqSjW?autoplay=true&startTime=1679933110000)

## Assembly

All the files for this board are here. [https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/batt/v0.2](https://github.com/alanbjohnston/CubeSatSim/tree/pico/hardware/batt/v0.2)

The battery board components are:
* Batt PCB v0.2
* Stacking GPIO header
* 3 cell battery holder
* mounting square
* 3 NiMH AA batteries
* zip tie

IMPORTANT NOTE: The v0.2 PCB says `4 cell NiMH batteries` but we are using a 3 cell holder and 3 cells instead.

IMPORTANT NOTE: There is a JST 2.0 connector on the board but the new design supplies power through GPIO pin 4 so this connector is only needed for other uses.

IMPORTANT NOTE: If the RBF switch is not installed (or JP5 not cut) or the RBF pin not inserted, the Pico will power up when the Batt board is plugged into the GPIO header stack.

![IMG_0179](https://user-images.githubusercontent.com/25288070/228092374-3b1a46cc-91af-46c8-8eee-9907e236265a.jpeg)

Flip the PCB over to the bottom side and install the GPIO stacking header:

![IMG_0180](https://user-images.githubusercontent.com/25288070/228092401-65a8d4f8-1f25-40bf-ad6d-15409d058623.jpeg)

Flip the PCB over the top side and carefully solder only the 4 pins on either side of the GPIO connector:

![IMG_6578](https://user-images.githubusercontent.com/25288070/213876686-90f71b6c-f9be-434a-b7ed-d2b12993c5b1.jpeg)

Stick the mounting square on the PCB ready to mount the battery holder:

![IMG_0181](https://user-images.githubusercontent.com/25288070/228092542-2d695c8e-6110-45fd-aa6c-c03e49b87f15.jpeg)

Mount the 3 cell battery holder on the PCB top:

![IMG_0182](https://user-images.githubusercontent.com/25288070/228092586-195c5623-4e9c-4d4f-9a83-1a8c1fe6deeb.jpeg)

Flip the PCB upside down and solder the two pins:

![IMG_6581](https://user-images.githubusercontent.com/25288070/213876756-14a5b2f3-6132-4bcc-bbfc-3ca2c2db9681.jpeg)

Trim the leads after soldering:

![IMG_6582](https://user-images.githubusercontent.com/25288070/213876768-bd3e0466-e01d-44ee-a2a8-4cb2b4c09097.jpeg)

Insert the 3 NiMH AA batteries:

![IMG_0183](https://user-images.githubusercontent.com/25288070/228092637-7abef203-8f69-468b-af9d-bb51081b2491.jpeg)

Check for a voltage around 5V with a multi meter set to DC voltage using the BAT+ and BAT- terminals on the top of the PCB:

![IMG_0193](https://user-images.githubusercontent.com/25288070/228092664-d55e3253-ec5a-4850-a3c6-4d7692eab6c1.jpeg)

Secure the batteries with the zip tie.

Cut off the tail of the zip tie after tightening.

The Battery board is now ready for [V2 Flat Sat Testing](V2-Flat-Sat-Testing)