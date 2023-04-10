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

![image](https://user-images.githubusercontent.com/25288070/230796514-3b522ae4-f0cd-49a6-aa44-3f99d2000309.png)

The sensors are now ready to test.

## Testing the Sensors

We are going to test the sensors with the programmed Raspberry Pi Pico Board.  If it is programmed, when you power it up, after about twenty seconds, the green LED on the Pico should flash a Morse Code message.  If your Pico hasn't been programmed yet, follow theses instructions first [V2 Software](V2-Software).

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

Now plug in a jumper wire on the breadboard between 3V3 and GP13

![IMG_0248](https://user-images.githubusercontent.com/25288070/229010201-fdecb984-59bc-48a5-a46a-bc0d052cf298.jpeg)

Now connect the micro USB cable to the Pico board and plug it into your computer running the Arduino IDE.  The Serial Monitor will show this:

    Reading mode
    CubeSatSim Pico v0.40 starting...
 
    Pico W detected!
    Pi 3.3V: 1
    Pi Zero present, so running Payload OK code instead of CubeSatSim code.Starting payload!

    Could not find a valid BME280 sensor, check wiring!
    Could not find a valid MPU6050 sensor, check wiring!
    No payload sensors detected

    OK BME280 0.0 0.0 0.0 0.0 XS -10.14 0

You are now ready to test the sensors.

Unplug the Pico USB cable to your computer.

Now take a 4.7k resistor and plug one side into GND and the other into SDA.
Take the other 4.7k resistor and plug one side into GND and the other into SCL.

Now wire up the BME280 sensor by plugging it into the breadboard and wiring the labeled pin on the sensor to the breadboard:

* A jump wire from VIN to 3V3
* A jump wire from GND to GND
* A jump wire from SCL to SCL
* A jump wire from SDA to SDA

This is how it should look:

![IMG_0243](https://user-images.githubusercontent.com/25288070/229011066-bdcb46cf-bf1f-451f-877f-123d566bd263.jpeg)

Plug the Pico USB cable to your computer.  Close the Serial Monitor in the Arduino IDE then reopen it.  Here is what you should see:

    Reading mode

    CubeSatSim Pico v0.40 starting...
 
    Pico W detected!
    Pi 3.3V: 1
    Pi Zero present, so running Payload OK code instead of CubeSatSim code.Starting payload!
    Could not find a valid MPU6050 sensor, check wiring!

    OK BME280 26.20 1009.15 34.17 16.58 XS 2.71 0

Here is a snippet of code from the CubeSatSim software that should help you figure out what the numbers after `OK BME` represent:

    if (bmePresent) 

   	sprintf(str, "%.1f %.2f %.1f %.2f ", 

	  bme.readTemperature(), bme.readPressure() / 100.0, bme.readAltitude(SEALEVELPRESSURE_HPA), bme.readHumidity());

Now type a ? in the send box at the top of the Serial Monitor, then return and you should see non zero data after BME such as:

    OK BME280 26.32 1009.17 34.03 16.68 XS -3.00 0

Unplug the Pico USB cable to your computer.

Now wire up the MPU6050 sensor by wiring:

* A jump wire from VCC on the MPU6050 to VIN on the BME280
* A jump wire from GND on the MPU6050 to GND on the BME280
* A jump wire from SCL on the MPU6050 to SCL on the BME280
* A jump wire from SDA on the MPU6050 to SDA on the BME280

Here's how it should look:

![IMG_0241](https://user-images.githubusercontent.com/25288070/229011421-bf82c078-07cd-4898-8180-f5db8c17ae44.jpeg)

Here is a closeup of the BME and MPU wiring:

![IMG_0239](https://user-images.githubusercontent.com/25288070/229011432-05889bb5-179c-4600-b42f-dc8841c8c6d0.jpeg)

Plug the Pico USB cable to your computer.  Close the Serial Monitor in the Arduino IDE then reopen it.  You should see:

    Reading mode`

    CubeSatSim Pico v0.40 starting...`
 
 
    Pico W detected!
    Pi 3.3V: 1
    Pi Zero present, so running Payload OK code instead of CubeSatSim code.Starting payload!
    Calculating gyro offsets and storing in EEPROM
 
    ========================================
    calculate gyro offsets

    DO NOT MOVE A MPU6050...

    Done!!!

    X : -3.38
    Y : 1.47
    Z : 3.07

    Program will start after 3 seconds
    ========================================ERROR! EEPROM commit failed

    A07
    0.00
    0.00
    0.00

    OK BME280 26.82 1009.22 33.60 17.22 MPU6050 0.00 -0.13 0.15 -0.11 0.05 1.57 XS -0.14 0

Now type a ? then return and you should see non more zero data after BME and MPU:

    OK BME280 26.74 1009.27 33.22 17.21 MPU6050 -0.09 -0.14 -0.19 -0.10 0.05 1.58 XS -1.57 0

Here is a snippet of code from the CubeSatSim software that should help you figure out what the numbers after `MPU6050` represent:

      if (mpuPresent) 

      sprintf(str, "MPU6050 %.1f %.1f %.1f %.1f %.1f %.1f ",

        mpu6050.getGyroX(), mpu6050.getGyroY(), mpu6050.getGyroZ(), mpu6050.getAccX(), mpu6050.getAccY(), mpu6050.getAccZ()); `

where `GyroX `represents the rotational velocity of the X axis gyro, and `AccX` represents the acceleration (g-force) of the X axis accelerometer.

You can verify the BME data changes by breathing on the purple BME280 sensor then immediately typing a ? then return.  You should see an increase in temperature and humidity.

You can verify the MPU data changes by tilting the solder less breadboard on its side then typing a ? then return.  You should see the acceleration data change

## Installation in the Pico Board

Once the sensors are soldered and tested, you are ready to plug them into the Pico board in the [V2 Pico Testing](V2-Pico-Testing#testing-the-pico-board-with-sensors) step.

Make sure the Pico board is powered down. The MPU sensor goes in the upper right side of the Pico board, while the BME sensor goes in the lower side.

Once you plug in the sensors, power up the Pico board.  Connect the Pico micro USB to your computer and run the Arduino Serial Monitor.

Type a ? then return and you should see the same OK and payload data.

If a Ground Station is available, you can verify the sensor data in packets received in FoxTelem.

The Sensors are now ready to be installed in the Pico Board and tested in the next step [V2 Pico Testing](V2-Pico-Testing)








