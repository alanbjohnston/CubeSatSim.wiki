# Step 6c: Solar Board Testing

For this test, you will need a computer with the Arduino IDE software installed and the setup used to test the sensors with the solderless breadboard.

Here are the parts you need:

* Fully built Solar Board
* Raspberry Pi Pico or Pico W
* Micro USB Cable for programming Pico
* Jumper wires (female to male)
* Solar Panel with connector
* LED lamp

![IMG_0348](https://user-images.githubusercontent.com/25288070/230094137-f09a3330-6aef-4729-8767-182935ac48fd.jpg)

You will need the programmed Raspberry Pi Pico processor connected via micro USB cable to your computer running the Arduino IDE. If the Pico is programmed, when you power it up, after about twenty seconds, the green LED on the Pico should flash a Morse Code message. If your Pico hasn't been programmed yet, follow theses instructions first [V2 Pico Software](https://github.com/alanbjohnston/CubeSatSim/wiki/V2-Solar-Board-Testing/V2-Pico-Software).

## Video

A video of this step.

## Testing Solar Board

In this step, you will look at the output of the Pico to verify correct operation.

Here is a map of the Pico pins as viewed from the top: https://pico.pinout.xyz/

Make these jumper connections between the Pico and the Solar Board. You will need to make the connections on the bottom of the Solar Board connector:

    Connect the pico pin 3V3 (pin 36) to the Solar Board pin 1
    Connect the pico pin GP4 (pin 6) to the Solar Board pin 3
    Connect the pico pin GP5 (pin 7) to the Solar Board pin 5
    Connect the pico pin GND (pin 38) to the Solar Board pin 9

Here is how this should look.

![230798182-ad1d0727-ba94-4c54-b4d2-d141a024ca99](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/ba5e7fc6-aafd-4ac8-b8b2-435cf4bc14af)

![230094277-e50c2e94-293b-4d35-9957-35c52e771e97](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/ce21a069-97b2-48d5-bc67-bf8b5f4fcfc3)

![230094298-60eec0a9-216d-4d59-a454-40eb41f795da](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/da5cadbb-28be-429e-801b-ecc313b6a7cb)

Now plug the micro USB cable to the Pico into your computer to power the board.

The Pico board should power up normally.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a `v` in the Serial Monitor then return and look for this output showing the sensors.

    Read INA219 voltage and current
    Querying INA219 voltage and current sensors
    +X   (1 0x40) Voltage:  0.95V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.99V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  1.02V  Current: 0.20 mA

You can then plug a Solar Panel into the +X connector on the Solar Board and type a v again to see the voltage.

![230094463-6314f261-eee6-4a0e-8220-3589c74de9b9](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8b556cc6-3e81-42ff-ae83-38af4b9d6866)

Do the same thing for a Solar Panel in the +Y connector on the Solar Board and see the voltage.

Unplug the USB cable to the computer to power down the Pico and the Solar Board.

Next, move two of the jumpers on the Solar Board:

    Connect the pico pin GP2 (pin 4) to the Solar Board pin 16
    Connect the pico pin GP3 (pin 5) to the Solar Board pin 18

![230101222-a8327ce7-15d4-423b-a47e-0e9c1dab2bb4](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/66d20941-4688-4d81-90fc-c96b4ab642c0)

Plug the USB cable back into your computer to power up the Solar Board.

Just as before, plug a Solar Panel into each of the +Z, -X, -Y, and -Z connectors on the Solar Board and verify you see the voltage.

The Solar Board has now been tested and is ready for the Flat Sat Testing!

With a Solar Panel plugged into the +X connector under normal room lighting, you will see something like this when you enter a `v`:

    Read INA219 voltage and current
    
    Querying INA219 voltage and current sensors
    
    +X   (1 0x40) Voltage:  3.79V  Current: 0.40 mA
    +Y   (1 0x41) Voltage:  0.95V  Current: -0.50 mA
    +Bat (1 0x44) Voltage:  3.64V  Current: 0.00 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: 0.00 mA
    -X   (2 0x41) Voltage:  0.95V  Current: 0.30 mA
    -Y   (2 0x44) Voltage:  0.96V  Current: -0.20 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.40 mA

With a Solar Panel plugged into the +X connector under direct LED lamp illumination, you will see something like this when you input a `v`:

    Read INA219 voltage and current
    
    Querying INA219 voltage and current sensors
    
    +X   (1 0x40) Voltage:  6.12V  Current: 0.30 mA
    +Y   (1 0x41) Voltage:  0.97V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  6.00V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0.97V  Current: -0.20 mA
    -X   (2 0x41) Voltage:  0.97V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.98V  Current: 0.20 mA
    -Z   (2 0x45) Voltage:  0.97V  Current: -0.10 mA

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a `v` in the Serial Monitor then return and look for this output showing the sensors.

    Read INA219 voltage and current
    
    Querying INA219 voltage and current sensors
    
    +X   (1 0x40) Voltage:  0.95V  Current: -0.05 mA
    +Y   (1 0x41) Voltage:  0.99V  Current: 0.10 mA
    +Bat (1 0x44) Voltage:  1.02V  Current: 0.20 mA
    +Z   (2 0x40) Voltage:  0.95V  Current: -0.30 mA
    -X   (2 0x41) Voltage:  0.95V  Current: -0.10 mA
    -Y   (2 0x44) Voltage:  0.95V  Current: -0.10 mA
    -Z   (2 0x45) Voltage:  0.94V  Current: -0.10 mA

Just as before, plug a Solar Panel into each of the +Z, -X, -Y, and -Z connectors on the Solar Board and verify you see the voltage.

The Solar Board has now been tested and is ready for the [Flat Sat Testing](V2-Flat-Sat-Testing)!


