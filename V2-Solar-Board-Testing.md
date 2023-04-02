## Solar Board Testing

For this test, you will need a computer with the Arduino IDE software installed and the setup used to test the sensors with the solderless breadboard.

Here are the parts you need:

* Raspberry Pi Pico or Pico W
* Micro USB Cable for programming Pico
* Two 4.7k resistors (purple yellow red bands)
* Solderless breadboard
* Jumper wires (male to male)

## Video

A video of this step is available here.

## Testing Solar Board

In this step, you will look at the log output of the Pico board to verify correct operation.

Start with the Pico wired to the Solderless Breadboard that you used in the Sensor step 

Here are the connections you should have made:

* Connect the pico pin GP4 (pin 6) to the breadboard. Call this SDA
* Connect the pico pin GP5 (pin 7) to the breadboard. Call this SCL
* Connect the pico pin 3V3 (pin 36) to the breadboard. Call this 3V3
* Connect the pico pin GND (pin 38) to the breadboard. Call this GND
* Connect the pico pin GP13 (pin 17) to the breadboard.  Call this GP13
* Connect a jumper wire between GP13 and 3V3.

Here is how this should look.

![IMG_0248](https://user-images.githubusercontent.com/25288070/229010201-fdecb984-59bc-48a5-a46a-bc0d052cf298.jpeg)

Now we will make four jumpers between the Solderless Breadboard and the Solar Board GPIO connector.  If you have M-F jumper wires, you can connect them to the pins sticking up on the top of the Solar Board.  if you have M-M jumper wires, you can connect them to the sockets on the bottom of the Solar Board.

* Connect the breadboard 3V3 to the Solar Board pin 1
* Connect the breadboard SDA to the Solar Board pin 3 
* Connect the breadboard SCL to the Solar Board pin 5 
* Connect the breadboard GND to the Solar Board pin 9

(Do we need the 4.7k resistors?)

Here is how it should look:

Now plug the micro USB cable to the Pico into your computer to power the board.

![IMG_0279](https://user-images.githubusercontent.com/25288070/229262153-e0cd6a38-f6df-452f-8dff-7eb36d71a0c0.jpeg)

The Pico board should power up normally.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a `v` in the Serial Monitor then return and look for this output showing the sensors.

`Read INA219 voltage and current`

`Querying INA219 voltage and current sensors`

`+X   (1 0x40) Voltage:  0.95V  Current: -0.05 mA`

`+Y   (1 0x41) Voltage:  0.99V  Current: 0.10 mA`

`+Bat (1 0x44) Voltage:  1.02V  Current: 0.20 mA`


You can then plug a Solar Panel into the +X connector on the Solar Board and type a `v` again to see the voltage.

Do the same thing for a Solar Panel in the +Y connector on the Solar Board and see the voltage.

Unplug the USB cable to the computer to power down the Pico and the Solar Board.


Next, move two of the jumpers on the Solar Board:

* Move the breadboard SDA jumper to the Solar Board pin 16 
* Move the breadboard SCL jumper to the Solar Board pin 18 


Plug the USB cable back into your computer to power up the Solar Board.

Run the Arduino IDE on your computer and open the Serial Monitor.

Type a `v` in the Serial Monitor then return and look for this output showing the sensors.

`Read INA219 voltage and current`

`Querying INA219 voltage and current sensors`

`+Z   (2 0x40) Voltage:  0.95V  Current: -0.30 mA`

`-X   (2 0x41) Voltage:  0.95V  Current: -0.10 mA`

`-Y   (2 0x44) Voltage:  0.95V  Current: -0.10 mA`

`-Z   (2 0x45) Voltage:  0.94V  Current: -0.10 mA`

Just as before, plug a Solar Panel into each of the +Z, -X, -Y, and -Z connectors on the Solar Board and verify you see the voltage.

The Solar Board has now been tested and is ready for the Flat Sat Testing!


