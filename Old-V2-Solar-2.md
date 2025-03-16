# Step 6b: Building the CubeSatSim Solar SMT PCB Part 2

These are the instructions for building the Solar board v1.3.2 with SMT Components. 

These are the Through Hole instructions after the Solar SMT components have been installed and reflowed.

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

### Solar Board Through Hole Soldering

You will need:
- Stacking GPIO header J1 (mounted on the bottom of the PCB)
- 14 JST 2.0 connectors JP1 - JP6, JP10 - JP15 
- Soldering iron, solder
- Qwiic connector and 1x4 pin male header

![IMG_6113](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/530988cb-034d-40e9-a771-2efc03ec0713)

Start by mounting the GPIO header J1 on the bottom of the Solar PCB:

![IMG_6114](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/838fbd14-9e56-4829-9fd5-9c748a07549c)

Flip the board over and solder one pin on either side on the top.

![IMG_6115](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/b6ef265c-3d6e-419f-95be-e5c8f4dcb46c)

Check to make sure the header is fully inserted and straight:

![IMG_6117](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/694afadb-baa8-4c91-9899-259c497ad3a3)

Next, you will solder the JST 2.0 connectors.  Make sure you have the correct alignment of the connectors.  The slot should always face the edge of the PCB.

![IMG_6802](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/89f2c240-9f09-4ee3-9cf6-9d9f96f584f5)

Solder the pins on the bottom.

Next, insert the 1x4 pin male header into the top of the PCB:

![IMG_6930](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d972c0e2-937d-428a-8498-2eb6f7f4f314)

Flip the PCB over and solder the four pins.  Then flip the PCB to the top and place the Qwiic connector.  Hold in place with blue putty then solder pins on the top, being careful not to touch the black plastic connector with the hot iron.

![IMG_6798](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/d2928a95-b7f4-449d-8b13-37a425757708)

Here's how the board looks finished:

![IMG_6799](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/911ce2ec-da94-4ad1-9d43-923268690e23)

The next step is [V2 Solar Board Testing](Old-V2-Solar-Board-Testing)
