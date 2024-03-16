## Flat Sat Testing

Once the three boards are complete and tested, you are ready to do Flat Sat testing.  The three boards plus the Pi Zero are shown here:

![CubeSatSim Board Stack v1.3](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/cc721ca9-ae91-4263-bfa5-4b26efd656b3)

You will need:

* STEM Payload Board with Sensors nd antenna fully assembled and tested
* Pi Zero with Pi Camera plugged in fully tested
* Solar Board fully assembled and tested
* Battery Board fully assembled and tested
* Remove Before Flight plug with RBF tag
* micro USB cable to your computer running Arduino IDE software
* USB-C charger
* A solar panel with connector soldered on
* LED lamp
* Ground Station with FoxTelem and SSTV software

![IMG_0289](https://user-images.githubusercontent.com/25288070/229262142-7bd59aaa-dcc2-43d0-ad44-9ebdc6a407bf.jpeg)

## Video

Here is a video of this step.

## Testing Battery and STEM Payload Boards

First, test the Battery and STEM Payload boards together.  

Flip the Battery board upside down.

Plug the Pi Zero into the bottom of the Battery board

Flip the Battery board right side up.

Plug a 20x2 pin GPIO stacking header on top of the Battery board

Plug the STEM Payload board on top of the Battery board.

Make sure the RBF plug is inserted in the STEM Payload board.

Plug a JST jumper cable between the Battery Board and the STEM Payload Board.

Plug the USB-C charger into the wall and into the USB-C connector on the Pico board. 

Remove the RBF pin and Pi Zero should power up.  Log into the Pi Zero after 30 seconds.

Type a `CubeSatSim/config -v` and return in the Serial Monitor and you should see the battery charging with a slightly larger negative current.

    CubeSatSim v1.3.2 configuration tool
    
    Real-time output from the INA219 voltage and current sensors:
    
    CubeSatSim v1.3 INA219 Voltage and Current Telemetry
    ERROR: 3 bus has a problem 
      Check I2C wiring and pullup resistors 
    
    +X  |  0.00 V     0 mA 
    +Y  |  0.00 V     0 mA 
    +Z  |  0.00 V     0 mA 
    -X  |  0.00 V     0 mA 
    -Y  |  0.00 V     0 mA 
    -Z  |  0.00 V     0 mA 
    Bat |  4.47 V  -807 mA 
    Bus |  0.00 V     0 mA 
    

Verify that the voltages and currents in the Ground Station in FoxTelem in the Health tab agree with the Serial Monitor voltages and currents.

Remove the USB-C cable and the Pi Zero should keep running but the red LED will go out.

The Battery should show a lower voltage and a positive current indicating that the CubeSatSim is running on battery.

Log into the Pi Zero.

Type a `CubeSatSim/config -v` then return and look for this output showing the sensors.

    CubeSatSim v1.3.2 configuration tool
    
    Real-time output from the INA219 voltage and current sensors:
    
    CubeSatSim v1.3 INA219 Voltage and Current Telemetry
    ERROR: 3 bus has a problem 
      Check I2C wiring and pullup resistors 
    
    +X  |  0.00 V     0 mA 
    +Y  |  0.00 V     0 mA 
    +Z  |  0.00 V     0 mA 
    -X  |  0.00 V     0 mA 
    -Y  |  0.00 V     0 mA 
    -Z  |  0.00 V     0 mA 
    Bat |  3.88 V   285 mA 
    Bus |  0.00 V     0 mA 

Open FoxTelem in your Ground Station and verify that you are receiving packets. I would recommend putting both the CubeSatSim and FoxTelem in BPSK mode 3 (three blinks).  

![image](https://user-images.githubusercontent.com/25288070/233700950-e033f098-b8a0-4430-ab7f-dcd1ffa3ee07.png)

If you don't see a signal in FoxTelem after the morse code, try plugging the Solar Board underneath the Pico board without any ribbon cables.  If the signal appears in FoxTelem, the issue is with the ribbon cables and not your boards.  If still no signal, try unplugging the Solar Board so only the Processor Board is powered up.  

Verify that the voltages and currents in the Health tab agree with the Serial Monitor voltages and currents.

![image](https://user-images.githubusercontent.com/25288070/233700978-e51e972c-8d3d-4d9f-96a6-657239bfd59c.png)


In the Pi Zero, type the command `sudo shutdown now` to shutdown the Pi Zero.  After 30 seconds, plug in the RBF pin.

## Testing STEM Payload, Solar, and Battery Boards

Next we will test the STEM Payload, Solar, and Battery Boards together.

Make sure the RBF is plugged in and the Pi Zero, Battery Board, and STEM Payload board are all plugged in from the previous test.

Unplug the JST jumper on the STEM Payload board from the Battery Board.

Plug a stacking GPIO header into the STEM Payload Board.

Plug another JST jumper into the STEM Payload Board.

Plug a stacking GPIO header on the top of the STEM Payload Board.

Plug the Solar Board on top of the STEM Payload Board.

Plug the other ends of both of the JST jumpers to the Solar Board (one is from the Battery Board, the other is from the STEM Payload Board)

Remove the RBF plug and after 30 seconds log back into the Pi

Type a `CubeSatSim/config -v` and return in the Pi Zero and you should see the correct battery voltage and the battery charging with a negative current.

    CubeSatSim v1.3.2 configuration tool
    
    Real-time output from the INA219 voltage and current sensors:
    
    CubeSatSim v1.3 INA219 Voltage and Current Telemetry
     
    +X  |  0.95 V     0 mA 
    +Y  |  0.96 V     0 mA 
    +Z  |  0.97 V     0 mA 
    -X  |  0.95 V     0 mA 
    -Y  |  0.97 V     0 mA 
    -Z  |  0.94 V     0 mA 
    Bat |  3.82 V   285 mA 
    Bus |  0.00 V     0 mA 

Verify you also see this in FoxTelem.

Next, unplug the USB cable from your computer.  The red LED should stay on if the USB-C charger is plugged in and switched on.

Next, remove the RBF plug and the red LED should turn off.

In FoxTelem on your Ground Station, verify you are still getting a signal and decoding frames in the Health tab.  

The CubeSatSim is now running on its own power!  Using the Ground Station, you can verify the telemetry in FoxTelem.  The battery current will be positive indicating that it is powering the CubeSatSim.

Next, insert the RBF plug and all the LEDs should turn off and the CubeSatSim should power down.  No signal will be received by FoxTelem.

Remove the RBF plug and the CubeSatSim should power up and run.  Using the Ground Station, verify the telemetry in FoxTelem and the battery voltage and current.

Plug a solar panel into one of the +X panels.  Type a `CubeSatSim/config -v` and return in the Pi Zero and verify that you see a change in voltage for +X. You should also see the change in voltage in FoxTelem.  Plug in the LED lamp and shine it on the solar panel.   Type a `CubeSatSim/config -v` and return in Pi Zero and verify that you see an increase in voltage for +X on the Pi Zero and checking the voltage in FoxTelem. 

In FoxTelem on your Ground Station, you should see a voltage greater than 1V on the +X solar panel.  If you shine the LED lamp directly on the panel, you should see a small current of a few milliamps.  If the panel is illuminated by sunlight, you will see more current.

Type `sudo shutdown now` on the Pi to shut everything down.  After 30 seconds, insert the RBF pin.

Carefully unplug each of the boards.  You can leave the stacking GPIO headers - it doesn't matter which board they are attached to.

The Flat Sat testing is complete - you are ready to stack and mount the boards in [V2 Stacking](V2-Stacking)