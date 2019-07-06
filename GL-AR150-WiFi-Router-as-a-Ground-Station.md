
# Ground Station in an OpenWrt Router

One option that does not require installing SDR USB dongle drivers on any PC is to use an OpenWrt Router with a USB port for the Ground Station.  This is a great option when the Raspberry Pi used in the CubeSat Simulator is a Pi Zero W which only has WiFi connectivity.  The CubeSat Simulator can connect over WiFi with the OpenWrt Router.  The Router can then be plugged into any Ethernet port to provide connectivity.  Any PC can join the WiFi on the Router and hence be able to SSH into the CubeSat Simulator.  In addition, the RTL-SDR USB dongle can be plugged into the USB port on OpenWrt Router, and RTL-TCP server software installed.  This allows a PC on the WiFi to connect to the RTL-SDR dongle using RTL-TCP using SDR software such as SDR#, and hence demodulate and decode the CubeSat Simulator telemetry.

## OpenWrt Router Configuration

A good inexpensive OpenWrt Router is the GL-AR150, although any router with OpenWrt installed and a USB port should work.  Here are the install steps for it:

First, setup your GL-AR150 router by [following these instructions](GL-AR150-Open-Source-OpenWrt-Router-Configuration)

Next you will need an SSH client such as PUTTY - download it and install it from https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html (Note: if you have a Mac or run Linux, you already have an SSH client.  Just type `ssh root@192.168.8.1` into a terminal window to connect.

Join the WiFi for the Router, open the PuTTY application, then enter this address into PUTTY as Host Name or IP address field: `192.168.8.1` then click Open.

![PuTTY Login](https://countingfromzero.net/amsat/RouterPuttyLogin.PNG)

A terminal window will open, and you  will need to enter the username of `root` and the password that you configured earlier:

![Router Logged In](https://countingfromzero.net/amsat/RouterLoggedIn.PNG)

Next, install the RTL-SDR software by typing these commands in the window, hitting Enter at the end of each line and waiting for the operation to complete:

`opkg update`

`opkg install rtl-sdr`

`opkg install librtlsdr`

To see if the RTL-SDR is working type:

`rtl_test`

And if you get a message that says "Found 1 device(s)..." then it is working.  Hit Control-C to exit.  Now you need to configure the rtl_tcp server to run on startup.  

Type this command to download a file and copy it to the right location:

`wget http://countingfromzero.net/amsat/rtl_tcp.txt`

`cp rtl_tcp.txt /etc/config/rtl_tcp`

Reboot by unplugging the power and plugging back in again.  You will need to run ssh or PuTTY to log back into the router.

Find out the IP address of your Router by typing:

`ifconfig | grep "inet addr:" | cut -f2 -d ':'`

The first address should be the IP address -  you will need this to configure your SDR application.

## Testing with an SDR

On your PC, join the WiFi network of the Router, and open the SDR# software.  For Android or iOS, run the SDR application and follow their instructions for a RTL-TCP connection.

In SDR#, under the Source menu, select "RTL-SDR (TCP)".  

![SDR# Source Selection](https://countingfromzero.net/amsat/RouterSDRSource2.PNG)

Next, click on the gear icon to configure the server. 

![SDR# Source Configuration Settings](https://countingfromzero.net/amsat/RouterSDRSourceConfiguration2.PNG)

A small window called RTL-TCP Settings will open.  In the Host field, enter the IP address, such as `192.168.8.1` for my router, and leave the port at the default of 1234. The default Sample Rate of 2.048 MSPS (Mega Samples Per Second) is likely to be too high for the Router - the playback might be jumpy and start and stop, so reducing the rate will improve listening quality. Set the Sample Rate to 0.25 MSPS, the lowest setting.  

![SDR# Source Configuration](https://countingfromzero.net/amsat/RouterSDRSourceConfigurationFirst2.PNG)

Next, click the Start button (triangle at the top of SDR#).  The waterfall will start to move, but you won't see any signals since the RTL-SDR Gain defaults to 0.  In the Configure Source RTL-SDR Settings window, slide the RF gain to at least 3/4 of the way across.  Now you should start seeing signals on the waterfall.

![SDR# Source Start](https://countingfromzero.net/amsat/RouterSDRSourceConfigurationSecond.PNG)

![SDR# Source Start](https://countingfromzero.net/amsat/RouterSDRStart.PNG)

You will need to adjust the RF Gain and the Sample Rate under the settings (gear icon), but the RF Gain can only be set while the rtl_tcp connection is playing, while the Sample Rate can only be set while the rtl_tcp connection is stopped.  The RF Gain defaults to 0, so you will first need to click on the gear icon again and adjust the slider to set the Gain to around 30dB.

If you are on the WiFi of the Router, you will connect using rtl_tcp to the RTL-SDR that is plugged into the Router.  The waterfall display should begin to move, and you should see some signals displayed if an antenna is connected to the RTL-SDR.

![SDR# Source Start](https://countingfromzero.net/amsat/RouterSDRStarted.PNG)

 If you get an error message, check in Putty that the rtl_start application is still running OK.

The default 2.048 MSPS (Mega Samples Per Second) Sample Rate is likely to be too high for the  Router - the playback might be jumpy and start and stop, so reducing the rate will improve listening quality.  Click on the Stop button (square icon at the top) then click on the gear icon to adjust the Sample Rate.  Set the Sample Rate to 0.25 MSPS, the lowest setting.   Close the configuration box and click the Start button and you should again be connected to the radio.  Try tuning an FM station and verify that it works OK.

Next, power off and on the Router and after it reboots, connect to the WiFi with the PC and verify that you can connect to the rtl_tcp server using SDR#.  An error message might indicate a WiFi connectivity issue.  If you connect but don't receive any signals (silence and nothing on the waterfall), this might mean that the RTL-SDR has been unplugged or disconnected.   Note that if the RTL-SDR dongle gets unplugged, you might need to power off and on the Router so that it finds it again (Note: using the Reset button on the Router doesn't usually work).  Alternatively, you could log into the Router by opening a web page at http://192.168.8.1 and logging in with the password.  The reboot button at the top should cause the Router to reconnect to the RTL-SDR dongle again.





 


