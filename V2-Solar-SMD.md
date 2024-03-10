## Building the CubeSatSim Solar SMD PCB

These are the instructions for building the Solar board with SMD Components.

Here is the Solar PCB v1.3.2:

<img width="607" alt="cubesatsim-solar-b1 3 2 _top" 
src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/634acbe3-b9d5-4d0f-8ec3-24764b56eafd">

<img width="652" alt="cubesatsim-solar-b1 3 2 _bottom" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/c6cbb5c2-3aeb-4943-8bb8-5537943ecb74">

Here is the schematic:

![schematic solar](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/9fce69ca-ea0b-488b-b97c-cf030605109f)

https://github.com/alanbjohnston/CubeSatSim/blob/beta-v1.3.1/hardware/beta-v1.3.2/cubesatsim-solar-b1.3.2_schematic.pdf

You will need these tools:

* Safety glasses (to protect eyes while soldering or trimming leads)
* Soldering iron and solder (I use lead-free solder, but leaded solder is easier to work with)
* Needle nose pliers (to bend leads and hold parts)
* Side cutters (to trim leads)
* glue, such as super glue gel to attach the JST connectors to the PCB

Other tools that are helpful:

*  [Blue mounting putty](https://www.amazon.com/Loctite-Fun-Tak-Mounting-2-Ounce-1087306/dp/B001F57ZPW/ref=sr_1_5_pp?crid=16JRC8JX6P0SD&keywords=blue%2Bputty&qid=1704722289&sprefix=blue%2B%2Caps%2C1090&sr=8-5&th=1)(to hold components in place while soldering) 

### Video

Here is a video of this step

## SMT Assembly

The best way to do SMT soldering is to use solder paste with a stencil and run the board through a reflow oven.  The instructions here will cover this approach.

Start with the stencil and apply solder paste:

![IMG_6618](https://user-images.githubusercontent.com/25288070/213924212-9ffad8f0-587e-40c7-8c77-72ccfde18e54.jpeg)

Note that the rest of the photos show the v0.3s version of the PCB, which is slightly different.

![IMG_6620](https://user-images.githubusercontent.com/25288070/213924232-6d6c3675-7bf3-4fcd-8b85-48bea9532662.jpeg)

Here's how the board looks with solder paste applied:
![IMG_6625](https://user-images.githubusercontent.com/25288070/213924256-06a1b0d5-50f7-4757-8f9c-c5f318bdc833.jpeg)

Resistors and capacitors on the board do not have any polarity.

The diodes have a bar to indicate polarity:

![IMG_6626](https://user-images.githubusercontent.com/25288070/213924300-9823f1cd-09ca-40e8-9639-9392f64988e2.jpeg)

Here's how they look installed with correct polarity:

![IMG_6627](https://user-images.githubusercontent.com/25288070/213924319-ac8b97bf-bcd1-4eb5-b63b-f81306d8f961.jpeg)

The INA219 ICs have a bar to indicate the side with pin 1:

![213924470-481dd75f-313c-4214-803b-45ee89bb46a2](https://user-images.githubusercontent.com/25288070/230890247-f47f4a83-f1b2-4b93-82c4-a07943deaf9a.jpg)

The PCB also has a bar to indicate pin 1, and all the ICs face the same way with the bar at the top.

![213924523-9c87bc6e-2bb3-4eca-9f7b-5eb32252059f-2](https://user-images.githubusercontent.com/25288070/230890876-cf5b2d8d-5dab-47dd-9f31-53eecbf2f837.jpeg)

Here's how all the ICs look installed:

![213924539-66e72cdd-4768-4624-baac-0de93c7f3460](https://user-images.githubusercontent.com/25288070/230890418-11a2c993-fbee-4e72-b87f-89fa2e545646.jpeg)

Here's all the components before going through the reflow oven:

![213924561-361746a8-6ace-4985-b453-0de72541f920](https://user-images.githubusercontent.com/25288070/230890482-42226c14-79c5-4e2b-a3b7-3b8c0eac5498.jpeg)

After the reflow oven, the board is ready to have the Through Hole components installed

The next step is the [Solar PCB Through Hole Instructions V2 Solar SMD 2](V2-Solar-SMD-2)
