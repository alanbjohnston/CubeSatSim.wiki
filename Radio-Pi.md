# ARISS Radio Pi

The ARISS (Amateur Radio on the International Space Station) Radio Pi is a software image for a Raspberry Pi computer that has various radio and satellite software pre-installed.

It is in Beta testing right now, but you can download a test image here and write it to a 16GB micro SD card or larger.

http://cubesatsim.org/ariss-radio-pi.iso.gz

The username is pi and the password is raspberry.  The image has the following software pre-installed:

The Radio Pi has the following software pre-installed, as well as drivers for the low-cost RTL-SDR USB dongle:

* OpenWebRX, a Web SDR that allows access to the RTL-SDR using any web browser – no software install required!  It covers 500 kHZ to 1.2 GHz including the amateur radio bands, short wave bands, and selected VHF and UHF bands.  It supports FM, AM, SSB demodulation, and also many digital modes including APRS, FT8, and WSPR.
* CubicSDR, a nice SDR application that runs on the Raspberry Pi.  This is great for tuning in broadcast FM radio stations or tuning specific signals using the RTL-SDR.
* RTL-TCP, an application that streams the RTL-SDR signal over a network, allowing  you to run any SDR application that supports RTL-TCP access.
* FoxTelem, AMSAT’s satellite telemetry decoding and uploading software.  This allows for tracking an analyzing telemetry from any of the AMSAT Fox-1 satellites, HuskySat-1, or even the CubeSatSim,
* Gpredict, tracking software that is pre-configured for common amateur radio satellites including AMSAT CubeSats.

In the future, the ARISS Radio Pi will also be pre-configured for receiving SSTV images from the ISS. 

Here are some videos that introduce the ARISS Radio Pi and how to use it:

https://www.youtube.com/playlist?list=PL-pgyk1pc4_P2wv84pcIsDarCyM4_H9ni



