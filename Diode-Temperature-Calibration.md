This page describes how to calibrate the Diode temperature sensor on the CubeSatSim Main board.

### Materials:

You will need:
* CubeSatSim v2 Main board (or a v1.3.2 STEM Payload board) either inside the CubeSatSim frame or just the board.
* micro USB cable to connect Raspberry Pi Pico microcontroller on the Main board to your computer.
* Computer with Arduino IDE installed so you can use the Serial Monitor.  Other software to access the USB serial port will also work fine.
* Somewhere which is either hotter or colder than room temperature so you can do the calibration at two different temperatures. For example, a refrigerator or freezer for a colder temperature, or outdoors for a hotter or colder than room temperature.

### Steps

Plug the micro USB cable into your computer and into the Raspberry Pi Pico microcontroller on the Main board. 

TBD

If your CubeSatSim is in the frame, you might need to remove a solar panel on the -Y side:

TBD

Your CubeSatSim can be powered or up or down - it doesn't matter.

Run the Arduino IDE on your computer.  If you haven't used it before, you will need to select a Board - Uno will work fine if you haven't installed the Pico board as described in: [Adding New Sensors ](Adding-New-Sensors)

TBD

You will also need to select the Port:

TBD

Now, you should be able to run the Serial Monitor

TBD

If your Pico is programmed, you will get a row of telemetry each second as the sensors are read and displayed:

TBD

Note the temperature from the BME280 sensor, and the Diode Temperature:

TBD

If these are significantly different ( more than 5 degrees C difference), then you need to calibrate.  You will need to do the calibration at two different temperatures for accuracy.  You can do it at room temperature, then again at a higher or lower temperature.  Or, for more accuracy, do it at a lower than room temperature then again at a higher than room temperature.  For instance, you could use outside as a higher or lower temperature. You could also use a refrigerator or freezer as a lower temperature.  You can either have the USB cable plugged in while the board or CubeSatSim is at the temperature, or you can move the board from the temperature and quickly plug in the USB cable and do the calibration before the temperature changes too much.

### Calibration Procedure

When the CubeSatSim or Main board is at the desired temperature (this can take a few minutes for it to stabilize), in the Arduino IDE Serial Monitor, type the letter S then click Send to transmit this character over the USB serial port to the Pico:

TBD

You now should see the BME temperature and the Diode temperature approximately the same.

Repeat this process at another temperature. IMPORTANT: the Pico needs to stay powered between the two calibration temperatures.

When your CubeSatSim goes back to room temperature, the diode temperature should approximately read correctly (within a few degrees C).

This calibration is always done in pairs - two data points so simple linear interpolation can be done with the software to find temperatures in between.  Any calibration replaces a previous calibration.  The calibration data is stored in the flash memory of the Pico, so it will be present unless the Pico is reprogrammed or replaced.

