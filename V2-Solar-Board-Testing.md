# Step 6c: Solar Board Testing

For this test, you will need a fully built Solar Board and the Pi Zero with the CubeSatSim software installed.  If your Pi Zero is in use, there might be an extra one for you to test with.  If your Pi Zero hasn't been programmed yet, follow theses instructions first [V2 Pi Zero Software](https://github.com/alanbjohnston/CubeSatSim/wiki/V2-Solar-Board-Testing/V2-Pi-Zero-Software).

Here are the parts you need:

* Fully built Solar Board
* Raspberry Pi Zero WH with SD card with CubeSatSim software installed
* Micro USB Cable for powering Pi Zero
* A Solar Panel with connector 
* LED lamp

![IMG_6805](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/127d0169-d44f-4fa0-a090-4c9f4a805382)

Plug the Pi Zero into the bottom of the Solar Board and plug in the micro USB cable to power it:

![IMG_6806](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/4f75898d-e2ca-4231-adef-4b48c03f08be)

When you power the Pi Zero up, the green LED on the Pi Zero should flash. 

## Testing Solar Board

You will need to login to your Pi Zero using SSH by following these directions: https://github.com/alanbjohnston/CubeSatSim/wiki/V2-Pi-Zero-Software#logging-into-your-raspberry-pi

When you are logged into your Pi Zero, type a `CubeSatSim/config -v` then return and look for this output showing the sensors.

    CubeSatSim v1.3.2 configuration tool
    
    Real-time output from the INA219 voltage and current sensors:

    CubeSatSim v1.3 INA219 Voltage and Current Telemetry

    +X  |  1.48 V     0 mA 
    +Y  |  0.93 V     0 mA 
    +Z  |  0.93 V     0 mA 
    -X  |  0.94 V     0 mA 
    -Y  |  0.93 V     0 mA 
    -Z  |  0.92 V     0 mA 
    Bat |  0.00 V     0 mA 
    Bus |  0.00 V     0 mA 

You can then plug a Solar Panel into the +X connector on the Solar Board and type a v again to see the voltage.

![230094463-6314f261-eee6-4a0e-8220-3589c74de9b9](https://github.com/alanbjohnston/CubeSatSim/assets/25288070/8b556cc6-3e81-42ff-ae83-38af4b9d6866)

Do the same thing for a Solar Panel in the +Y connector on the Solar Board and see the voltage.

With a Solar Panel plugged into the +X connector under direct LED lamp illumination, you will see something like this when you input a `v`:

    CubeSatSim v1.3.2 configuration tool
    
    Real-time output from the INA219 voltage and current sensors:

    CubeSatSim v1.3 INA219 Voltage and Current Telemetry

    +X  |  6.02 V     0 mA 
    +Y  |  0.93 V     0 mA 
    +Z  |  0.93 V     0 mA 
    -X  |  0.94 V     0 mA 
    -Y  |  0.93 V     0 mA 
    -Z  |  0.92 V     0 mA 
    Bat |  0.00 V     0 mA 
    Bus |  0.00 V     0 mA 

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

When you are finished 

The Solar Board has now been tested and is ready for the [Flat Sat Testing](V2-Flat-Sat-Testing)!


