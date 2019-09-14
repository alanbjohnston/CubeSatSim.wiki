This section has the steps for the experimental rpitx transmitter/filter board.
These steps assume that you have configured Raspbian and installed the MoPower UPS V2 software.


When logged into the Pi type:

`cd`

`git clone http://github.com/alanbjohnston/CubeSatSim.git`

`cd CubeSatSim`

`git checkout aprs-rpitx`

Edit the file afsk/main.c to include your ham radio callsign.  For example, using the nano editor, type:

`nano afsk/main.c`

Then use the down arrow to find the line `#define CALLSIGN "" // Put your callsign here!`  position the cursor inside the double quotes `""` and enter your callsign as a string.  Press Ctrl-X then type `y` then hit Enter to save the file and exit the editor.  

Compile the code by typing

`make rebuild`

Follow these steps to install DireWolf.

`sudo apt-get install libasound2-dev`

`cd ~/CubeSatSim`

`git clone https://www.github.com/wb2osz/direwolf`

`cd direwolf`

`make -j`

(takes a while)

`sudo make install`

`make install-rpi`

Install rpitx by typing

`cd ~/CubeSatSim`

`git clone https://github.com/F5OEO/rpitx.git`

`cd rpitx`

`./install.sh`

(Takes a while).  It will prompt you if you want to modify /boot/config.txt file.  Type a `y` and the script will complete.

`sudo reboot now`

After rebooting, type:

`cd CubeSatSim`

`./radioafsk`



