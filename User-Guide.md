# User Guide
This User Guide describes how to setup and use your CubeSat Simulator.

## Unpacking
If you received an AMSAT CubeSat Simulator kit, this section describes how to unpack it.  Kit contents:

* CubeSat Simulator (with NiMH 9V battery inside) with RBF pin and charging cable
* WiFi Hub (with Ethernet cable and power cable and RTL-SDR dongle and antenna) 
* Turntable (with 2x C alkaline batteries inside)
* Lamp (in 3 pieces: need philips screwdriver and 10mm wrench to reassemble)
* User Guide print out and return shipping label to AMSAT Education

## Getting Ready to Launch:

1. Screw antenna into RTL-SDR dongle and plug into WiFi Hub.  Plug power cable into outlet and WiFi hub will power on and the "CubeSatSim" WiFi hotspot will be active (password is AMSAT).  Plugging Ethernet cable into a router or Ethernet jack is optional - plugging it in will give Internet access to devices on the CubeSatSim WiFi. 

2. Insert the RBF pin into the CubeSat Simulator

3. Plug in the charging cable to the CubeSat Simulator and plug into an outlet.

4. Press the button on the top of the CubeSat Simulator for 1 second then release.  This will power up the Simulator after about 30 seconds.  The Simulator will automatically start transmitting telemetry in about 45 seconds.  You can check this using a radio or a PC running SDR software and dongle, such as a Windows PC running SDR# with an RTL-SDR dongle and an antenna.

5. Assemble the lamp by attaching the handle using a Philips screwdriver, and the base using screws (finger tight is fine).

6. Place the turntable in front of the lamp.

## To Launch:

1. Have radio receiver ready to verify telemetry reception, using one of these options https://github.com/alanbjohnston/CubeSatSim/wiki/Ground-Station

2. Unplug power cable from Simulator

3. Remove RBF pin from Simulator

4. Launch by turning on turntable to simulate spin

5. With the lamp off, the Simulator is in eclipse (no sunlight).  To come out of eclipse, turn the lamp on.

6. Switch on turntable can be used to change the spin rate (H or L speed).  Tilting the Simulator on the turntable simulates off-axis spins.

7. Under most conditions, the Simulator battery will discharge with time, even with the lamps illuminated.  If the battery voltage drops below 7.4 Volts, the Simulator will be automatically shut down.

## To Shutdown

1. Turn off the lamp and the turntable.

2. Insert the RBF pin into the Simulator

3. Plug in the charging cable into the Simulator

4. Press and hold the button on the top for three seconds then release.  The Simulator will shutdown in about 20 seconds.

