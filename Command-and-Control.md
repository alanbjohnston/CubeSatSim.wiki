The Beta v1.3.2 CubeSatSim can support DTMF and APRS packet command and control by running Direwolf on the Pi Zero.

This is built into the latest beta release, but it needs some extra hardware:

* USB sound card that plugs into the Pi Zero https://www.amazon.com/dp/B00IRVQ0F8/
* OTG cable that plugs into the micro USB on the Pi Zero and the sound card plugs into it https://www.amazon.com/dp/B0BX9FSCFH/
* 2.5mm to 3.5mm jumper https://www.amazon.com/dp/B07QLFNKTF/

The 2.5mm jumper plugs into J13 on the v1.3.2.3 STEM Payload board.  If you have an earlier version of the PCB, you can still add this capability with a 3.5mm plug soldered onto the Solar PCB.

![usb](https://github.com/user-attachments/assets/54682b43-3eac-4350-b093-1a3493e32abf)

Plug the USB sound card into the USB side of the OTG cable.  Plug the 3.5mm side of the jumper cable into the Microphone connector (pink connector).  Plug the micro USB side of the OTG cable into the Pi Zero micro USB connector (NOT the Power micro USB connector!)

![pi zero plugged in](https://github.com/user-attachments/assets/ff238068-7783-4aaa-b4b9-cb7df44bf043)

Plug the 2.5mm side of the jumper cable into the jack on the STEM Payload PCB:

![plugged into pcb](https://github.com/user-attachments/assets/88c4c5ae-c4c8-45dc-9c2c-101f13b96378)

You will likely need to update your CubeSatSim software on the Pi Zero to the latest version by logging and typing this command:

      CubeSatSim/update

Command and Control is off by default.  It can be turned on by using the Pi Zero command:

      CubeSatSim/config -T

This will default to the Carrier (squelch) command and control.  Any carrier signal at the receive frequency (set by the CubeSatSim/config -F command) will result in the CubeSatSim switching to the next mode (e.g. mode 2 will change to mode 3).  Here is the sequence:

APRS -> FSK -> BPSK -> SSTV -> CW -> APRS

IMPORTANT NOTE: Command and Control messages can only be received when the CubeSatSim is not transmitting FM.  Here's what that means for these modes:

APRS, SSTV, and CW modes: if the blue transmit LED is on or you can hear the signal on a radio, 
FSK or BPSK modes: since these modes aren't FM, 

To change to the DTMF or APRS command and control, use this command:

     CubeSatSim/config -d

Note that if no USB sound card is detected, this mode will not run unless an RTL-SDR dongle is plugged into the Pi Zero.

Once running, you can check the Command and Control logs with this command:

     CubeSatSim/log -c

### DTMF Commands

DTMF commands are sent by transmitting (pressing and holding the PTT on your radio) on the RX frequency, then pressing a number (1 - 5 for the five modes) and then '#' - you will hear two tones transmitted.  

    To select APRS mode, transmit DTMF 1#

     To select FSK mode, transmit DTMF 2#

     To select BPSK mode, transmit DTMF 3#

     To select SSTV mode, transmit DTMF 4#

     To select CW mode, transmit DTMF 5#

     To turn transmission of telemetry on or off, transmit DTMF 10#

### APRS Commands

For APRS packet commands, anywhere in the packet should be the message Mode=x where x is either a, f, b, s, m for the five modes, or o to turn telemetry on or off.

Here are the APRS commands:

     To select APRS mode, transmit an APRS packet with `Mode=a` somewhere in it

     To select FSK mode, transmit an APRS packet with `Mode=f` somewhere in it

     To select BPSK mode, transmit an APRS packet with  `Mode=b` somewhere in it

     To select SSTV mode, transmit an APRS packet with  `Mode=s` somewhere in it

     To select CW mode, transmit an APRS packet with  `Mode=m` somewhere in it

     To turn transmission of telemetry on or off, transmit an APRS packet with `Mode=o` somewhere in it where o is the Letter O.

One way to transmit packet command and control is to use Quan Sheng with updated firmware.

### Direwolf C&C Mode:

In Direwolf mode (set by CubeSatSim/config -d), if a USB Sound Card is plugged in, that will be used.  If no USB Sound Card is plugged in, an RTL-SDR will be used if plugged in.  If no RTL-SDR, then there will be no command and control.

To see the Command and Control log, type:

     CubeSatSim/log -c

### Transmit Beacon on/off:

Using the command CubeSatSim/config -o you can turn the beacon transmission on or off. SSTV and FSK have the fastest on/off cycle of just a few seconds.  Sometimes there are delays with APRS and CW modes.  BPSK typically transmits just a carrier for a few seconds, so it seems longer.  

You can turn beacon on/off using an APRS packet with MODE=o where o is the lower case letter O.  You can also do it with DTMF by 10#.  I want to reserve modes 6-9 for additional telemetry modes, such as FunCube mode, etc so the numbers will line up with the pushbutton.  This is why this is 10 instead of 6.

### Transmit Commands Mode:

You can set the new Transmit Commands Mode with the command CubeSatSim/config -n  The CubeSatSim will not transmit any telemetry in this mode and the green LED will be out (sometimes it turns on - this is a bug).  In this mode, changing modes either using the push button or by typing config commands will not change the mode, but will instead transmit the Command and Control message.  The default is APRS, but you can use CubeSatSim/config -D to select DTMF mode which will transmit DTMF instead of APRS.  Note that right now, a v1.2 CubeSatSim (or Lite) will transmit the APRS command, but it doesn't seem strong enough to be received by a v1.3 CubeSatSim.  

The blue Transmit LED will go on when a command is being transmitted, and the green LED will blink for a moment.  Beacon on/off with CubeSatSim/config -o also will transmit the command for this.

Note that receiving commands via command and control is still enabled, but a received command will cause the CubeSatSim to retransmit that command.  So in theory, if the transmit and receive frequencies were set correctly, you could chain 3 or more CubeSatSim so that commands were relayed until the last one acted upon it.  You could also have multiple CubeSatSims listening on the same frequency, so one command transmitted could cause multiple CubeSatSims to change mode or turn a beacon on or off.

To exit, Transmit Commands Mode, use  CubeSatSim/config -n again and it will switch back to FSK mode.

The default for transmitting commands is in APRS, but it can be set to DTMF instead using this command:

     CubeSatSim/config -D

Now you will hear DTMF instead of APRS being transmitted.

### Microphone Level Set:

You can change the microphone record level by typing:

CubeSatSim/config -L

And then entering 50 for 50%.  Note recommended value is around 45.

