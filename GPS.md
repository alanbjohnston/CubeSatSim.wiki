You can connect a GPS module to the CubeSatSim, and if it has a good view of the sky, it can get its exact latitude and longitude for APRS packets!

The CubeSatSim v2.2 software supports a GPS sensor.  It can be added to the Main board and read by the Raspberry Pi Pico microcontroller.

If you have a Lite board, a GPS can be connected to it and read by the Raspberry Pi Zero 2 SBC.

## GPS Modules

First, you need to purchase a serial GPS module.  For example, these ones work:

https://www.amazon.com/HiLetgo-GY-NEO6MV2-Controller-Ceramic-Antenna/dp/B01D1D0F5M

https://www.amazon.com/dp/B09LQDG1HY

Three wires are needed to be wired to J12 on the Main PCB or Lite PCB.

> 3.3V <-> supplies power to the GPS module on Vcc pin.
> GND <-> ground for the power to the GPS module on GND pin.
> RXD <-> connected to the Transmit data TX pin of the GPS module.

## Testing for Main Board

This section describes how to test your GPS module wired to the Main board.  If your GPS is wired to the Lite board, see the next section.

Once you wire it up, the best way to test the GPS sensor is to connect a micro USB cable to the Raspberry Pi Pico and use the Arduino IDE Serial Monitor to see the GPS messages.

Alternatively, you can log into the Pi Zero 2 and type the command `CubeSatSim/config -p` to see the coordinates listed after “GPS”

The GPS antenna will need to either be outdoors with a good view of the sky or near a window.  It can take up to 10 minutes for a GPS module to get a location lock.  Many GPS modules have a “lock” LED which illuminates or blinks when it has a good location lock.

You will see GPS messages and eventually the three numbers after GPS will be non-zero.

The GPS coordinates will then be used in APRS packets.

## Lite Board Testing



## Receiving APRS Packets

An APRS application that graphs packets can be used, such as the APRS decoder in the WebSDR OpenWebRX.  Alternatively, you can copy the latitude and longitude from the Direwolf or SoundModem output and graph it using an online tool.
