These instructions are adapted from http://zr6aic.blogspot.com/search/label/Repeater

First make sure your Raspbian is fully up to date:

sudo apt-get update
sudo apt-get upgrade

Note: these instructions have been tested with Raspbian Stretch on a Pi 3B - they have not been tested with Buster.  I don't think the Pi 4B works with rpitx yet.

sudo apt-get install rtl-sdr

Plug in your RTL-SDR into your Pi and test it:

rtl_test

If you don't get an error then you are working with RTL-SDR.  Hit Ctrl-C to exit.

Now install rpitx

git clone https://github.com/F5OEO/rpitx.git

cd rpitx

./install.sh

(Takes a while). It will prompt you if you want to modify /boot/config.txt file. Type a y and the script will complete.

sudo reboot now

After rebooting, type:

cd rpitx

If you have built a Transmitter/Filter Board with a Band Pass Filter at 433 MHz, then you can test out the transmitter by typing:

(while true; do cat sampleaudio.wav; done) | csdr convert_i16_f | csdr gain_ff 7000 | csdr convert_f_samplerf 20833 | sudo ./rpitx -i- -m RF -f 434.9e3

If you tune to 434.900 MHz NFM, you should hear the Gettysburg Address being read.  Hit Ctrl-C to exit.

Now, you can put both of these together with this command:

sudo rtl_fm -s 48000 -g 0 -l 0 -M fm -f 146550000 | csdr convert_i16_f | csdr gain_ff 12000 | csdr convert_f_samplerf 20330 | sudo ./rpitx -i- -m RF -f 434.9e3

You should see the FM carrier at 434.900 MHz.  If you transmit FM on 146.550 MHz, you should hear it repeated at 434.900 MHz.

If you don't, then test out the two parts separately.

To test the receiver, type this:

sudo rtl_fm -s 48000 -g 0 -l 3 -M fm -f 146550000

This sets the squelch level to 3 (-l 3).  When you transmit on 146.550 MHz, you should get a bunch of gibberish on the screen.  It should stop when you stop transmitting.  If you get this, then your receiver is working.  If you don't, then maybe your antenna on the RTL-SDR isn't working, or your transmitter isn't on the right frequency.

If that works, test again your transmitter:

sudo ./rpitx -i- -m RF -f 434.9e3

You should hear the carrier at 434.900 MHz.

Then put both commands together to get the repeater working:

sudo rtl_fm -s 48000 -g 0 -l 0 -M fm -f 146550000 | csdr convert_i16_f | csdr gain_ff 12000 | csdr convert_f_samplerf 20330 | sudo ./rpitx -i- -m RF -f 434.9e3



