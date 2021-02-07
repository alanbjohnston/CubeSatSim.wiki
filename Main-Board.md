To assemble the boards, you will need these tools:

- Soldering iron and solder 
- Hot glue gun (helpful)
- Small Philips screwdriver
- Needle nose pliers
- side cutters
- Wire strippers or a blade

# Main Board Instructions

The PCB has components on both sides. This is the top of the PCB, with the AMSAT logo.

![Step 1](https://countingfromzero.net/amsat/vb7/2.JPG)

This is the bottom of the PCB.

![Step 2](https://countingfromzero.net/amsat/vb7/1.JPG)

The silkscreen markings indicating which side to mount the parts.    The exception is the three LEDs which are marked on the top side but should be mounted on the bottom side.

Before any components are soldered onto the board, the Surface Mount Device (SMD) components for the Band Pass Filter (BPF) must be soldered, if they aren't already soldered on. Here is a closeup of the SMD components after they have been mounted:

![Bandpass SMD](https://countingfromzero.net/amsat/vb7/3.JPG)

If you don't have the ability to do SMD soldering, you can instead use an external Band Pass Filter with SMA connectors.  You will need to use a wire to bypass the SMD components:

![External BPF](http://countingfromzero.net/amsat/vb5/external_bpf.JPG)

The instructions for the tape measure monopole or dipole are in the [Board-Stack](Board-Stack) instructions.

Here's the board with the SMD components soldered in:

![Step 3](https://countingfromzero.net/amsat/vb7/5.JPG)

The first step is the solder the resistors R4, R6, and R8 onto the top of the PCB, as shown here.

![Step 4](https://countingfromzero.net/amsat/vb7/4a.JPG)

Note that if SMD resistor R11 is installed, R8 should not be installed.  Here is R11 installed on the board:

![R11 SMD Installed](https://countingfromzero.net/amsat/vb7/5a.JPG)

Here is the board after the three resistors are installed:

![Step 4](https://countingfromzero.net/amsat/vb7/4.JPG)

Note that R5 and R7 should be left unconnected.  Next, the micro USB connector, RBF switch, pushbutton switch, and three LEDs and R1, R2, and R3 should be soldered on the bottom of the PCB.  

![Step 4](https://countingfromzero.net/amsat/vb7/5b.JPG)

The micro USB board is first soldered to the 1x5 pin header that came with the board.  One way to easily solder this straight is to use the STEM Payload board along with a 1x6 pin header from one of the INA219 boards as shown here, allowing the 1x5 pin header to be soldered:

![Step 6](http://countingfromzero.net/amsat/vb7/6.JPG)

Next, trim the excess length of the 1x5 pin headers

Then, solder the RBF switch (3.5mm audio jack), push button switch, micro USB header, the three LEDs, and resistors R1, R2, and R3.  If you are using clear lens LEDs, be careful not to mix up the colors!  The longer leg on the LED is usually the '+' and should be away from the edge of the PCB:

![Step 8](https://countingfromzero.net/amsat/vb7/8.JPG)

Next, solder the stacking GPIO header.  The female side of the connector should be on the bottom of the PCB.  The pins are soldered on the top PCB:

![Step 9](https://countingfromzero.net/amsat/vb7/9.JPG)

We can now start doing some intermediate tests on the board.

### Red LED Test

For this test, you will need the micro USB charging cable plugged into a computer or a power outlet.  When the charging cable is plugged into the board, the red LED will illuminate.

If it doesn't illuminate, check the red LED circuit, micro USB connector, or your power cable.

![PCB](http://countingfromzero.net/amsat/vb7/red_led.JPG)

### Pi Blink Test

For the rest of these tests, you will need your Raspberry Pi Zero W, the micro SD card with the CubeSatSim software installed, and the micro USB power cable, as shown here:

![Step 9](https://countingfromzero.net/amsat/vb7/7.JPG)

If your Pi Zero W does not have the 2x20 pin header installed, you will need to carefully solder it in.

With the Pi plugged into the board and powered directly via the Pi USB port, the Pi will turn on and the tiny green LED on the Pi will be on or blinking. Note that the LED is on the top of the Pi Zero W board, but you can see it through the lower left mounting hole, as shown here:

![Step 9](https://countingfromzero.net/amsat/vb7/blink.JPG)

If you don't see this, make sure you have your micro SD card with the CubeSatSim software installed and the micro USB cable providing power.

### Green LED Test 

With the Pi plugged into the main board and powered directly on the micro USB port, after booting, the CubeSatSim software will run and turn on the green LED.  

![PCB](http://countingfromzero.net/amsat/vb7/green_led.JPG)

IMPORTANT NOTE: If your CubeSatSim is built beyond this step, DO NOT plug the USB power directly into the Pi - this could damage it. Instead, plug the USB power cord into the Main board or run on battery.

If the LED doesn't illuminate, it might mean there is a problem with the LED circuit or that the software isn't running.

### Blue LED Test

With the Pi plugged into the main board and powered directly on the micro USB port, after booting, the CubeSatSim software will run. When the CubeSatSim is transmitting, the blue LED will be illuminated, occasionally blinking.  This indicates that the CubeSatSim is transmitting. 

![PCB](http://countingfromzero.net/amsat/vb7/blue_led.JPG)

IMPORTANT NOTE: If your CubeSatSim is built beyond this stage, DO NOT plug the USB power directly into the Pi - this could damage it. Instead, to do this test just use battery power or the USB power cable plugged into the Main board.

If the blue LED doesn’t illuminate, it might mean there is a problem with the blue LED install or the software.  If it only illuminates once, it might mean that the Band Pass Filter is not detected by the presence of resistor R8 or R11 - check this resistor.

### Transmit Test 

If the blue LED is illuminated, you can tune your radio or SDR to 434.9 MHz to see if you see and hear an FM signal. If you have your FoxTelem ground station working, you can try to decode frames in FSK mode. 

If your blue LED is illuminated but you don't see a signal, check your antenna on your radio or SDR, and the gain and frequency on your SDR or radio. Or there may be a problem with the rpitx transmit software.

### Push Button Test 

With the Pi plugged into the main board and powered directly on the micro USB port, after booting, the cubesatsim software will run.  When the push button is pressed and held, the green LED should blink.  When pressed and immediately released, the Pi should reboot.  When pressed and held until the green LED flashes slowly, the Pi should shutdown (the tiny green LED on the Pi will flash then go out).  After the Pi is shutdown, you can safely disconnect the micro USB power cable and unplug the Pi from the board to continue the build.

If the green LED doesn’t blink, there might be a problem with the push button install or with the pi-power-button software.

### Continuing the Build

If all your test results are "nominal" (expected results), you can continue your build after shutting down the Pi (by holding the push button until the green LED flashes slowly then releasing) and unplugging the Pi from the board.

Next, solder the 1x6 pin headers on four of the purple INA219 boards, using the same approach as for the micro USB board:

![Step 10](http://countingfromzero.net/amsat/vb7/10.JPG)

Trim the excess pin header leads.  Then, set the I2C addresses to all four combinations of solder bridges on the A0 and A1 bridge pads.  This will give four I2C addresses: 0x40 (no bridges), 0x41 (A0 bridged only), 0x44 (A1 bridged only), and 0x45 (A0 and A1 bridged) as shown:

![Step 11](https://countingfromzero.net/amsat/vb7/11.JPG)

The four INA219 boards should be soldered onto the bottom of the PCB - the correct address for each one is labeled on the PCB:

![Step 12](https://countingfromzero.net/amsat/vb7/12.JPG)

This completes the bottom of the PCB.  The top of the PCB will look like this:

![Step 13](https://countingfromzero.net/amsat/vb7/13.JPG)

Next, solder the 7 1N517 diodes D1, D3, D4, D5, D9, D12, and D13.  Pay attention to the polarity of the diodes, and particularly the placement of D5, D12, and D13 so they do not get in the way of the -Y INA219 board.  DO NOT install a diode in D2. With all 7 diodes soldered in, the board looks like:

![Step 15](https://countingfromzero.net/amsat/vb7/15.JPG)

Here is a closeup showing the correct polarity:

![Step 15](https://countingfromzero.net/amsat/vb7/15a.JPG)
![Step 15](https://countingfromzero.net/amsat/vb7/15b.JPG)
![Step 15](https://countingfromzero.net/amsat/vb7/15c.JPG)

Next, solder the 8 JST 2.0 connectors, and the zener diode D2 (do not confuse it with the 1N4148 diode for the STEM Payload Board), as shown:

![Step 16](https://countingfromzero.net/amsat/vb7/16.JPG)

Then, prepare four more INA219s, setting the four possible addresses as before.  Solder them in, paying attention to the labels on the PCB:

![Step 17](https://countingfromzero.net/amsat/vb7/17.JPG)

Next, you should build your Battery Board.

## Battery Board Instructions

The Battery Board stacks on top of the main board. Two stacking headers are used to give sufficient spacing for the batteries.

Before using any of your JST connectors, make sure they have the correct polarity. There is no standard in the industry for red and black, unfortunately, and some suppliers will supply different polarities in different orders.  Verify your polarity against this image, and swap if they are reversed:

![JST Polarity](http://countingfromzero.net/amsat/jst_polarity.jpg)

Either AAA or AA batteries can be used.  I'd recommend AAA batteries for demonstrations.  The CubeSatSim will discharge in about an hour, and recharge in about the same time.  When doing demos, you can see changes in battery voltage over a minute or two.  I would recommend AA batteries if very long demos are planned, such as continuous ones at events. The CubeSatSim will take over 3 hours to discharge and about the same time to recharge.

Here are the parts to make the Battery board:

![JST Polarity](http://countingfromzero.net/amsat/vb7/b1.JPG)

First make up the micro JST cable (4"-6" long) and mount the battery holder:

![JST Polarity](http://countingfromzero.net/amsat/vb7/b2.JPG)

Then solder the stacking GPIO header.  Note that there is no connection on the GPIO header pins on this board.  If you just solder two pins on either side, that will anchor it in place.  Soldering all 40 pins doesn't do anything useful.

Here is a completed Battery board with AA batteries:

![Battery Board](https://countingfromzero.net/amsat/vb7/b3.JPG)

It is a good idea to test your battery polarity using a voltmeter.  Use the + and - test points on the board, being very careful not to short them together:

![JST Polarity](http://countingfromzero.net/amsat/vb7/b4.JPG)

If you read a positive voltage in the range 3V - 4.5V, your Battery board is "nominal" and ready to be used.

### 5V Bus Voltage Sensor Test

You can now test the INA219 sensors.  You will need to type commands into the command line on your Pi.  If you have an HDMI monitor connected via a mini-HDMI to HDMI adapter, and a keyboard connected via a micro USB to USB adapter (OTG cable), you can type the commands on the keyboard.  If your Pi is on your WiFi network, you can SSH into the Pi and login.  If you have a Pi Zero, you can SSH via the USB cable.

Plug the Pi into the main board and connect power to the micro USB port. After booting, the CubeSatSim software will run.  If you have installed the 5V Bus I/V Sensor, you can test it after logging in and opening a terminal window and typing:

`CubeSatSim/telem`

You should see a voltage close to 5V for the Bus as shown above.  The current will read zero since you are powering the Pi directly, not through the Main Board. 

If you don’t get a voltage, there might be a problem with the 5V Bus I/V Sensor such as the wrong address setting.  If you get any errors displayed, there might be a problem with the I2C bus.  Check the resistors R4 and R6.  Also, check the addresses of your INA219 boards.  The 5V board is on the bottom of the PCB on the top right side, which should have the address 0x45.

### Battery Voltage Sensor Test

If your Battery Board is built, you can test the Battery I/V sensor.  In the terminal window type:

`sudo systemctl disable cubesatsim`

This will stop the CubeSatSim software so that the Pi will not be automatically shutdown if your battery voltage is low.  Next, shut down the Pi by typing:

`sudo shutdown now`

Once the Pi is shutdown, plug the battery connector into the Main board and press the pushbutton to start it up.  

![PCB](http://countingfromzero.net/amsat/vb7/17b.JPG)

The green and blue LEDs will not illuminate since the CubeSat software isn't running. You will have to log back into the Pi again.  Open a terminal window in the Pi and type:

`CubeSatSim/telem`

and you should see a non-zero voltage for each I/V Sensor that is installed and a voltage for the Battery between 3V and 4.5V. For example, this shows all six I/V Sensors installed and a battery plugged in.

![PCB](http://countingfromzero.net/amsat/testing/telem%20test4.PNG)

The current will read zero since you are powering the Pi directly, not through the Main Board. When you are done testing, restart the CubeSatSim software by typing:

`sudo systemctl enable cubesatsim`

The software will start the next time the Pi turns on.

If you don’t get a voltage, there might be a problem with the Battery I/V Sensor which is on the bottom of the board on the top left with address 0x44. Or, there might be a problem with your Battery Board such as an incorrect wiring or polarity, or a battery cell popped out or reversed.

### Solar Panel Voltage Sensor Test

To test the solar panels, you need to have at least one solar panel and cable soldered up.  Here's what you need: 

![Step 17](https://countingfromzero.net/amsat/vb7/solar_test_parts.JPG)

With the Pi plugged into the main board and powered directly on the micro USB port, after booting, the CubeSatSim software will run.  If you have built your Battery Board, have it connected.. 

![Step 17](https://countingfromzero.net/amsat/vb7/17a.JPG)

Open a terminal window in the Pi and type:

`CubeSatSim/telem`

and you should see a non-zero voltage for each I/V Sensor that is installed.  If you have a Solar Panel plugged into an I/V sensor and it is illuminated, you should see a voltage greater than 2V.  For example, this shows only the +X I/V Sensor installed and a Solar Panel plugged into it:

![PCB](http://countingfromzero.net/amsat/testing/telem%20test2.PNG)

And this time with stronger illumination:

![PCB](http://countingfromzero.net/amsat/testing/telem%20test3.PNG)

If you see an error displayed, the I2C configuration on the Pi might be incorrect. If you don’t get a voltage, there might be a problem with the I/V Sensor such as the wrong address setting.

If you have your Ground Station running, you can restart your CubeSatSim by pressing and releasing the pushbutton. When you start the DUV telemetry decoding in FoxTelem, you can see the individual solar panel voltages in the Health tab.

## Continuing Build - Battery charging circuit

Cut 4 individual pin headers and two 1x2 pin headers, and insert in the board (do not solder yet) for the 5V boost converter board and NiMH charger board as shown:

![Step 18](https://countingfromzero.net/amsat/vb7/18.JPG)

Then, place the 5V boost converter board and NiMH charger board on the pins:

![Step 19](https://countingfromzero.net/amsat/vb7/19.JPG)

Solder the top of the pins:

![Step 20](https://countingfromzero.net/amsat/vb7/20.JPG)

Then solder the bottom of the pins.  Solder in the PTC resettable fuse F1:

![Step 20](https://countingfromzero.net/amsat/vb7/21.JPG)

The bottom of the PCB should look like this:

![Step 21](https://countingfromzero.net/amsat/vb7/21.JPG)

And the top should look like this:

![Step 22](https://countingfromzero.net/amsat/vb7/22.JPG)

The main PCB is now complete!

For these tests, use an arrangement known as a "flat sat" where the various CubeSat boards are connected side by side instead of stacked so you can get access to everything.

### Running Test

When you unplug the RBF pin, you will see a small red LED on the 5V Boost Converter and Regulator board and the Pi will turn on (the small green LED on the Pi will blink).  The green LED will turn on and the blue LED will occasionally blink if the CubeSatSim software is running.  If you illuminate a Solar Panel, the red LED will illuminate.

![PCB](http://countingfromzero.net/amsat/testing/step3_runninga.JPG)

If you have the FoxTelem Ground Station running, you can verify the Battery Voltage and Current, and the PSU Voltage and Current in the CubeSatSim FSK Health Tab.

If the CubeSatSim doesn’t power up, make sure your battery is plugged in correctly and is at least 3.2 V (the CubeSatSim will not turn on if no battery is connected). Make sure nothing is getting hot or overheated including the Pi.

### Charging Test

When you plug in the micro USB cable connected to an outlet, the red LED will illuminate and a small red LED will illuminate on the Battery Charging Board.

![PCB](http://countingfromzero.net/amsat/testing/step3_charginga.JPG)

In FoxTelem, the Battery Voltage will jump up and the Battery current will be negative, indicating the current is flowing into the battery to charge it.  If the battery is discharged, this could be around 300 mA, or less than 100 mA for a fully charged battery.

If you don’t get charging or the charging LED doesn’t illuminate, there might be a problem with the Charging Board or your USB charging cable or outlet. If the RBF pin is not inserted, charging will always happen, even if the battery is fully charged. Only if the RBF pin is inserted and the battery is fully charged will charging stop.

## Solar Panel Current Sensor Test

In FoxTelem or using telem command line, verify that each Solar Panel (+X, -X, etc) generates current under sunlight or halogen illumination.

If no current flows, make sure the Solar Panel is getting good illumination from the sun or halogen lamp.  Only the most powerful LED lamp (greater than 9W) will generate a current.  Getting a voltage from each panel does not guarantee that current will flow. 

## STEM Payload Communication Test

With the STEM Payload programs with the PayloadOK sketch, the Pi will communicate with the STM32 at startup. If communication is successful, a flag is sent over the telemetry so that FoxTelem in FSK mode will show under Experiments that STEM Payload is OK.

If you don’t see OK, verify that FoxTelem is decoding live packets. Make sure the STEM Payload board is plugged in and the power LED illuminated. Make sure the PayloadOK sketch is programmed.

### RBF Switch Test

Verify that when shutdown, removing the RBF pin makes the CubeSatSim turn on.  Also when shutdown, verify that pressing the push button does not start the CubeSatSim when the RBF pin is in.

If removing the RBF pin does not start the CubeSatSim, make sure the battery is connected and not fully discharged. Make sure the Pi is plugged in and has a programmed micro SD card. If the RBF inserted does not prevent the CubeSatSim from starting, check the installation of the RBF switch.

## Results

If your CubeSatSim has passed all these tests, congratulations, the status of your CubeSatSim is “nominal” :-)

Note: For a spacecraft, “nominal” means fully functioning with no anomalies or problems.

Next, build the [STEM Payload Board](Arduino-Payload).

Then you are ready to put the [Board Stack](Board-Stack) together.










