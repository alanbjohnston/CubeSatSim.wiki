There are a number of ground station options.

# CubeSat Simulator Lite Ground Station

If you are looking for a ground station for the CubeSat Simulator Lite, then any FM radio will work.  Alternatively, an SDR ground station, as described in the next section, tuned to Wide Band FM (WFM) will also work.

# CubeSat Simulator Ground Station

Any 70cm ham radio that receives FM can be used to receive the AFSK telemetry from the CubeSat Simulator. In addition,  you will need a Terminal Node Controller or TNC, which interprets the AX.25 packets.  However, in order to decode and interpret the telemetry, a PC running SDR (Software Defined Radio) is preferred.  In this case, the TNC is just software, as is the radio demodulation.

# Ground Station in an OpenWrt Router

One option that does not require installing SDR USB dongle drivers on any PC is to use an OpenWrt Router with a USB port for the Ground Station.  This is a great option when the Raspberry Pi used in the CubeSat Simulator is a Pi Zero W which only has WiFi connectivity.  The CubeSat Simulator can connect over WiFi with the OpenWrt Router.  The Router can then be plugged into any Ethernet port to provide connectivity.  Any PC can join the WiFi on the Router and hence be able to SSH into the CubeSat Simulator.  In addition, the RTL-SDR USB dongle can be plugged into the USB port on OpenWrt Router, and RTL-TCP server software installed.  This allows a PC on the WiFi to connect to the RTL-SDR dongle using RTL-TCP using SDR software such as SDR#, and hence demodulate and decode the CubeSat Simulator telemetry.

## OpenWrt Router Configuration

A good inexpensive OpenWrt Router is the GL-AR150, although any router with OpenWrt installed and a USB port should work.  Here are the install steps for it:

Plug in the RTL-SDR USB dongle and power up the Router.  Connect to the WiFi (named GL-XXXX) and open the configuration web page (e.g. http://192.168.8.1). Set the language, timezone, password, and update the firmware to the latest version using the menus.  Next, SSH into the Router (e.g. using PuTTY to 192.168.8.1 username root, and login using the password you set).  Next, install the RTL-SDR software by typing:

`opkg update`

`opkg install rtl-sdr`

`opkg install librtlsdr`

To see if the RTL-SDR is working type:

`rtl_test`

And if you get a message that says "Found 1 device(s)..." then it is working.  Hit Control-C to exit.  Now you need to configure the rtl_tcp server to run on startup.  Using a text editor (such as vi) create a file named /etc/init.d/rtl
 and insert:


`#!/bin/sh /etc/rc.common`

`# Copyright (C) 2007 OpenWrt.org`


`START=95`

`STOP=15`


`start() {`

   `echo start`

`# commands to launch application`

   `sleep 10`

   `rtl_tcp -a 192.168.8.1 >/dev/null 2>&1&`

`}`

Save the file, then set permissions to execution:

`chmod +x /etc/init.d/rtl`

Enable the service:

`/etc/init.d/rtl enable`

Test that the rtl_tcp server runs by starting it:

`/etc/init.d/rtl start`

On the PC, run SDR# software, and under the Source menu, select "RTP-SDR (TCP)".  Next, click on the gear icon to configure the server. Enter the IP address as 192.168.8.1 and leave the port at the default of 1234. Close the configuration box by clicking the X.  Next, click the Start button (triangle at the top) and if you are on the WiFi of the Router, you will connect using rtl_tcp to the RTL-SDR that is plugged into the Router.  You will need to adjust the RF Gain and the Sample Rate under the settings (gear icon), but the RF Gain can only be set while the rtl_tcp connection is playing, while the Sample Rate can only be set while the rtl_tcp connection is stopped.  The RF Gain defaults to 0, so you will first need to click on the gear icon again and adjust the slider to set the Gain to around 30dB.  The default 2.048 MSPS (Mega Samples Per Second) Sample Rate is likely to be too high for the  Router - the playback might be jumpy and start and stop, so reducing the rate will improve listening quality.  Click on the Stop button (square icon at the top) then click on the gear icon to adjust the Sample Rate.  Set the Sample Rate to 0.25 MSPS, the lowest setting.   Close the configuration box and click the Start button and you should again be connected to the radio.

Power off and on the Router and after it reboots, connect to the WiFi with the PC and verify that you can connect to the rtl_tcp server using SDR#.  An error message might indicate a WiFi connectivity issue.  If you connect but don't receive any signals (silence and nothing on the waterfall), this might mean that the RTL-SDR has been unplugged or disconnected.   Note that if the RTL-SDR dongle gets unplugged, you might need to power off and on the Router so that it finds it again (Note: using the Reset button on the Router doesn't usually work).  Alternatively, you could log into the Router by opening a web page at http://192.168.8.1 and logging in with the password.  The reboot button at the top should cause the Router to reconnect to the RTL-SDR dongle again.

# PC as a Ground Station

A PC running SDR software with a RTL-SDR USB dongle makes an ideal ground station. For example, on Windows, SDR# (SDR-Sharp) can be used. It can be downloaded for free at:

https://airspy.com/?ddownload=3130

The drivers need to be installed manually for the RTL-SDR USB dongle before you plug it in. The instructions are:

https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/

After you have installed the drivers and plugged in the RTL-SDR, run SDR# and select the Source as RTL-SDR (USB) and click the Play icon (triangle) at the top.

# Ground Station PC Demodulation

On the Radio section, select CW and 435 MHz to hear the Morse, or select NFM and 440 MHz to hear the AFSK 1200 X.25 telemetry.  See the screenshots below:

![SDR# Decoding CW Telemetry](http://countingfromzero.net/amsat/sdrsharp.JPG)

![SDR# Decoding AFSK Telemetry](http://countingfromzero.net/amsat/SDR_AFSK.JPG)



 


