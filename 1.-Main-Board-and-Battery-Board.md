# CubeSatSim Main Board and Battery Board Assembly and Testing

In these steps, you will build and test your main board and battery board:

![Assembly complete and tested](https://countingfromzero.net/amsat/v1/assembly_complete.jpg)

To do this, you will need the parts in the BOM https://cubesatsim.org/bom and these tools:

- Safety glasses (to protect eyes while soldering or trimming leads) 
- Soldering iron and solder (I use lead-free solder, but leaded solder is easier to work with)
- Hot glue gun (for securing wires to solar panels)
- Small Philips screwdriver
- Small flathead screwdriver
- Needle nose pliers (to bend leads and hold parts)
- Side cutters (to trim leads)
- Wire strippers or a blade (to remove insulation from wires)
- Heat gun or hairdryer (to secure heat shrink tubing over connector wires)

Other tools that are helpful:
- Multimeter (to read battery voltage)
- USB power meter (to monitor the power draw of your Pi or the charging circuit)
- Blue mounting putty (to hold components in place while soldering)

# Main Board Instructions

The PCB has components on both sides. This is the top of the PCB, with the AMSAT logo.

![PCB Top](https://countingfromzero.net/amsat/v1/1.jpg)

This is the bottom of the PCB.

![PCB Bottom](https://countingfromzero.net/amsat/vb7/1.JPG)

The silkscreen outline markings indicating which side to mount the parts.  

Before any components are soldered onto the board, the Surface Mount Device (SMD) components for the Band-Pass Filter (BPF) must be installed, if they aren't already soldered on.  The purpose of the BPF is to filter out all the undesirable radio frequency (RF) emissions besides the ones at 434.9 MHz UHF (i.e, harmonics, sub-harmonics, and spurs). Here is a closeup of the SMD components after they have been mounted:

![Bandpass SMD](https://countingfromzero.net/amsat/v1/2.jpg)

If you don't have the ability to do SMD soldering, you can instead use an external Band-Pass Filter with SMA connectors. For example, this BPF works quite well https://www.amazon.com/gp/product/B07R8Y1PM4/

The instructions for the tape measure monopole or dipole are in the [Board-Stack](Board-Stack) instructions.

Here's the schematic for the Main board for reference:

![Main Board Schematic](https://countingfromzero.net/amsat/v1/schematic_main.png)
https://github.com/alanbjohnston/CubeSatSim/blob/master/hardware/v1.0/cubesatsim-main-1.0_schematic.pdf

First, we will start soldering the components on the bottom of the PCB.  The printed outlines on the board indicate that a part should be installed on that side, with the pins soldered on the other side. For components with multiple pins, solder just one pin first, then flip the board over and verify that it is flush with the board and straight.  It is a lot easier to fix this with only one pin soldered than with multiple pins.  It is also one last check to make sure you are mounting it on the right side.  For some parts, such as resistors or diodes, mounting on the wrong side won't matter.  For others, such as LEDs and switches and connectors, mounting on the wrong side will make it more difficult to mount the solar panels.  But other parts, such as a the stacking GPIO headers or the INA219 boards, must be mounted on the correct side, so double check carefully.

This photo shows the initial set of parts to be mounted on the bottom of the PCB and the bottom PCB view:

![micro USB board pin header](http://countingfromzero.net/amsat/v1/3.jpg)

Start with the push button switch S1. This momentary push button switch is used to power up the CubeSatSim when it is off, or to change modes or shutdown when it is running. Note that to allow the button to be pressed when mounted in the frame with solar panels, the switch hangs over the edge.  An extra mounting clip doesn't touch the board and can be removed, as shown here:

![push button switch - top view](http://countingfromzero.net/amsat/v1/4.jpg)

Next, is the micro USB breakout board, which provides 5V DC to charge the batteries. The breakout board is mounted on a 1x5 pin header that came with the board. You first solder the micro USB board to the 1x5 pin header.  Then on the other side of the PCB, the pin header is soldered to the board.  Using blue mounting putty,  you can hold the board in place, and solder it as shown here:

![micro USB board mounting](http://countingfromzero.net/amsat/v1/5.jpg)

Another way to easily solder this straight is to use the STEM Payload board along with a 1x6 pin header from one of the INA219 boards as shown here, allowing the 1x5 pin header to be soldered to the breakout board:

![micro USB board pin header](http://countingfromzero.net/amsat/vb7/6.JPG)

Next, trim the excess length of the 1x5 pin headers with the side cutters. Be sure to wear your safety glasses and watch out for the flying off-cuts.  However, you can leave them without any problems.  The same is true for the purple INA219 boards later on.

Then, solder X1 the 3.5mm audio jack, which has a contact switch (you can see the contacts with the springs if you look through the clear cover) for our Remove Before Flight (RBF) switch.  This switch disconnects 5V power from the Pi forcing the CubeSatSim into a powered down mode for transporting or storage, or, on a real CubeSat, prior to launch.

![three components - bottom view](http://countingfromzero.net/amsat/v1/6.jpg)

Here's how it looks on the top of the PCB with the three components mounted:

![three components - top view](http://countingfromzero.net/amsat/v1/7.jpg)

Next we will solder the resistors R11, R12, and R13, and the three LEDs LED1, LED2, and LED3.  If you are using clear lens LEDs, be careful not to mix up the colors! If you are not sure, test them with 3.3V and resistor R1 to see what color it is. The longer leg on the LED is the '+' and should be away from the edge of the PCB.  To save space on the PCB, all resistors and diodes are mounted vertically, so you have to bend over one of the leads to get a U-shape, allowing it to be inserted into the two closely-spaced holes.  This photo shows the green Power LED1 and 1k Ohm resistor R11 which are about to be inserted between the RBF switch and the micro USB board.  Note the longer plus lead of the LED is on the left here:

![LED and resistor](https://countingfromzero.net/amsat/v1/8.jpg)

Here's how the resistor looks when it is installed:

![resistor vertical mount](https://countingfromzero.net/amsat/v1/9.jpg)

Here is the resistor and LED installed:

![LED and resistor installed](https://countingfromzero.net/amsat/v1/10.jpg)

After you have soldered the resistor and LED, trim the excess leads with your side cutters.

Next, install the red Charge LED2 and 220 Ohm resistor R13, then the blue Transmit LED3 and 100 Ohm resistor R12:

![All LEDs and resistors](https://countingfromzero.net/amsat/v1/11.jpg)

The final step is to install the stacking GPIO header J1.  We use the Raspberry Pi GPIO as our spacecraft bus, and it connects the Pi and the three boards together. We will insert the stacking GPIO header on the bottom of the PCB and solder the pins on the top of the PCB. 

**IMPORTANT: Do not trim the leads on this stacking header, since the long leads are needed to plug the next board on top!** It is also important that you don't get excess solder on the top of the GPIO pins or it might be hard to plug then next board in.    

Here's how the stacking GPIO header looks on the top of the PCB ready for soldering.  To make it easier solder, the PCB has enlarged pads making it easier to apply heat.  

![GPIO Install](https://countingfromzero.net/amsat/v1/12.jpg)

If you place your soldering iron on this pad touching the pin, you should be able to get heat to both the pin and pad to solder it.

![GPIO Install](https://countingfromzero.net/amsat/v1/13.jpg)

Solder only one pin on each diagonal corner of the connector, then double check that it is pressed down all the way and straight before going back and soldering the other pins.

![GPIO Install](https://countingfromzero.net/amsat/v1/14.jpg)

![GPIO Install](https://countingfromzero.net/amsat/v1/15a.jpeg)

Here's how it should look on the bottom of the PCB:

![GPIO Install](https://countingfromzero.net/amsat/v1/16.jpg)

![GPIO Install](https://countingfromzero.net/amsat/v1/17.jpg)

If it looks good, go ahead and solder the rest of the pins. Here's how it looks on the top of the PCB with one row soldered in:

![GPIO Install](https://countingfromzero.net/amsat/v1/18.jpg)

Here's how it looks on the top of the PCB after soldering, ready to stack the other boards on top:

![GPIO Install](https://countingfromzero.net/amsat/v1/19.jpg)

Here's how it looks on the bottom of the PCB, ready to plug the Pi Zero WH into the female connector:

![GPIO Install](https://countingfromzero.net/amsat/v1/20.jpg)

Next we install the 4.7k resistors R3 and R4. They are pull-up resistors on the second I2C bus (pronounced "I squared C bus" which stands for Inter-Integrated Circuit bus) on the Raspberry Pi. Two of these buses are used by the Pi to read the INA219 current and voltage sensor boards we will install in the next section.  

R3 and R4 are the first components we mount on the top of the PCB, so you will solder the leads on the bottom of the PCB:

![4.7k resistors install](https://countingfromzero.net/amsat/v1/21.jpg)

Like all the resistors on the board, they are installed vertically:

![4.7k resistors install](https://countingfromzero.net/amsat/v1/22.jpg)

Note that if your PCB had the SMD Band-Pass Filter components installed, there will be a 1k SMD resistor in R2 as shown here:

![4.7k resistors install](https://countingfromzero.net/amsat/v1/23.jpg)

If there is no resistor in R2, you should install a 1k resistor in R1 next to it.  This resistor is connected to GPIO input on the Raspberry Pi and is used to sense if there is a Band-Pass Filter installed.  If the filter isn't installed, the software will only transmit the CW callsign and will not send telemetry, as the signal might interfere with other stations.  R1 or R2 are used to indicate the usual UHF Band-Pass Filter.  If you installed a VHF Band-Pass Filter, you would install a resistor in R5 or R6.
  
We can now start doing some intermediate tests on the board.

### Charge LED Test

For this test, you will need the micro USB charging cable plugged into a computer or a power outlet to supply power.  When the charging cable is plugged into the Main board micro USB connector (**NOT plugged into the Pi micro USB!**), the red Charge LED will illuminate.

![Red LED Test](http://countingfromzero.net/amsat/v1/24.jpg)

If it doesn't illuminate, check the red LED LED3 polarity, resistor R13, micro USB connector, or your USB power cable.

### Pi Blink Test

For the rest of these tests, you will need your Raspberry Pi Zero W or Pi Zero, a micro SD card with the CubeSatSim software installed (see the [Software Install instructions](Software-Install)), and the micro USB power cable.

![Parts for Pi Testing](https://countingfromzero.net/amsat/v1/25.jpg)

If your Pi Zero W does not have the 2x20 pin header installed, you will need to carefully solder it in.  The pins should stick up on the side that has the ICs and the SD card holder.

Flip the Pi upside down and plug it into the bottom of the board so that it looks like this:

![Pi Blinking](https://countingfromzero.net/amsat/v1/26.jpg)


Plug your USB power cable directly via the Pi micro USB port (NOT the Main board micro USB connector like you did to illuminate the red LED). The Pi will turn on and the tiny green LED on the Pi will be on or blinking. Note that the LED is on the top of the Pi Zero W board, but you can see it through the lower left mounting hole, as shown in the photo above.

If you don't see this, make sure you have your micro SD card with the CubeSatSim software installed and the micro USB cable providing power to the Pi.

### Power LED Test 

With the Pi plugged into the main board and the power cable plugged into the Pi micro USB port, about 30 seconds after booting, the CubeSatSim software will run and turn on the green Power LED.  

![Green LED test](http://countingfromzero.net/amsat/v1/27.jpg)

If the LED doesn't illuminate, it might mean there is a problem with the green LED LED1 or resistor R11 or that the CubeSatSim software isn't running.

### Transmit LED Test

With the Pi plugged into the main board and the power cable plugged into the Pi micro USB port, after booting, the CubeSatSim software will run. When the CubeSatSim is transmitting, the blue Transmit LED will be illuminated, occasionally blinking.  This indicates that the CubeSatSim is transmitting. 

![Blue LED Test](http://countingfromzero.net/amsat/v1/28.jpg)

If the blue LED doesn’t illuminate, it might mean there is a problem with the blue LED LED2 or resistor R12 or the CubeSatSim software.  If it only illuminates once, it might mean that the Band-Pass Filter is not detected by the presence of resistor R8 or R11 - check this resistor.

### Transmit Test 

If the blue LED is illuminated or blinking on and off, you can tune your radio or SDR to 434.9 MHz to see and hear an FM signal.  You don't have an antenna yet, but a close by radio will pick it up. If you have your FoxTelem ground station working (the [Ground Station instructions are here](Ground-Station)), you can try to decode frames in FSK mode. 

If your blue Transmit LED is illuminated but you don't see a signal, check your antenna on your radio or SDR, and the gain and frequency on your SDR or radio. Or there may be a problem with the CubeSatSim software, in particular the rpitx library.

### Push Button Test 

With the Pi plugged into the main board and the power cable plugged into the Pi micro USB port, after booting, the CubeSatSim software will run.  
* When the push button is pressed and held, the green LED should blink rapidly in this sequence:  1 quick blink, 2 quick blinks, 3 quick blinks, 4 quick blinks, 3 slow blinks. Releasing the button after one of the quick blink sequences will put the CubeSatSim in that mode, and the green LED will stop blinking. For example, in this video, the push button is released after the 3 blinks, so the CubeSatSim is in Mode 3.  http://countingfromzero.net/amsat/v1/blink.MOV  The modes are: 1: APRS, 2: FSK, 3: BPSK, 4: SSTV.
* When pressed and immediately released, the Pi should reboot after about 30 seconds.  
* When pressed and held until the green LED starts to blink slowly (see above for the LED blink sequence), the green LED will then blink slowly three times, then the Pi will shutdown (the green Power and blue Transmit LEDs will go out, then the tiny green LED on the Pi will flash rapidly for about 10 seconds then go out).  You can release the button as soon as the LED starts blinking slowly.  This video shows the button shutting down the Pi: http://countingfromzero.net/amsat/v1/shutdown.MOV
After the Pi is shutdown (no LEDs are on or blinking), you can safely disconnect the micro USB power cable and unplug the Pi from the board to continue the build.
* When the Pi is off, pressing and releasing the push button will startup the Pi, as this video shows: http://countingfromzero.net/amsat/v1/power_up.MOV

If the green Power LED doesn’t blink, there might be a problem with the push button switch S1 or with the pi-power-button software.

### Continuing the Build

If all your test results are "nominal" (expected results), you can continue your build after shutting down the Pi as described in the Power Button Test (by holding the push button until the green LED blinks slowly then releasing) and unplugging the Pi from the board.

Next you will install four INA219 purple boards on the bottom of the PCB:

![INA219 boards](http://countingfromzero.net/amsat/v1/29.jpg)

These boards are current and voltage sensors that are on the Pi I2C bus so that the Pi can query them and read the values to include in the housekeeping telemetry decoded in FoxTelem.  On the bottom of the PCB, the sensors are on the battery, 5V bus, -X solar panel, and +Z solar panel.  Consider the one in the top left for the battery.  First insert the 1x6 pin header into the purple board with the longer side of the pins facing up as shown:

![INA219 boards](http://countingfromzero.net/amsat/v1/30.jpg)

Solder one of the pins with the pin header flush against the board and straight. 

![INA219 boards](http://countingfromzero.net/amsat/v1/31.jpg)

Check the straightness before soldering the rest of the pins.  Cut off the excess pin length from the top.

![INA219 boards](http://countingfromzero.net/amsat/v1/32.jpg)

Each sensor needs to have an I2C bus address set by the jumper pads A0 and A1.  For this sensor, the address 0x44 is set by having A0 with no jumper and A1 bridged with a small blob of solder (this is written on the PCB for your reference).  In this photo, you can see A1 has a solder bridge while A0 does not:

![INA219 boards](http://countingfromzero.net/amsat/v1/33.jpg)

The other three sensors have all the other permutations of jumpers on A0 and A1.  This will give four I2C addresses as follows: 
* 0x40 (no bridges)
* 0x41 (A0 bridged only)
* 0x44 (A1 bridged only)
* 0x45 (A0 and A1 bridged) as shown:

![INA219 boards](http://countingfromzero.net/amsat/v1/34.jpg)

The four sensors are arranged like this:

![INA219 boards](http://countingfromzero.net/amsat/v1/35.jpg)

The sensor set to 0x44 is first mounted on the top left using blue mounting putty to keep it level.

![INA219 boards](http://countingfromzero.net/amsat/v1/36.jpg)

Flip the board over and solder the pins on the top of the PCB.  When it is soldered, it should look like this on the bottom of the PCB:

![INA219 boards](http://countingfromzero.net/amsat/v1/37.jpg)

The other three sensors are then mounted:

![INA219 boards](http://countingfromzero.net/amsat/v1/38.jpg)

Giving this when they are done:

![INA219 boards](http://countingfromzero.net/amsat/v1/39.jpg)

This completes the bottom of the PCB. 

Next, we will mount the 7 1N5817 diodes D1, D2, D3, D4, D5, D6, and D7 on the top of the PCB:

![PCB Top](http://countingfromzero.net/amsat/v1/40.jpg)

Note that the diodes have a polarity indicated by a grey band on one side.  These diodes only allow current to flow from the solar panel to the battery or from the USB charger to the battery and block current from flowing in the other direction.  This image shows the diode schematic symbol, the PCB printing, and the marking on the 1N5817 diode. 

![Diode Polarity](http://countingfromzero.net/amsat/v1/diode_polarity.jpg)

Pay attention to the polarity of the diodes by referring to the photos below.  **DO NOT install a diode in D8 yet as it is a different type of diode!** With all 7 diodes soldered in, the board looks like:

![PCB with diodes](http://countingfromzero.net/amsat/v1/41.jpg)

Here are some closeups showing the correct polarity.  Note that D3 needs to be mounted upside down compared to the others or it might get in the way of the INA219 board next to it.

![PCB with diodes](http://countingfromzero.net/amsat/v1/42.jpg)
![PCB with diodes](http://countingfromzero.net/amsat/v1/43.jpg)

Next, solder the 8 JST 2.0 connectors (note: JP5 is optional and can be left off). Pay attention to the polarity as indicated by the notch in the outline that lines up with the slot in the connector. 

![PCB with JST Connectors](http://countingfromzero.net/amsat/v1/44.jpg)

Then, prepare four more INA219s, setting the four possible addresses as before.  Solder them in, paying attention to the jumper A0 and A1 labels on the PCB:

![PCB with rest of INA219s](http://countingfromzero.net/amsat/v1/45.jpg)
![PCB with rest of INA219s](http://countingfromzero.net/amsat/v1/46.jpg)
![PCB with rest of INA219s](http://countingfromzero.net/amsat/v1/47.jpg)

Next, you should build your Battery Board.

## Battery Board Instructions

The Battery Board stacks on top of the main board. 

Before using any of your JST connector wires, make sure they have the correct polarity. There is no standard in the industry for red and black, unfortunately, and some suppliers will supply different polarities in different orders.  Verify your polarity against this image, and swap if they are reversed:

![JST Polarity](http://countingfromzero.net/amsat/jst_polarity.jpg)

Either AAA or AA batteries can be used.    When doing public demos or events, I would recommend using AA batteries. The CubeSatSim will take over 3 hours to discharge and about the same time to recharge.  I'd recommend AAA batteries for classroom demonstrations or videos where you want to see changes in battery voltage right away.  The CubeSatSim will discharge in about an hour, and recharge in about the same time.

You will need the following parts to make the Battery board: Battery PCB, stacking GPIO header, 3 NiMH cells (either AA or AAA), battery holder (either AA or AAA), two JST 2.0 cables, a JST 2.0 connector, and a piece of heat shrink tube, foam mounting square, and two zip ties, as shown here:

![Battery Board parts](http://countingfromzero.net/amsat/v1/48.jpg)

The battery holder can be mounted with screws and nuts, or with a foam square as shown here:

![Battery Board parts](http://countingfromzero.net/amsat/v1/49.jpg)

Insert the battery holder on the top of the PCB, then solder the two battery terminals on the bottom of the PCB.  Next make up the micro JST cable (4"-6" long) by soldering the red to red and black to black of the JST 2.0 cables, and covering the connections with the cut in half heat shrink tubing, which you can shrink using the heat gun or hair dryer.  

![Battery Board parts](http://countingfromzero.net/amsat/v1/50.jpg)

The stacking GPIO header is inserted on the bottom of the PCB as shown here:

![Battery Board parts](http://countingfromzero.net/amsat/v1/51.jpg)

Solder the GPIO header. If you just solder two pins on either side (4 pins in total), that will anchor it in place.  Soldering all 40 pins doesn't do anything useful.

![Battery Board parts](http://countingfromzero.net/amsat/v1/52.jpg)

Next, insert a JST 2.0 connector onto the top of the PCB and solder. Pay attention to the polarity as indicated by the notch in the outline. 

![Battery Board parts](http://countingfromzero.net/amsat/v1/53.jpg)

Plug the JST cable into the JST connector on the board:

![Battery Board parts](http://countingfromzero.net/amsat/v1/54.jpg)

Finally, secure the batteries with two zip ties to ensure they can't pop out:

![Battery Board parts](http://countingfromzero.net/amsat/v1/55.jpg)

It is a good idea to test your battery polarity using a voltmeter.  Use the BAT+ (J1) and BAT- (J2) test points on the board, being very careful not to short them together:

![Testing the battery](http://countingfromzero.net/amsat/v1/56.jpg)

If you read a positive voltage in the range 3V - 4.5V, your Battery board is "nominal" and ready to be used.  If you get a negative voltage, check that the red and black test leads are plugged into the positive and common inputs on your meter, or that your batteries aren't inserted backwards.

### 5V Bus Voltage Sensor Test

You can now test the INA219 Current and Voltage (I/V) sensors.  Plug your Pi Zero into the Main board and connect the micro USB power cable to the Pi Micro USB connector to power it as shown here:

![Testing the battery](http://countingfromzero.net/amsat/v1/57.jpg)

To do this, you will need to type commands into the command line on your Pi.  If you have an HDMI monitor connected via a mini-HDMI to HDMI adapter, and a keyboard connected via a micro USB to USB adapter (OTG cable), you can type the commands on the keyboard. If your Pi is on your WiFi network, you can SSH into the Pi and login.  If you have a Pi Zero, you can SSH via the USB cable.  You will see this after you are logged in (the default Raspberry Pi username is `pi` and the default password is `raspberry` unless you changed yours:

![Pi SSH Login](http://countingfromzero.net/amsat/vb7/pi_ssh_login.JPG)

Type this command into the terminal window then hit Return:

`CubeSatSim/telem`

You should see a non-zero voltage for each I/V Sensor that is installed and a voltage close to 5V for the Bus as shown below.  The current will read zero since you are powering the Pi directly, not through the Main Board:

![5V Test](http://countingfromzero.net/amsat/vb7/pi_telem_5V.jpg)

If you don’t get a voltage, there might be a problem with the 5V Bus I/V Sensor such as the wrong address jumper setting on an INA219 board.  If you get any errors displayed, there might be a problem with the I2C bus.  Check the resistors R3 and R4.  Also, check the address jumpers A0 and A1 of your INA219 boards.  The 5V board is on the bottom of the PCB on the top right side, which should have the address 0x45 or both A0 and A1 bridged.

### Battery Voltage Sensor Test

If your Battery Board is built, you can test the Battery I/V sensor by carefully plugging the battery connector into the Main board connector JP10.  

![Testing the battery](http://countingfromzero.net/amsat/v1/58.jpg)

In the terminal window in the Pi, type:

`CubeSatSim/telem`

and you should see a non-zero voltage for each I/V Sensor that is installed and a voltage for the Battery between 3V and 4.5V. For example, this shows all six I/V Sensors installed and a battery plugged in.

![Telem Test](http://countingfromzero.net/amsat/testing/telem%20test4.PNG)

The current will read zero since you are powering the Pi directly, not through the Main Board. 

If you don’t get a voltage for your battery, there might be a problem with the Battery I/V Sensor which is on the bottom of the board on the top left with address 0x44, jumpers A1 bridged and A0 no jumper. Or, there might be a problem with your Battery Board such as an incorrect wiring or polarity, or a battery cell popped out or reversed.

### Solar Panel Voltage Sensor Test

To test the solar panels, you need to have at least one solar panel and cable soldered up.  You will need your Pi with the micro SD card with the CubeSatSim software, your Main board, a Solar Panel and JST cable (a JST 2.0 cable soldered red to red and black to back to a JST RCY cable).  The Battery board can be either plugged in or unplugged.

![Testing the battery](http://countingfromzero.net/amsat/v1/59.jpg)

With the Pi plugged into the Main board and the power cable plugged into the Pi micro USB port, after booting, the CubeSatSim software will run.  Plug the Solar Panel into the JST cable and plug the cable into the Main board into the +X Solar JST connector (left side of PCB) connector JP1.

Open a terminal window in the Pi and type:

`CubeSatSim/telem`

and you should see a non-zero voltage for each I/V Sensor that is installed.  If you have a Solar Panel plugged into an I/V sensor and it is illuminated, you should see a voltage greater than 2V.  For example, this shows only the +X I/V Sensor installed and a Solar Panel plugged into it:

![Solar Panel Test 1](http://countingfromzero.net/amsat/testing/telem%20test2.PNG)

If you don't see a voltage for the +X Solar Panel, check the wiring on your solar panel and make sure it is plugged into the +X Solar JST connector.

And this time with the solar panel under stronger illumination:

![Solar Panel Test 2](http://countingfromzero.net/amsat/testing/telem%20test3.PNG)

You can move your solar panel connection around to all the connections to test them such as -X, +Y, -Y, +Z, and -Z.

If you see an error displayed, the I2C configuration on the Pi might be incorrect. If you don’t get a voltage, there might be a problem with the I/V Sensor such as the wrong address setting.

If you have your Ground Station running, you can restart your CubeSatSim by pressing and releasing the pushbutton. When you start the DUV telemetry decoding in FoxTelem, you can see the individual solar panel voltages in the Health tab.

## Finishing the Main Board - Battery charging circuit

Shut down your Pi by typing:

`sudo shutdown now`

Or by pressing and holding the pushbutton until the green LED blinks slowly.  Then, unplug the Pi from the Main board and unplug the Battery board and any solar panels.

Next, we will install the 5V boost converter board and the NiMH battery charging board.  The 5V boost converter increases the battery voltage from 3 - 4.5V to the 5V that the Raspberry Pi needs.  The NiMH charger board is used to regulate the charging for the three Nickel Metal Hydride batteries from the micro USB cable.  

Cut four individual 1x1 pin headers and two 1x2 pin headers, and insert into the top of the PCB (do not solder yet) for the 5V boost converter board and NiMH charger board as shown here:

![Testing the battery](http://countingfromzero.net/amsat/v1/60.jpg)

Then, place the 5V boost converter board and NiMH charger board on the pins.  The 5V boost converter can only go one way, but make sure the NiMH charger board is the right way: the pins for GND and VIN should be on the left, and the pins for B- and B+ should be on the right, when the PCB is placed as shown in this photo.

![Testing the battery](http://countingfromzero.net/amsat/v1/61.jpg)

Solder the top of the pins to the boards:

![Testing the battery](http://countingfromzero.net/amsat/v1/62.jpg)

Then turn the PCB over and solder the pins to the bottom of the PCB.  

![Testing the battery](http://countingfromzero.net/amsat/v1/63.jpg)

The final components are the zener diode D8 and the PTC resettable fuse F1.  The zener diode has a clear case and a black stripe on one lead to indicate polarity. (Don't confuse this zener diode D8 with diode D4 from the STEM Payload board. They look similar, but this zener D8 will have "5V1" written on it since it is a 5.1V zener diode while the diode D4 from the STEM Payload board will have "41" and "48" written on it since it is a 1N4148 diode) The zener protects the charging circuit from a voltage higher than 5.1 Volts.  The PTC resettable fuse protects the circuit from over current, limiting the output to 1.2 Amperes. It looks a little like a capacitor, but it has the lettering "0120 RG" on it.  

![Installign zener and PTC](http://countingfromzero.net/amsat/v1/64.jpg)

The PTC does not have a polarity, but the zener has a polarity on it with a black stripe which should be installed as shown here:

![Zener polarity](http://countingfromzero.net/amsat/v1/64a.jpg)

Here is the finished PCB with the zener and fuse installed:

![Testing the battery](http://countingfromzero.net/amsat/v1/65.jpg)

The main PCB is now complete!

For the following tests, we use an arrangement known as a "Flat Sat" where the various CubeSat boards are connected side by side instead of stacked so you can get access to everything.

### RBF Switch Test

First, we will test the Remove Before Flight switch or RBF switch.  Any 3.5mm audio plug will work - it doesn't matter if it is mono, stereo, or TRRS, and nothing needs to be wired inside the plug.  A 3D printed part in the shape of a 3.5mm plug also works!  If you carefully drill a hole through the 3.5mm plug cover, you can insert the Remove Before Flight keychain tag for the "ready to launch" look.  But you can do this test just with the 3.5mm plug.  If you look closely inside the clear cover of the switch, you can see two mechanical contacts which are closed (connected) with the RBF pin unplugged:

![Testing the battery](http://countingfromzero.net/amsat/v1/71.jpg)

Insert the 3.5mm plug into the RBF switch all the way.  You can see the two contacts are now opened:

![Testing the battery](http://countingfromzero.net/amsat/v1/72.jpg)

From now on, every time you are plugging or unplugging boards or wires into the CubeSatSim or storing or shipping it, you should insert the RBF pin to ensure it stays powered down.  But always shut down the Pi using the Push Button before inserting the RBF pin, or the SD card file system could become corrupted and require you to reflash the CubeSatSim image. 

With the RBF pin safely inserted, plug the Pi Zero with the micro SD card with the CubeSatSim image installed into the bottom of the Main board.  Plug the Battery board JST connector into the Main board. Plug in a solar Solar Panel.

![Testing the battery](http://countingfromzero.net/amsat/v1/69.jpg)

Verify that there are no lights on the board. Verify that pressing the pushbutton does not start the CubeSatSim with the RBF pin inserted.

If the RBF pin inserted does not prevent the CubeSatSim from starting, make sure the 3.5mm plug is inserted all the way, or check the installation of the RBF switch.  

### Running on Battery Test

Now unplug the RBF pin and verify that the CubeSatSim starts up in about 30 seconds.

If removing the RBF pin does not start the CubeSatSim, make sure the battery is connected and not fully discharged. Make sure the Pi is plugged in and has a programmed micro SD card.  Also, make sure the PTC F1 is soldered in correctly.

With the Battery connected and the RBF pin removed, the CubeSatSim will now run on a charged battery (battery voltage higher than 3.2 V).  On a fully charged AA battery pack, it will run for about 3 hours.  On a fully charged AAA battery pack, it will run for about an hour.  If the battery pack voltage falls below 3.2 V, the CubeSatSim will automatically shut down.  This doesn't hurt the CubeSatSim, and is an example of it switching to "safe mode" to protect the batteries from full discharge, just like a real spacecraft.  If the CubeSatSim goes into safe mode and shuts down due to low battery voltage, you should then plug in the RBF pin and plug in the USB charging cable to the Main board.  After a short while, you can remove the RBF pin and the CubeSatSim will restart.  Keep the USB charging cable for a while to fully recharge the battery.

If the CubeSatSim is shut down, pressing and releasing the Push Button or removing the RBF pin will turn on the CubeSatSim.  When running on battery, a single small red LED will illuminate on the 5V Regulator board, as shown here:

![Testing the battery](http://countingfromzero.net/amsat/v1/66.jpg)

### Charging Test

From now on, the USB charging cable should only be plugged into the Main board, not plugged directly into the Pi. When you plug in the USB charging cable to the Main board micro USB port, the red Charging LED will illuminate and a small red LED will illuminate on the Battery Charging Board as shown here:

![Testing the battery](http://countingfromzero.net/amsat/v1/67.jpg)

In FoxTelem, the Battery Voltage will rise and the Battery current will be negative, indicating the current is flowing into the battery to charge it.  If the battery is discharged, this could be around 300 mA, or less than 100 mA for a fully charged battery.

If you don’t get charging or the red charging LED doesn’t illuminate, there might be a problem with the Charging Board or your USB charging cable or power outlet. 

Shut down the CubeSatSim by pressing and holding the Push Button until the green Power LED flashes slowly.  After 30 seconds, plug in the RBF pin. The red Charge LED should stay on and also the small LED on the Battery Charging board.  The 5V Boost Regulator LED should turn off, as shown here:

![Testing the battery](http://countingfromzero.net/amsat/v1/70.jpg)

This means that you can charge your batteries even with the RBF pin inserted.  

## Solar Panel Current Sensor Test

Weak illumination of a solar panel will generate a voltage you can measure, but no current will be generated.  To generate a current, you need strong illumination. If you can position a desk lamp very close to the solar panel, you can measure a few milli Amps of current, as shown here:

![Testing the battery](http://countingfromzero.net/amsat/v1/68.jpg)

If you can position the solar panel in direct sunlight, you can measure around 100 mA of current.

In FoxTelem or using telem command line, you can verify that each Solar Panel (+X, -X, etc) generates current under sunlight or lamp illumination.

If no current flows, make sure the Solar Panel is getting good illumination from the sun or a lamp. 

## Results

If your CubeSatSim has passed all these tests, congratulations, the status of your CubeSatSim is “nominal” :-)

Note: For a spacecraft, “nominal” means fully functioning with no anomalies or problems.

Next, build the [STEM Payload Board](STEM-Payload-Board).

Then you are ready to put the [Board Stack](Board-Stack) together.

