There are a number of options for a ground station for a CubeSat Simulator.

# CubeSat Simulator Lite Ground Station

If you are looking for a ground station for the CubeSat Simulator Lite, then any FM radio will work.  Alternatively, an SDR ground station, as described in the next section, tuned to Wide Band FM (WFM) will also work.

# CubeSat Simulator Ground Station

Any 70cm ham radio that receives FM can be used to receive the AFSK telemetry from the CubeSat Simulator. In addition,  you will need a Terminal Node Controller or TNC, which interprets the AX.25 packets.  However, in order to decode and interpret the telemetry, a PC running SDR (Software Defined Radio) is preferred.  In this case, the TNC is just software, as is the radio demodulation.

# PC with a SDR USB Dongle Ground Station

Any laptop or PC with an SDR USB dongle can act as a ground station for the your CubeSat Simulator.  For example, on Windows, the SDR# free software and the RTL-SDR USB dongle ($22 on Amazon) is a good choice.

Here are the [Instructions for Configuring the SDR Software](SDR-Ground-Station-Configuration). 

# Ground Station in an OpenWrt Router

Here are the instructions for [Configuring a GL-AR150 Open-Source OpenWrt Router as a Ground Station](GL-AR150-Open-Source-OpenWrt-Router-Configuration)

# Web SDR Ground Station using OpenWebRX

You can also use a Web SDR Ground Station so that others can connect to your SDR using just a web browser and can monitor and decode the telemetry as if the ground station was running on their PC.

The [OpenWebRX https://sdr.hu/openwebrx](https://sdr.hu/openwebrx) is one way to do this.

Back to the [CubeSat Simulator Wiki Home](Home)
