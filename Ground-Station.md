The Ground Station for the CubeSatSim utilizes FoxTelem, the open source AMSAT telemetry decoding software by Chris Thompson, G0KLA/AC2CZ.

For the CubeSat Simulator Lite, older versions of the CubeSatSim (vB3 and older) or the current version running in AFSK 1200 bps APRS telemetry mode, these are the [Ground Station instructions](vB3-Ground-Station).

## Fox-1 Emulation Telemetry Decoding

You will need a particular version of FoxTelem.  Go to the directory https://github.com/alanbjohnston/CubeSatSim/tree/master/spacecraft and note the highest version number in the directory.  Then go to https://www.g0kla.com/foxtelem/downloads/test/ and download that version number for your OS (Windows, Mac, or Linux).  Follow the install instructions and run that version of FoxTelem.  You may have to update your version of Java – follow the prompts to do so. A box saying “Welcome to the Amsat Fox Telemetry Analysis Tool” will pop up. Select Continue to choose the default location for your directory. Select Yes a number of times to install the spacecraft files. Since this is test software, you may get some error messages.  Just select OK to the error message. In a minute, the FoxTelem application will load.



Now, download all the CubeSat Simulator spacecraft files from the Github Directory https://github.com/alanbjohnston/CubeSatSim/tree/fox/spacecraft  that correspond to the version of FoxTelem that you are running.  You can do this by opening the particular file, then right click on the Raw button and select Save Link As... and save them in the spacecraft folder of your FoxTelem software folder. Make sure you don't change the filenames or add a .txt to the end of any of them - that will generate errors in FoxTelem.  

In FoxTelem, select the menu Spacecraft/Add then select the CubeSat Simulator .MASTER files that you downloaded.  You should then see a CubeSatSim-FSK tab and a CubeSatSim-BPSK tab - this is because we use different Fox ids for the two different telemetry modes.  The FSK mode emulates Fox-1A, 1B, 1C, and 1D, while the BPSK mode emulates Fox-1E and HuskySat-1.

In the Input tab, select RTL SDR with FSK DUV selected and IQ button (you will need to have your RTL-SDR plugged into a USB port). 

Set the Center Frequency as 434900 and then click Start.

Drag the bottom of the FoxTelem window down and the FFT spectrum plot window will appear.  You should see a telemetry signal from your CubeSat Simulator.

Watch for Frames and Payloads counts to increment in bottom right corner of window.

Click on the CubeSatSim-FSK tab.  

At the top right, you should see Telemetry Payloads Decoded showing the number of payloads you have decoded.

Click on the Computer Temperature value to see a real-time graph.

The time axis shows the Uptime, the time in seconds since the Raspberry Pi was last rebooted, and the Resets, a count of the number of times the software has been run on the Pi.

In the Input tab, click Stop.  Click yes to the popup asking if you want to Stop decoding while pass in progress.

Select BPSK then click Start.

Watch for Frames and Payloads counts to increase in bottom left corner of window.

Click on the CubeSatSim-BPSK tab.  If it isn't already checked at the bottom, click on the "Display Raw Values" box.  At a minimum, you should see a non-zero value under Computer Temperature (if you divide by 10, you will get the Raspberry Pi CUP temperature in degrees C).

Click on the value to see a real-time graph.

# Web SDR Ground Station using OpenWebRX

You can also use a Web SDR Ground Station so that others can connect to your SDR using just a web browser and can monitor and decode the telemetry as if the ground station was running on their PC.  Note that this works well for AFSK telemetry, works OK for BPSK telemetry, but currently does not work at all for decoding DUV FSK telemetry (probably due to low pass filtering of the audio output).

Here are the steps:

Boot up an Ubuntu PC.  For example, if you have windows and a USB memory stick, you can create a bootable device to run or install Ubuntu https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows

Open a Terminal Window.  (At bottom left corner, click on Show Applications button then type terminal in search box at the top.

You will need to type `y` to confirm install of packages.

You may be prompted for the password.

Copy and paste these commands into the terminal window:

`sudo apt install python`

`sudo apt-get install build-essential git libfftw3-dev cmake libusb-1.0-0-dev`

`sudo apt install git`

`git clone git://git.osmocom.org/rtl-sdr.git`

`sudo apt-get install libusb-1.0-0-dev`

`cd rtl-sdr/`

`mkdir build`

`cd build`

`cmake ../ -DINSTALL_UDEV_RULES=ON`

`make`

`sudo make install`

`sudo ldconfig`

`cd ../..`

`sudo bash -c 'echo -e "\n# for RTL-SDR:\nblacklist dvb_usb_rtl28xxu\n" >> /etc/modprobe.d/blacklist.conf'`

`sudo update-initramfs -u` 

`sudo rmmod dvb_usb_rtl28xxu `

`git clone https://github.com/simonyiszk/openwebrx.git`

`git clone https://github.com/simonyiszk/csdr.git`

`cd csdr`

`sudo apt-get install  libfftw3-dev`

`sudo apt-get install g++`

`make`

`sudo make install`

`cd  ../openwebrx`

`cp ../CubeSatSim/groundstation/config_webrx.py .`

`sudo ./openwebrx.py`


These steps are from [OpenWebRX https://sdr.hu/openwebrx](https://sdr.hu/openwebrx) .

Back to the [CubeSat Simulator Wiki Home](Home)
