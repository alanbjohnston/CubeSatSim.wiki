# User Guide for the CubeSatSim Loaner
This User Guide describes how to setup and use your CubeSatSim Loaner.

![AMSAT CubeSat Simulator](http://countingfromzero.net/amsat/loaner/loaner1.jpg)

Here is a video showing how to unpack and set it up: https://cubesatsim.org/loaner ![Video Introduction](http://countingfromzero.net/amsat/loaner/video.png)

## Unpacking
If you received an AMSAT CubeSat Simulator loaner, this section describes how to unpack it.  The loaner contents (your loaner may vary slightly, check enclosed packing list):

         		  	AMSAT CubeSat Simulator A007
         		  	433 MHz antenna for CubeSatSim
         		  	RBF Pin
         		  	Micro USB DC charger cable and plug
         		  	LED Lamp
         		  	Raspberry Pi 4 mounted on the back of  7” touch screen
         		  	Power supply for Raspberry Pi, plugged into the Pi
         		  	Micro HDMI to HDMI adapter, plugged into the Pi
         		  	USB extender cable plugged into Pi
         		  	RTL-SDR radio dongle plugged into USB extender cable
         		  	433 MHz right angle antenna plugged into RTL-SDR
         		  	Wireless mouse (USB receiver is plugged into the Pi)
         		  	Zip ties for return shipping


![CubeSat Simulator Loaner](http://countingfromzero.net/amsat/loaner/loaner_case.jpg)

## Getting Ready to Launch:

1. Place CubeSat Simulator on the Turntable.

2. Insert the Remove Before Flight (RBF) switch.

3. Open the top of CubeSat Simulator using a small handle tab on one side.  The top has wires attached, so tilt it to one side so you can see inside. Find the 9 V battery connector inside and connect the 9 V battery.  The Simulator will start to turn on and you will see some LEDs inside the case flashing.

4. Plug in the DC charging cable to the CubeSat Simulator and plug into one outlet.

5. If after 45 seconds you don't see any LED lights on the CubeSatSim, double check battery and RBF pin insertion and press the button on the top of the CubeSat Simulator for 1 second then release.  The Simulator will automatically start transmitting telemetry in about 45 seconds.  You can check this using a radio or a PC running SDR software and dongle, such as a Windows PC running SDR# with an RTL-SDR dongle and an antenna.  Tune to 434.9 MHz for the FM signal.  For the detailed instructions see https://github.com/alanbjohnston/CubeSatSim/wiki/SDR-Ground-Station-Configuration 

6. Each time the CubeSatSim powers up or reboots, it will change its mode of transmitting telemetry.  You can tell which mode by the sound of the audio and the look of the waterfall on an SDR.  Here are the four modes in the order in which they sequence:

AFSK (Audio Frequency Shift Keying) - This mode transmits a burst of 1200 bps data every 3 seconds or so that sounds like an old dial-up modem.  To decode, you need an [SDR and AFSK Decoder](Decoding-AFSK-Telemetry).

FSK (Frequency Shift Keying) - This mode transmits a continuous signal that makes a rumbling sound that emulates the AMSAT Fox CubeSats such as Fox-1B.  You will need Fox-Telem to decode.  Fox-Telem does automatic decoding and real-time graphing of telemetry values.

BPSK (Binary Phase Shift Keying) - This mode transmits a continuous signal that sounds like noise that emulates the AMSAT Fox-1E CubeSat.  You will need Fox-Telem to decode.  If you are using SDR#, you will need to decode using USB not NFM. Fox-Telem does decode this signal but tuning can be tricky.

SSTV (Slow Scan TeleVision) - This mode transmits a single image in PD120 format which sounds like a series of tones.  You will need SSTV decoding software such as MMSSTV or QSSTV to decode.

Practice switching telemetry modes by pressing and releasing the button and identifying the mode by the sound and look of the signal.  The best mode for receiving and decoding telemetry is the FSK mode, so I'd recommend leaving the CubeSatSim in that mode.

This directory has audio recordings and waterfall images of each telemetry mode to help you identify which is which: http://countingfromzero.net/amsat/audio

A tutorial on using FoxTelem with the CubeSatSim is in this AMSAT Journal Article: http://cubesatsim.org/content/CubeSatSimPaper6.pdf

7. Place the turntable in front of the lamp.  You are now ready for launch!

![Ready to Launch](http://countingfromzero.net/amsat/loaner/loaner_ready2.jpeg)

## To Launch:

1. Have a PC Ground Station with the telemetry decoding software installed. 

2. Unplug the DC power cable from Simulator.

3. Remove Remove Before Flight pin from Simulator.

4. Launch by turning on turntable to simulate spin. Start with the low speed (L).

![Launch Eclipse](http://countingfromzero.net/amsat/loaner/loaner2.jpg)

5. With the lamp off, the Simulator is in eclipse (no sunlight).  To come out of eclipse, turn on the lamp using the switch.  

![Launch Illumination](http://countingfromzero.net/amsat/loaner/loaner3.jpg)

6. The speed switch on the turntable can be used to change the spin rate (H or L speed).  Tilting the Simulator on the turntable simulates off-axis spins.

![Launch Illumination](https://countingfromzero.net/amsat/tilt.jpg)

7. Under most conditions, the Simulator battery will discharge in about 30 minutes, even with the lamps illuminated.  If the battery voltage drops below 8 Volts, the Simulator will be automatically shut down.  To avoid this, unplug the lamp, stop the turntable, plug in the RBF switch, and plug in the DC charging cable when you aren't gathering telemetry data to recharge the battery.  The battery will take about 4 hours to recharge fully up to 9.4 Volts.  If you fully discharge the battery, switch to the other battery which should be fully charged.  Don't forget to recharge that battery overnight.

8. To get more voltage and current out of the solar panels, place the CubeSatSim on the turntable in the sunshine.  You will see the battery charging and the battery will last longer.

## To Change Batteries

1. Make sure Simulator is either shut down (see below) or has the DC power pack plugged in and the RBF pin inserted.  

2. Open the top of the frame by using the handle (the small raised tab near the antenna).  It should snap open.  There will be two wires still attached - the antenna and the push button, so carefully open it.  

3. You will see the 9 Volt battery either on top or down the side of the frame.  Carefully lift out the battery and unclip it.  

4. Clip in the new battery and snap the top closed again.  Don't forget to recharge that battery by having the DC power pack plugged in for about 2.5 hours with the RBF pin inserted.

## To Shutdown

1. Turn off the lamp and the turntable.

2. Insert the RBF pin into the Simulator

3. Plug in the charging cable into the Simulator

4. Press and hold the button on the top for three seconds then release.  The Simulator will shutdown in about 20 seconds.
