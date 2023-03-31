## Sensors for CubeSatSim V2

These instructions are for soldering and testing the Sensors.

## Video

Here is a [video of this step](https://villanova.zoom.us/rec/play/SnUvpFuLqFE5MmtWMenXcTJAEXuTPtmLQrH0j2RJh-KjDwU4ZLcGEYNcTCwm78b3hN3KQE0SQxkVM4GH.PUX3fx2BkEm6CS_1?autoplay=true&startTime=1680195548000)

Here are the parts you need:

- Raspberry Pi Pico or Pico W
- Micro USB Cable for programming Pico
- BME280 sensor and 1x4 male pin header
- MPU6050 sensor and 1x8 male pin header
- Two 4.7k resistors (purple yellow red bands)
- Solderless breadboard
- Jumper wires (male to male and male to female)
- Soldering iron, solder

## Soldering the Sensors

The purple BME280 sensor and MPU6050 sensors need to have pin headers soldered onto them before they can be tested.

Make sure you solder the pin headers on the right side and the right way.

On the BME280, the side of the board with the sensor IC (the tiny metal can) should be up.  On the MPU6050, the side with all the components should be up.

Solder one pin then check to make sure the pin header is at right angles to the board.  If not, reheat the pin and straighten.  Finish soldering the rest of the pins.

The sensors are now ready to test.

## Testing the Sensors

Instead of plugging the Raspberry Pi Pico microcontroller into the breadboard, we are going to flip the Pico upside down and connect six pins to the breadboard using female to male jumper wires.  The bottom of the Pico has labels on each of the pins.

Here is a map of the Pico pins as viewed from the top: https://pico.pinout.xyz

Start by connecting six pins on the Pico to the solder less bread board.  Use the male to female pins which will plug into the bottom of the Pico:

* Connect the pico pin GP4 (pin 6) to the breadboard. Call this SDA
* Connect the pico pin GP5 (pin 7) to the breadboard. Call this SCL
* Connect the pico pin 3V3 (pin 36) to the breadboard. Call this 3V3
* Connect the pico pin GND (pin 38) to the breadboard. Call this GND
* Connect the pico pin GP13 (pin 17) to the breadboard.  Call this GP13

Here is how this should look.

![IMG_0252](https://user-images.githubusercontent.com/25288070/229009953-ba99325c-bdc5-440a-b2e2-3d9421fd8ec6.jpeg)

Now take a 4.7k resistor and plug one side into GND and the other into SDA.
Take the other 4.7k resistor and plug one side into GND and the other into SCL.

Now plug in a jumper wire on the breadboard between 3V3 and GP13

This is how it should look:

Now connect the micro USB cable into the Pico board.  

Open the Arduino IDE and select the port and run the Serial Monitor.  Make sure the baud rate is set to 115200

Open the Arduino Serial Monitor and type a ? then return and you should get this: OK BME 0 0 0 0 MPU 0 0 0 0

Unplug the Pico USB cable to your computer.

Now wire up the BME280 sensor by wiring the labeled pin on the sensor to the breadboard:

* A jump wire from VIN to 3V3
* A jump wire from GND to GND
* A jump wire from SCL to SCL
* A jump wire from SDA to SDA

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








