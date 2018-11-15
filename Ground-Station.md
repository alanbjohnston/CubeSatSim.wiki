There are a number of ground station options.

CubeSat Simulator Lite Ground Station

If you are looking for a ground station for the CubeSat Simulator Lite, then any FM radio will work.  Alternatively, an SDR ground station, as described in the next section, tuned to Wide Band FM (WFM) will also work.

CubeSat Simulator Ground Station

Any 70cm ham radio that receives FM can be used to receive the AFSK telemetry from the CubeSat Simulator. In addition,  you will need a Terminal Node Controller or TNC, which interprets the AX.25 packets.  However, in order to decode and interpret the telemetry, a PC running SDR (Software Defined Radio) is preferred.  In this case, the TNC is just software, as is the radio demodulation.

Ground Station in an OpenWrt Router

One option that does not require installing SDR USB dongle drivers on any PC is to use an OpenWrt Router with a USB port for the Ground Station.  This is a great option when the Raspberry Pi used in the CubeSat Simulator is a Pi Zero W which only has WiFi connectivity.  The CubeSat Simulator can connect over WiFi with the OpenWrt Router.  The Router can then be plugged into any Ethernet port to provide connectivity.  Any PC can join the WiFi on the Router and hence be able to SSH into the CubeSat Simulator.  In addition, the RTL-SDR USB dongle can be plugged into the USB port on OpenWrt Router, and RTL-TCP server software installed.  This allows a PC on the WiFi to connect to the RTL-SDR dongle using RTL-TCP using SDR software such as SDR#, and hence demodulate and decode the CubeSat Simulator telemetry.

OpenWrt Router Configuration

A good inexpensive OpenWrt Router is the 
