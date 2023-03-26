## Sensors for CubeSatSim V2

These instructions are for soldering and testing the Sensors.

Here are the parts you need:

- Raspberry Pi Pico or Pico W
- Micro USB Cable for programming Pico
- BME280 sensor and 1x4 male pin header
- MPU6050 sensor and 1x8 male pin header
- Two 4.7k resistors (purple yellow red bands)
- Solderless breadboard
- Jumper wires (at least 9)
- Soldering iron, solder

## Soldering the Sensors

The purple BME280 sensor and MPU6050 sensors need to have pin headers soldered onto them before they can be tested.

Make sure you solder the pin headers on the right side and the right way.

On the BME280, the side of the board with the sensor IC (the tiny metal can) should be up.  On the MPU6050, the side with all the components should be up.

Solder one pin then check to make sure the pin header is at right angles to the board.  If not, reheat the pin and straighten.  Finish soldering the rest of the pins.

The sensors are now ready to test.

## Testing the Sensors

Plug the Pico and the two sensors into the solderless breadboard as shown.

Here is a map of the Pico pins:

Start with this wiring on the Pico:

* Plug in one 4.7k resistor between Pico pin 6 and Pico pin 36.
* Plug in another 4.7k resistor between Pico pin 7 and Pico pin 36.
* Plug in a jumper wire between Pico pin 17 and Pico pin 36.

Now connect the micro USB cable into the Pico board.  

Install the Arduino IDE with Pico boards.

Download the latest Pico code by opening this link in your browser: https://github.com/alanbjohnston/CubeSatSim/releases/download/v0.39/cubesatsim.ino.rpipicow.v0.39.uf2  This will download a file cubesatsim.ino.rpipicow.v0.39.uf2 

Hold down the button on the pico while you plug in the USB cable to the Pico

A flash drive called RPI-RP2 should have mounted on your computer.

Drag the UF2 file you downloaded to this flash drive.

Open the Arduino Serial Monitor and type a ? then return and you should get this: OK BME 0 0 0 0 MPU 0 0 0 0

Unplug the Pico USB cable to your computer.

Now wire up the BME280 sensor by wiring:

* A jump wire from VIN to pin 36 on the Pico
* A jump wire from GND to pin 38 on the Pico
* A jump wire from SCL to pin 6 on the Pico
* A jump wire from SDA to pin 7 on the Pico

Plug the Pico USB cable to your computer.  Close the Serial Monitor in the Arduino IDE then reopen it.

Now type a ? then return and you should see non zero data after BME

Unplug the Pico USB cable to your computer.

Now wire up the MPU6050 sensor by wiring:

* A jump wire from VCC on the MPU6050 to VIN on the BME280
* A jump wire from GND on the MPU6050 to GND on the BME280
* A jump wire from SCL on the MPU6050 to SCL on the BME280
* A jump wire from SDA on the MPU6050 to SDA on the BME280

Plug the Pico USB cable to your computer.  Close the Serial Monitor in the Arduino IDE then reopen it.

Now type a ? then return and you should see non zero data after BME and MPU

Verify the BME data changes by breathing on the purple BME280 sensor then immediately typing a ? then return.  You should see an increase in temperature and humidity.

Verify the MPU data changes by tilting the solder less breadboard on its side then typing a ? then return.  You should see the acceleration data change

## Installation in the Pico Board

Once the sensors are soldered and tested, you are ready to plug them into the Pico board.

Make sure the Pico board is powered down.The MPU sensor goes in the upper right side of the Pico board, while the BME sensor goes in the lower side.

Once you plug in the sensors, power up the Pico board.  Connect the Pico micro USB to your computer and run the Arduino Serial Monitor.

Type a ? then return and you should see the same OK and payload data.

If a Ground Station is available, you can verify the sensor data in packets received in FoxTelem.








