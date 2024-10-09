This is the Command and Control Quick Start Guide (QSG) for the CubeSatSim

Note: to do Command and Control, you need to have a v1.3.2 or v2.0 CubeSatSim with the USB soundcard.  For details on how to wire and install it, see [Command and Control](Command-and-Control)

Satellite Command and Control refers to the ability to connect, usually over radio, with a satellite and upload commands, settings, schedule operations and experiments, and other functions. For demonstrations, the CubeSatSim has a pushbutton that can be used to change modes or shut down.

The Beta v1.3.2 CubeSatSim can now support radio Command and Control using a FM transmitter in the UHF band, sending either a carrier signal, or DTMF tones or APRS packets.

Carrier (or squelch) Command and Control does not require any additional hardware, as it uses the squelch pin on the FM transceiver to detect a command.

### Turning Command and Control On and Off

By default, Command and Control is OFF on the CubeSatSim.  There are two ways to turn it on or off:

- Using the pushbutton - press and hold the pushbutton until it goes through its full sequence: a series of short blinks, some longer blinks, then some even longer blinks.  At this point, you can release the pushbutton.  This will toggle the state.  That is, if Command and Control was On, it will turn off.  If it was off, it will turn on.
- Using a command line on your Pi Zero 2. You will need to log into your Pi Zero 2, such as with ssh, and then type the command `CubeSatSim/config -T` and then follow the prompts to turn it on or off.

### Command and Control Modes

When turned on, Command and Control has three modes:

- Carrier Command and Control.  In this mode, the 

