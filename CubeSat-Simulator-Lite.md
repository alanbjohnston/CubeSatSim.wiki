If you don't have the time or the money to build a CubeSat Simulator with real telemetry, you could build a CubeSat Simulator Lite.

Actually, if you have a Raspberry Pi (any model), there's nothing to build - you just need to download some software and install an antenna on one of the GPIO pins and you can receive simulated telemetry on any FM radio.

Here's the instructions. On your Raspberry Pi, run:

`sudo apt-get install git`

Answer 'y' if prompted `Do you want to continue? [Y/n]` to install git.

`git clone https://github.com/alanbjohnston/CubeSatSim.git`

`cd CubeSatSim`

`sudo apt-get install libsndfile1-dev`

Answer 'y' if prompted `Do you want to continue? [Y/n]` to install the library.

`git clone https://github.com/ChristopheJacquet/PiFmRds.git`

`cd PiFmRds/src `

`make`

`cd ../../`


Then, to start the FM transmitter, run:

`sudo ./PiFmRds/src/pi_fm_rds -audio wav/cw.wav`

or

`sudo ./PiFmRds/src/pi_fm_rds -audio wav/afsk.wav`

Tune to 107.9 MHz on any FM receiver and you will receive recorded telemetry from the CubeSat Simulator!

Note: if you have a station on 107.9 (as I do here), then pick an open frequency (for example, 107.5 MHz), and run:

`sudo ./PiFmRds/src/pi_fm_rds -audio wav/cw.wav -freq 107.5`