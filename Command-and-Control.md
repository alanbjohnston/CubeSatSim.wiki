The Beta v1.3.2 CubeSatSim can support DTMF and APRS packet command and control by running Direwolf on the Pi Zero.

This is built into the latest beta release, but it needs some extra hardware:

* USB sound card that plugs into the Pi Zero
* OTG cable that plugs into the micro USB on the Pi Zero and the sound card plugs into it
* 3.5mm connector (just like the RBF) which has two wires that connect to the GPIO header on the Solar PCB.

The v1.3.2.3 STEM Payload PCB also has a 2.5mm jack for the audio signal. To use this, this additional part is needed:

* 2.5mm to 3.5mm jumper

When these are connected, Command and Control can be turned on by using the Pi Zero command:

      CubeSatSim/config -T

This will default to the Carrier (squelch) command and control.  To select the DTMF or APRS command and control, use this command:

     CubeSatSim/config -d

Note that if no USB sound card is detected, this mode will not run.

Once running, you can check the Command and Control logs with:

     CubeSatSim/log -c

DTMF commands are sent by transmitting (pressing and holding the PTT) on the RX frequency, then pressing a number (1 - 5 for the five modes) and then '#' - you will hear two tones transmitted.  For APRS packet commands, anywhere in the packet should be the message Mode=x where x is either a, f, b, s, m for the five modes, or o to turn telemetry on or off.

Here are the commands:

     To select APRS mode, transmit DTMF `1#` or `Mode=a`
     To select FSK mode, transmit DTMF `2#` or `Mode=f`
     To select BPSK mode, transmit DTMF `3#` or `Mode=b`
     To select SSTV mode, transmit DTMF `4#` or `Mode=s`
     To select CW mode, transmit DTMF `5#` or `Mode=m`
     To turn transmission of telemetry on or off, transmit DTMF `10#` or `Mode=o` where o is the Letter O.

One way to transmit packet command and control is to use Quan Sheng with updated firmware.

Direwolf C&C Mode:

In Direwolf mode (set by CubeSatSim/config -d), if a USB Sound Card is plugged in, that will be used.  If no USB Sound Card is plugged in, an RTL-SDR will be used if plugged in.  If no RTL-SDR, then there will be no command and control.

To see the Command and Control log, type:

CubeSatSim/log -c

Mode changes:

Now, only mode changes will only cause a reboot if reboot is necessary.  Usually this means if changing from FSK or BPSK to a an FM mode (APRS, SSTV, CW).  Otherwise, only a shorter restart is needed.

You should only hear the CW ID on boot.  You shouldn't hear it for mode changes or beacon on/off.

Beacon on/off:

Using the command CubeSatSim/config -o you can turn the beacon transmission on or off. SSTV and FSK have the fastest on/off cycle of just a few seconds.  Sometimes there are delays with APRS and CW modes.  BPSK typically transmits just a carrier for a few seconds, so it seems longer.  

You can turn beacon on/off using an APRS packet with MODE=o where o is the lower case letter O.  You can also do it with DTMF by 10#.  I want to reserve modes 6-9 for additional telemetry modes, such as FunCube mode, etc so the numbers will line up with the pushbutton.  This is why this is 10 instead of 6.

New Transmit Commands Mode:

You can set the new Transmit Commands Mode with the command CubeSatSim/config -n  The CubeSatSim will not transmit any telemetry in this mode and the green LED will be out (sometimes it turns on - this is a bug).  In this mode, changing modes either using the push button or by typing config commands will not change the mode, but will instead transmit the Command and Control message.  The default is APRS, but you can use CubeSatSim/config -D to select DTMF mode which will transmit DTMF instead of APRS.  Note that right now, a v1.2 CubeSatSim (or Lite) will transmit the APRS command, but it doesn't seem strong enough to be received by a v1.3 CubeSatSim.  

The blue Transmit LED will go on when a command is being transmitted, and the green LED will blink for a moment.  Beacon on/off with CubeSatSim/config -o also will transmit the command for this.

Note that receiving commands via command and control is still enabled, but a received command will cause the CubeSatSim to retransmit that command.  So in theory, if the transmit and receive frequencies were set correctly, you could chain 3 or more CubeSatSim so that commands were relayed until the last one acted upon it.  You could also have multiple CubeSatSims listening on the same frequency, so one command transmitted could cause multiple CubeSatSims to change mode or turn a beacon on or off.

To exit, Transmit Commands Mode, use  CubeSatSim/config -n again and it will switch back to FSK mode.

New Repeater Mode:

You can set the new Transmit Commands Mode with the command CubeSatSim/config -e  The CubeSatSim won't transmit telemetry, and the green LED will be out.  But if the squelch is broken on the receive frequency, the FM signal received will be transmitted on the transmit frequency.  The blue Transmit LED will illuminate when this is happening.  If the squelch drops for 2 seconds, the transmission will stop until the next time transmit is received.  This doesn't yet work - I probably don't have the levels or format set correctly.  But you can see how this mode will work.  It doesn't yet work with the RTL-SDR since I will need to manually do squelch detection.

Command and control isn't active with Repeater Mode.

To exit repeater mode, just switch to another mode using CubeSatSim/config

### Microphone Level Set:

You can change the microphone record level by typing:

CubeSatSim/config -L

And then entering 50 for 50%.  Note recommended value is around 45.

