# Windows installation steps for sdrpp for the RTL-SDR USB dongle

1. Download Zadig: [https://github.com/pbatard/libwdi/releases/download/v1.4.1/zadig-2.7.exe](https://github.com/pbatard/libwdi/releases/download/v1.4.1/zadig-2.7.exe)

2. Follow the Zadig instructions here (steps 6 - 11 only): [https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/)  You will need to have an RTL-SDR dongle to plug in at the appropriate step.

3. Download SDR++  [https://github.com/AlexandreRouma/SDRPlusPlus/releases/download/1.0.4/sdrpp_windows_x64.zip](https://github.com/AlexandreRouma/SDRPlusPlus/releases/download/1.0.4/sdrpp_windows_x64.zip))

4. Unzip the sdrpp_windows_x64.zip file

Download and copy this file into the sdrpp_windows_x64 folder [frequency_manager_config.json](https://github.com/alanbjohnston/CubeSatSim/files/14655134/frequency_manager_config.json)

5. Run sdrpp application

6. In the Sources menu,

 it says "Airspy".  Use the drop down menu to select "RTL-SDR"

7. Click on the Play button (triangle at the top left).  You should hear static and see movement in the waterfall.  if you have any kind of antenna plugged into the RTL-SDR, you should see some FM stations.

8. Move the Gain slider to about three quarters - the FM signals should get much bigger.

9. Set the frequency to 434.9 MHz and the mode to NFM and you should see and hear your CubeSatSim if it is transmitting.  You can use the top slider on the right side of the screen to zoom in.  Click to center the signal.

10. Scroll down on the left side to find the Frequency Manager.  You will see various frequencies listed.  If you double click on them, it will tune this frequency and set the correct mode.