# Windows installation steps for sdrpp for the RTL-SDR USB dongle

1. Download Zadig: [https://github.com/pbatard/libwdi/releases/download/v1.4.1/zadig-2.7.exe](https://github.com/pbatard/libwdi/releases/download/v1.4.1/zadig-2.7.exe)

2. You will need to have an RTL-SDR USB dongle to plug in to do the next two steps. Run Zadig.  Do not click randomly in this application or things might stop working on your computer!  Look for the digits `2838` in the `USB ID` field.  If you see this, go to the next step.  If not, go under `Options` and make sure `List All Devices` is checked. If you still don't see the digits `2838` in the `USB ID` field, in the dropdown menu, select `Bulk-In, Interface (Interface 0)`.  Now you should see the digits `2838` in the `USB ID` field. 

<img width="425" alt="image" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/359774c4-450d-4047-812f-ac1d54c3badf">

3. Look at the field to the right of the green arrow.  It should say `WinUSB`.  If it does, click once the `Replace Driver` button and wait 30 seconds.  You may get a warning from Windows.  Once it is done, the button will change to `Reinstall Driver` You can close Zadig as you no longer need it.

<img width="431" alt="Zadig after driver is installed" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/f1afc3b3-112a-4626-a9a8-145b62290806">
 
4. Download the SDR++ (sdrpp) application [https://github.com/AlexandreRouma/SDRPlusPlus/releases/download/1.0.4/sdrpp_windows_x64.zip](https://github.com/AlexandreRouma/SDRPlusPlus/releases/download/1.0.4/sdrpp_windows_x64.zip))

5. Unzip the files of the sdrpp_windows_x64.zip file

6. Download and copy this file into the sdrpp_windows_x64 folder [frequency_manager_config.json](https://github.com/alanbjohnston/CubeSatSim/files/14655134/frequency_manager_config.json)

Download [frequency_manager_config.json](https://raw.githubusercontent.com/alanbjohnston/CubeSatSim/refs/heads/master/groundstation/frequency_manager_config.json)


7. Run the SDR++ (sdrpp) application

8. In the Source menu, it says `Airspy`.  Use the dropdown menu to select `RTL-SDR` or `RTL-SDR USB`

<img width="568" alt="SDR++ with Source and Play highlighted" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/1552cdfd-edb8-48b2-94d7-4d0d7350d7a2">

9. Click on the Play button (triangle button at the top left).  You should hear static and see movement in the waterfall.  if you have any kind of antenna plugged into the RTL-SDR, you should see some FM stations.

10. Move the Gain slider to about three quarters - the field is the unlabeled row with a number (probably 0.0) beneath the `PPM Correction` field.  The FM signals should get much bigger.

<img width="569" alt="SDR++ showing Gain slider" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/ba61bf4f-283c-41dc-9673-c647fcd302c7">

11. Check the box `IQ Correction`

<img width="569" alt="image" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/882bb84c-4ed4-4f3f-a0cc-a30764feb793">

12. Set the frequency to 434.9 MHz (`434.900.000` is the displayed value in Hz) and the mode to `NFM` and you should see and hear your CubeSatSim if it is transmitting.  You can use the top vertical `Zoom` slider on the right side of the screen to zoom in.  Click to center the signal.

<img width="569" alt="SDR++ showing Zoom slider" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/580049ea-d5dd-4db5-8e97-0a5ab460ab3a">

Adjust the Max and Min sliders on the right side of the screen so the background is blue

<img width="571" alt="SDR++ showing Max and Min sliders" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/e0982437-1c29-4f6d-9f77-6156ac88579a">

13. Scroll down on the left side to find the `Frequency Manager`.  You will see various frequencies listed.  If you double click on them, it will tune this frequency and set the correct mode.  For example, clicking on NOAA PHL will tune the National Weather Service broadcast:

<img width="572" alt="SDR++ showing NOAA PHL tuned using Frequency Manager" src="https://github.com/alanbjohnston/CubeSatSim/assets/25288070/7eb164a0-cb8a-4c2f-93b4-bf59685185fa">
