If you upgrade your software to the [latest version v2.3](https://github.com/alanbjohnston/CubeSatSim/releases), you can try out the new PacSat mode on your CubeSatSim or CubeSatSim Lite. Here is a video on [how to upgrade your CubeSatSim to version v2.3](https://youtu.be/PGjxc0jiAaA).

Here is a video showing how to use a [CubeSatSim in PacSat Satellite mode](https://youtu.be/hmpmdu-5V80).

Here is a video showing how to use a [CubeSatSim as a transmitting Pacsat Ground Station](https://youtu.be/KU8MmvihSJQ).

# New PacSat Mode

There is a new CubeSatSim mode called PacSat, mode 8.  PacSat is short for Packet Satellite, and is a type of amateur radio digital store-and-forward satellite that has been around for decades. Early PacSats include PacSat AO-16 launched in 1990 and AO-51 Echo launched in 2004 and MIR-Sat 1 MO-112 launched in 2021. The most recent operational PacSat was FalconSAT-3 or FO-62 launched in 2007 and re-entered in 2023.  AMSAT is currently building a PacSat which will hopefully launch in the future.  In the meantime, you can try out this mode using the v2 CubeSatSim hardware and the latest v2.3 software.  

The CubeSat PacSat mode is known as the PacSatSim, and uses 1200 bps AFSK transmissions. A PacSat system has two components: a satellite and a ground station.  The satellite functions as a file store and forward file server, like an old fashioned Bulletin Board Service (BBS).  Using the ground station, users can get a directory of files, and download and upload files to the satellite.  In this way, contacts can be made across the globe using this store-and-forward approach of exchanging messages.

There are other digital satellites in orbit right now known as Digipeaters or Digital Packet Repeaters. Here's is a list: https://www.amsat.org/live-digipeater-satellites/ A PacSat is different than a Digipeater since a Digipeater immediately repeats the packet and does not store it or keep a directory of packets received. The CubeSatSim in PacSat mode will also act as a Digipeater.

Here is a [video of Chris Thompson VE2TCP/G0KLA](https://youtu.be/uI10BB8Rpzk?si=-CTJZNmDc7Alu856&t=1144) demoing the PacSat Ground Station at the 2023 AMSAT Space Symposium.

# CubeSatSim PacSat

A CubeSatSim can act as the PacSat satellite or the PacSat Ground Station.  The PacSat satellite transmits telemetry APRS packets as well as allocating a download queue known as a PacSat Broadcast (PB) to users.  A typical exchange begins with a ground station requesting a directory fill (DIR) from the PacSat which is a list of files that are available.  With this list downloaded, the ground station can request a specific file fill (FILE), or upload new files.  After a file or message has been downloaded, the user can reply or comment and upload that message to the PacSat.

The PacSat code used by the CubeSatSim is developed by Chris Thompson VE2TCP/G0KLA of FoxTelem fame.  His PacSat Ground Station looks similar to FoxTelem, and is open source Java code which can run on Linux, Windows, or Mac computers. Unlike FoxTelem, which is just a receiver of telemetry, the PacSat Ground Station receives and transmits.  If run on a CubeSatSim or a CubeSatSim Lite, it utilizes the FM transceiver board, or, in low power Safe mode, the rpitx software transmitter. It can also work with a FM radio transceiver using audio in, audio out, and Push To Talk (PTT) or VOX for transmit control.  The easiest way to do this is to have two CubeSatSims, or a CubeSatSim and a Lite, or two Lites.

A CubeSatSim will transmit on 434.9 MHz and receive on 435 MHz by default.  But to have a pair of them act as a PacSat and a PacSat Ground Station, they have to have their transmit and receive frequencies opposite of each other.  Typically, I will leave the PacSat transmitting at 434.9 MHz but change the PacSat Ground Station to transmit at 435 MHz.  The CubeSatSim PacSat operates in half-duplex, so in theory they could receive and transmit on the same frequency, but having them on different frequencies makes it much easier to see the interaction between them.

Chris Thompson's PacSat Page has lots of information about PacSat and the AX.25 protocols used to implement it https://www.g0kla.com/pacsat/

This excellent document by Laura Halliday details the [PacSat protocol and the FTL0 protocol operation](https://www.qsl.net/ve7ldh/pbftl0.pdf).

# Running the PacSat 

To try out the PacSat mode, you need to be running the latest software v2.3 on your CubeSatSim or CubeSatSim Lite.

Here is a Raspberry Pi Bookworm Disk Image which you can use with balenaEtcher to write to your 16GB or larger micro SD card: [cubesatsim.iso.zip](https://drive.google.com/file/d/1WsxXmAYmk9CNC11_IqdalMZozzBM8pWW/view?usp=drivesdk)

You can also use these commands to update your software if your Pi Zero 2 is connected to the internet:

       cd
       cd CubeSatSim
       git pull
       ./update
       CubeSatSim/config -G

You might need to run the update command more than once and reboot. There is a chance that this update might fail in which case you will need to reinstall the software from scratch, or start from a v2.2 Disk image and run the update commands.

After a reboot, you should see APRS packets transmitted at 434.9 MHz (or at a different frequency if you modified it using the `CubeSatSim/config -F` command) about every 10 seconds or so.

Here's what they will look like in Direwolf:

<img width="961" height="490" alt="Screenshot 2026-03-21 at 12 26 50 AM" src="https://github.com/user-attachments/assets/e7e5dc47-9ebc-4c8d-bd5e-9359be635940" />

Here's how it looks in the WebSDR OpenWebRX:

<img width="815" height="498" alt="Screenshot 2026-09-17 at 11 05 02 AM" src="https://github.com/user-attachments/assets/d5f463f4-fc5e-470e-add5-2790434d2f23" />

If you didn't set your callsign during installation or using the `CubeSatSim/config -c` command, the callsign will just be AMSAT.  Direwolf tries to interpret them as APRS packets, so it gives errors and unknown messages, but that's fine.

## PacSat Packets

You will see three types of packets transmitted by the CubeSatSim PacSat.  

* `PBLIST` packets list the status of the PacSat Broadcast or PB.  The PB indicates who is currently able to request files to be broadcast or downloaded.  The default is `PB Empty` which means anyone can request the PB. 

* `BBSTAT` packets indicate the status of the PacSat Broadcast. The default is `Open` which indicates that uplink is available.  The CubeSatSim has only one uplink frequency, so it will only ever say `Open A`. Real PacSats can have multiple uplinks so you might see that A, B, and C are open. 

* `TLM1` packets are telemetry packets and contain a binary data block with the same information as is displayed in FoxTelem FSK or BPSK.

`PBLIST` and `BBSTAT` packets are sent about every 30 seconds, while `TLM1` packets are sent every 10 seconds.

To see other packets, you will need a PacSat Ground Station capable of transmitting request packets.

# PacSat Ground Station on the CubeSatSim

There are two options for the PacSat Ground Station.  One is to use a CubeSatSim or CubeSatSim Lite.  You will need to run the Ground Station in the Desktop GUI, so you will either need to plug an HDMI monitor into your Pi Zero 2, or use VNC over your WiFi network to access the GUI.

The other option is to run the latest [FIABv4 (Fox-in-a-Box version 4) Ground Station image which has the PacSat Ground Station installed](FIABv4-Beta). Note that this is a receive-only ground station that uses the RTL-SDR to receive packets.  You won't be able to request the directory or download files.
 
The PacSat Ground Station software is included in the latest CubeSatSim software release. However, it must be run in the Desktop GUI, not the command line.  If you have used the downloaded disk image, your Pi Zero 2 will already boot to the Desktop GUI.  If it does not, you can configure your Pi Zero 2 to boot to the Desktop GUI by running `raspi-config` by typing this command:

       sudo raspi-config

Use the up/down arrows and the return key to select the `System Options`:

<img width="569" height="339" alt="Screenshot 2026-03-21 at 12 58 50 AM" src="https://github.com/user-attachments/assets/adcf45ac-5fc5-4513-8761-d793db1d9536" />

Then select `Boot / Auto Login`:

<img width="563" height="336" alt="Screenshot 2026-03-21 at 12 59 03 AM" src="https://github.com/user-attachments/assets/cb8cd7b6-bb48-4b56-aeec-becb9a434723" />

Then select either `Desktop` or `Desktop Autologin`:

<img width="564" height="338" alt="Screenshot 2026-03-21 at 12 59 17 AM" src="https://github.com/user-attachments/assets/9943b6bd-8c01-43fa-a3d1-2b7ec152391b" />

After exiting, select Yes to reboot and you will have the Desktop GUI running.  You can access it using the HDMI connector, mouse, and keyboard or remotely logging in from your PC or Mac using VNC (VNC Viewer by RealVNC is a free download).  

If you are using the latest disk image, you can use Raspberry Pi Connect https://connect.raspberrypi.com  To see if you can use this method, open a terminal window and type:

       rpi-connect on
       rpi-connect signin

If these commands give errors, it probably means you upgraded a Bullseye Pi OS micro SD card and won't be able to use this.  If you switch to the latest disk image, these commands will work and you can login.  See the Logging Into your Pi Quick Start Guide https://cubesatsim.org/qsg

Here's how the Desktop looks if you are running the latest software and the Pi OS Bookworm:

<img width="960" height="718" alt="Screenshot 2026-09-17 at 11 03 17 AM" src="https://github.com/user-attachments/assets/3929fd90-0fa7-4a0e-a040-d401d01cace7" />

Here's how the Desktop looks if you are running Pi OS Bullseye: 

<img width="1027" height="767" alt="Screenshot 2026-03-21 at 1 04 12 AM" src="https://github.com/user-attachments/assets/90e7b02c-70f5-47d8-9e7a-83a0f6bc3fa4" />

Double click on the PacSat icon and after a few seconds you will get a popup window:

<img width="958" height="718" alt="Screenshot 2026-09-17 at 9 54 29 AM" src="https://github.com/user-attachments/assets/a31e9186-f450-4e04-bb98-44d59cf0b809" />

You might get this popup:

<img width="530" height="117" alt="Screenshot 2026-09-17 at 11 29 45 AM" src="https://github.com/user-attachments/assets/ceca5f66-8d69-4bfe-bade-940cb984159b" />

If you do, select either `Execute` or `Execute in Terminal` option - either works fine. (You can get rid of this popup by opening the `File Manager` then open the `Edit` menu then `Preferences` and check the box `Don't ask options on launch executable file` then select `Close`)

Select the second option to `Configure PacSat Ground Station`

<img width="956" height="717" alt="Screenshot 2026-09-17 at 9 55 24 AM" src="https://github.com/user-attachments/assets/508c1ef7-5200-459c-83ef-54f9865ca382" />

In the menu, type a 3 to `Set Frequencies`

<img width="959" height="715" alt="Screenshot 2026-09-17 at 9 55 41 AM" src="https://github.com/user-attachments/assets/b08db5fb-5b47-4c68-aafb-1c986cf168f8" />

You should set the Ground Station to transmit on 435 MHz and receive on 434.9 MHz if your PacSat is using the default frequencies:

<img width="961" height="717" alt="Screenshot 2026-09-17 at 9 57 25 AM" src="https://github.com/user-attachments/assets/696a0ffa-ab4d-46be-83a1-b3234561c49f" />

Close this window and double click on the PacSat icon again and select the first option to `Run PacSat Ground Station` in the popup menu:

<img width="966" height="718" alt="Screenshot 2026-09-17 at 11 17 06 AM" src="https://github.com/user-attachments/assets/2c4be7c6-b523-4ab2-b2dc-a98180fc2b62" />

You will probably see a message saying that you need to reboot then the Raspberry Pi will reboot:

<img width="956" height="716" alt="Screenshot 2026-09-17 at 11 21 02 AM" src="https://github.com/user-attachments/assets/011b7076-29b7-4044-9069-2fb4d2a674f3" />

Once you have logged back in, you will need to double click on the PacSat icon again and select `Run PacSat Ground Station` but now it will run.

If you are running it for the first time, you may get this prompt to make a new directory file in a "New Directory" popup window.  Select OK to proceed.

<img width="587" height="140" alt="New_Directory_popup" src="https://github.com/user-attachments/assets/99c49708-ad71-4760-a2f1-a3a8436dcefb" />

When the ground station runs, you will see this window:

<img width="613" height="440" alt="Screenshot 2026-09-17 at 9 51 50 AM" src="https://github.com/user-attachments/assets/f1562a9a-6f98-48c4-8bde-8f811b7a87e5" />


Direwolf will be running in another terminal window - don't close it!  You can look at it to see the Direwolf log of packets sent and received.

## Setting Callsign and Latitude and Longitude

You can go under `File` menu then `Settings` and set your callsign.  You will also have to put in latitude and longitude or a grid square to save your changes when you select `Save`.

<img width="1024" height="729" alt="Screenshot 2026-03-21 at 1 40 31 AM" src="https://github.com/user-attachments/assets/2266d274-696d-426b-a23f-948d03918cd8" />

# PacSat Ground Station with Simulated PacSat Satellite

This is the simplest way to experience PacSat operation.  You only need one CubeSatSim or CubeSatSim Lite.  From the Desktop, double click on the PacSat icon on the Desktop, but select the `Run a Locally Simulated PacSat` option:

<img width="877" height="660" alt="Screenshot 2026-09-18 at 10 45 43 PM" src="https://github.com/user-attachments/assets/3e611c14-3ca9-4829-a0a6-2a54a0485eb6" />

You should see this after about 30 seconds:

<img width="684" height="511" alt="Screenshot 2026-09-18 at 11 34 53 PM" src="https://github.com/user-attachments/assets/482f28c8-2232-4bf2-a248-dec9ac90010c" />

If your Pi does not have a Pi Camera attached, you won't see a camera.jpg file.

One open terminal window will show the Direwolf log of the locally simulated PacSat packets.  Another open terminal window will show the Direwolf log of the PacSat Ground Station packets.  The packets are not sent over the radio, but instead looped back as audio.

The telemetry packet count at the bottom (Telem) should increase every 10 seconds or so.  If you select the `TLMP1` tab, you will see the telemetry data:

<img width="1025" height="732" alt="Screenshot 2026-03-21 at 12 33 56 PM" src="https://github.com/user-attachments/assets/f375449d-4035-434b-926c-9eac86afb449" />

If you click on the tiny down arrow near the list of data just above the `RESET` column, the list will go away and the whole window will display the latest telemetry data:

<img width="1023" height="733" alt="Screenshot 2026-03-21 at 12 34 17 PM" src="https://github.com/user-attachments/assets/d3a67c0d-1f36-4d6b-ae4d-6cfca79d4fc8" />

If you are using a CubeSatSim Lite, the telemetry data will be simulated (under `Computer Software`, it will say `Simulated Telemetry ON`.  If you are using a CubeSatSim, the telemetry data will be real (under `Computer Software`, it will say `Simulated Telemetry OFF`).

Just like in FoxTelem, you can double click on a telemetry value and generate a graph.  Once you have a graph, you can use the + icon to add a second field to see the two values graphed together.

If you select the `Directory` tab, you can download any of the files listed in the Directory.  Select the file in the list so it is highlighted, then select the `FILE` button to send a file fill request.  You will see `DL` (Download) and `FILE` packets, then the `Status` of the file will change to `PART` and then to `NEW` and `Holes` will show 0 with download percentage at 100%.

<img width="791" height="651" alt="Screenshot 2026-09-17 at 10 02 38 AM" src="https://github.com/user-attachments/assets/a8d413b3-c3b1-46ff-b332-42fb0c808ade" />

<img width="792" height="647" alt="Screenshot 2026-09-17 at 10 02 57 AM" src="https://github.com/user-attachments/assets/79d19ef8-75a5-487a-9db0-9019b97b7d0c" />

Now you can double click on it and view the file.  An alternative way to start downloading a file is to click on the file then click on button with the number `1` through `4` next to `Set Priority`. (`Set Priority 0` cancels any download.)

<img width="605" height="584" alt="Screenshot 2026-09-17 at 10 03 19 AM" src="https://github.com/user-attachments/assets/20cb1174-7a8d-4425-b970-10efaf010224" />

You can reply to this message by clicking the `Reply` button and then clicking `Send` and the file will be uploaded.  You will see a series of messages below and the file will be uploaded.  

<img width="685" height="489" alt="Screenshot 2026-09-18 at 11 43 07 PM" src="https://github.com/user-attachments/assets/743fb445-39d0-473d-a478-d0d9d6a5bd83" />

If you select the `Outbox` tab, the State should show as `SENT`. If it hasn't sent yet, it will show `QUE`.

<img width="681" height="488" alt="Screenshot 2026-09-18 at 11 43 30 PM" src="https://github.com/user-attachments/assets/a155177c-af95-489d-b061-cb299ab3c1e3" />

The uploaded file won't show up in the `Directory` unless you request a directory fill using the `DIR` button, but then it will show up at the top of the `Directory` list.

<img width="681" height="487" alt="Screenshot 2026-09-18 at 11 46 04 PM" src="https://github.com/user-attachments/assets/b3e54044-d903-4519-b907-bee45b43f066" />

### Camera

If your CubeSatSim has a Pi Camera and there is a `camera.jpg` file, you can download it using the `FILE` button or the `Set Priority` `1` to `4` buttons. Then, if you double click on it, you can view it.

<img width="955" height="716" alt="Screenshot 2026-09-17 at 10 19 29 AM" src="https://github.com/user-attachments/assets/6d3f324e-3c15-4e64-84d5-37289736f3de" />

To save it to your ground station computer, use the `Export` button.

A new `camera.jpg` image will be automatically taken each time the PacSat boots up.  You can also command a Pi Camera image to be taken and placed in the PacSat image folder so it can be downloaded using the command line:

`CubeSatSim/config -z`

Or by using the web Dashboard in your browser.  Under `Settings` in the list you can select the `Take Camera Photo for PacSat` button:

<img width="800" height="187" alt="Screenshot 2026-09-19 at 9 38 08 AM" src="https://github.com/user-attachments/assets/0e7e398e-c654-4984-97b4-93e36b1979e3" />

<img width="214" height="131" alt="Screenshot 2026-09-19 at 9 37 20 AM" src="https://github.com/user-attachments/assets/12478d8a-09d1-4f1a-adf7-e489e5119d54" />

To clear out old camera.jpg images and other files in the Directory, you can reset the PacSat using the command:

`CubeSatSim/config -k`

Or by using the web Dashboard in your browser.  Under `Settings` in the list you can select t `Reset the Pacsat Configuration` button:

<img width="212" height="129" alt="Screenshot 2026-09-19 at 9 43 10 AM" src="https://github.com/user-attachments/assets/ee9b4cd6-aef3-48df-958c-f5226faceaec" />

# PacSat Operation with two CubeSatSims

You can have a full PacSat Satellite and Ground Station interaction if you have two CubeSatSims, two CubeSatSim Lites, or a CubeSatSim and a Lite.

You will configure one as the PacSat Satellite (`CubeSatSim/config -G`) and the other as the PacSat Ground Station (`CubeSatSim/config -I` then run the PacSat Ground Station) and make sure their transmit and receive frequencies are opposite.

Then you can run the PacSat Ground Station and you should receive packets from the Satellite and you will see this:

<img width="684" height="511" alt="Screenshot 2026-09-18 at 11 34 53 PM" src="https://github.com/user-attachments/assets/482f28c8-2232-4bf2-a248-dec9ac90010c" />

If instead you see something like this:

<img width="1022" height="733" alt="Screenshot 2026-03-21 at 5 55 30 PM" src="https://github.com/user-attachments/assets/8f7a42a5-0c41-48ad-945e-c60305c627ac" />

where no Directory downloads, and instead of telemetry packets (`TELEM FRAME`) you see random characters.  If you see this, it probably means that your Ground Station does not have the correct callsign for the PacSat. The `Telem` count at the bottom will not increase. If you try to download the Directory with the `DIR` button, you will see the `DIR REQ` packets but no answer:

<img width="1024" height="735" alt="Screenshot 2026-03-21 at 5 55 50 PM" src="https://github.com/user-attachments/assets/3a8e941b-8fc2-4c91-8097-96a8f7460e64" />

If you go under the `Spacecraft` menu then `PacSatSim` you can see what callsign is configured:

<img width="1026" height="730" alt="Screenshot 2026-03-21 at 5 59 51 PM" src="https://github.com/user-attachments/assets/22855f75-85c6-47da-872c-a16fb8052d31" />

In this case, the default callsign AMSAT is set, but the PacSat has been configured with my callsign KU2Y. You can configure this by exiting the PacSat Ground Station, double clicking the PacSat icon again but this time select `Configure the PacSat Ground Station`:

<img width="979" height="702" alt="Screenshot 2026-03-21 at 6 01 37 PM" src="https://github.com/user-attachments/assets/47eba4fe-d31d-4afe-bfa6-9d184236f679" />

Type `1` for the menu item to Configure your PacSat Ground Station:

<img width="980" height="705" alt="Screenshot 2026-03-21 at 6 01 59 PM" src="https://github.com/user-attachments/assets/c38b63e3-c13c-4f13-a42e-0259099d61bc" />

Then type `2` for the menu item to set the Remote PacSat Callsign.

<img width="981" height="705" alt="Screenshot 2026-03-21 at 6 02 26 PM" src="https://github.com/user-attachments/assets/38e94683-e1fe-47b1-8e58-03a532654dfe" />

If I enter my callsign KU2Y then run the PacSat Ground Station again, the telemetry packets will be decoded and displayed, and the Directory can be requested.

I like to look at an SDR waterfall that shows both 434.9 and 435 MHz so you can see the packets being transmitted.  For example, if the PacSat is transmitting on 434.9 MHz, you might see this when you first run the PacSat and the PacSat Ground Station:

<img width="1027" height="659" alt="Screenshot 2026-03-21 at 10 49 55 AM" src="https://github.com/user-attachments/assets/dd829ab6-5c99-45b4-97ab-fa4fb5e243c3" />

## Reset the PacSat

After you have played around with the PacSat Ground Station, your satellite directory will have various file in it. You can reset the PacSat configuration back to the original configuration by typing this command:

       CubeSatSim/config -k

The directory will then just have two items in it.  You will likely have to also reset the PacSat Ground Station (see the next section).

## Reset the PacSat Ground Station

If you reset the PacSat, you should also reset your PacSat Ground Station using the steps listed here. Also, sometimes, the directory on the PacSat Ground Station can get out of sync with the Directory on the PacSat.  One symptom of this is that the Ground Station requests the Directory over and over again, wanting entries that don't exist.  To fix this, you want to reset the PacSat Ground Station to clear the stored data.  Do this by selecting `Configure the PacSat Ground Station` when you double click on the PacSat icon:

<img width="979" height="702" alt="Screenshot 2026-03-21 at 6 01 37 PM" src="https://github.com/user-attachments/assets/47eba4fe-d31d-4afe-bfa6-9d184236f679" />

Then, select menu option `1` then menu option `3` to Reset the Ground Station configuration.  

<img width="980" height="705" alt="Screenshot 2026-03-21 at 6 16 39 PM" src="https://github.com/user-attachments/assets/87e662d6-d836-4745-89a3-1c102c93c9d5" />

Note that the next time you run the PacSat Ground Station, you may get the prompt to "Overwrite Existing spacecraft config file".  Select `Yes` to proceed.

## SDR Waterfall Views

To see packets from the PacSat Ground Station, you need to make a request, such as request a Directory with the `DIR` button.  It will look like this in the waterfall:

<img width="1224" height="786" alt="Screenshot 2026-03-21 at 5 48 37 PM" src="https://github.com/user-attachments/assets/dde6edcf-ad03-46f8-842a-1469495de038" />

The one packet from the PacSat Ground Station on 435 MHz causes the PacSat to transmit the large directory packets on 434.9 MHz.

Here's what a sending a message or replying to a message on the PacSat Ground Station looks like:

<img width="1023" height="656" alt="Screenshot 2026-03-21 at 10 50 49 AM" src="https://github.com/user-attachments/assets/b16547a6-b2b7-423d-b950-d50211315c1b" />

Here's what requesting a download of a large file, such as a JPG image looks like:

<img width="1026" height="657" alt="Screenshot 2026-03-21 at 10 49 21 AM" src="https://github.com/user-attachments/assets/424064d4-6095-4422-9cf5-db774174c6ec" />

You can try uploading a JPG image by clicking on New Msg then under Select Type choose JPG. Don't select a large JPG or it will take forever to upload!  I use the smallest JPGs I can generate, around 2.3 kilobytes.

# Pacsat Radio Ground Station

If you can connect your FM radio to your computer, you can setup a Pacsat Ground Station.

## Radio Setup

Tune your radio to 434.9 MHz with your CubeSatSim in PacSat mode and you should hear packets every 10 seconds or so. Connect your radio to your computer audio microphone and headphones.  If your radio is Baofeng or similar, you will need a K1 cable from the radio and plug it into the mic/headphone jack on your computer.  If your computer doesn't have a built-in microphone (such as a Raspberry Pi), you can add a USB sound card, such as the one used in the CubeSatSim (SABRENT USB External Stereo Sound Adapter). You will need a cable to turn a TRRS plug into separate mic and speaker TRS plugs. Set your radio on the lowest power output setting.

While in theory you can use VOX (voice activated transmit) on the radio, you really need PTT (Push To Talk) for reliable operation.  If you are configuring VOX, make sure your squelch is set to the right level and the VOX sensitivity too.  

If you have a Baofeng or similar radio, the digirig adapter along with your K1 cable will give you reliable PTT. Plug the digirig into the USB port on your computer and a PTT line to your Direwolf config file. For example, for Windows, add this line to your Direwolf config file: `PTT COMX RTS` where X is the COM port number (such as `COM3`) that your PC has randomly assigned to your digirig.  You can discover this number by running the `Device Manager` and looking for the COM port that shows up when you plug the digirig in.

If your PacSat is using the standard 434.9 MHz transmit and 435 MHz receive, your radio will need to be configured for a + 100 kHz offset for transmit.  Alternatively, you can have no offset and use the `CubeSatSim/config -F` command on the CubeSatSim to set the transmit and receive frequencies to be the same.

## Direwolf Setup

You will need to install Direwolf, version 1.8 or later on your computer.  For Windows, this means going to the GitHub Releases page https://github.com/wb2osz/direwolf/releases and downloading the zip file installer.  For Mac, you can use Macports or Brew to install Direwolf.  For Linux such as on the Raspberry Pi, you will download the source file and compile it (you can see the steps involved if you look in the CubeSatSim `install` script).

To run Direwolf on Windows, unzip the executables to a directory, then run a Command Window in that directory.  Plug in your cable to the radio and select the microphone and headphones as the default audio devices.  Then you can just run Direwolf by typing `direwolf` in the Command Window. If your PacSat is transmitting, you should see APRS packets decoded.  To transmit, configure your PTT for Direwolf or use VOX.

## PacSat Ground Station Configuration

Finally, you will need to download and install the Pacsat Ground Station software version 0.46q or later.  You can find the latest test development version here https://www.g0kla.com/pacsat/downloads/test/ For Windows, download the installer exe file and run it to install the ground station.  Run it by running the PsatGround application.  For Linux, download the zip file and extract it to a directory.  In the terminal window in that directory, use the command `java -jar PacSatGround.jar` to run it.  If you don't have Java, install openjdk for Linux.

The first time you run the PsatGround application, you will need to add the PacSatSim spacecraft.  Under the Spacecraft menu, select Add, then click on the PacSatSim.properties file.  You will need to exit the ground station and run it again to use the configuration.  Run Direwolf before you run the ground station in another window or you will get an `Error` popup saying can't connect to the TNC and you will have to restart the ground station.  The first time you will need to click OK to the `New Directory` popup message. In the File menu, select Settings then set your Callsign, Latitude and Longitude (or six character grid square). Change the `TX Delay` to 750 then click Save.

You will need edit the `PacSatSim.properties` file in the spacecraft directory to set the PacSat Callsign. Change the callsign letters for these three lines where you replace `AMSAT` with the callsign of your PacSat but don't change the SSID numbers. If your PacSat callsign hasn't been set, leave these values unchanged.

       digiCallsign=AMSAT-1
       broadcastCallsign=AMSAT-11
       bbsCallsign=AMSAT-12

Now run the PsatGround application again with Direwolf running and you should see packets from your PacSat.  If you click on the `DIR` button, your radio should transmit, and the PacSat should respond with `QST` packets.

Your Radio Pacsat Ground Station is operational!

# Digipeater Operation

In PacSat mode, the CubeSatSim will act as a Digipeater - an APRS Packet Repeater.  You just need to set the Digipeater Via Path to contain `WIDE1-1` and transmit the APRS packet on the receive frequency of the PacSat, 435 MHz if it hasn't been changed.  Here is an example packet input decoded by Direwolf:

       W3YP-2 audio level = 14(5/5)   [NONE]   _||||||__
       [0.3] W3YP-2>APK5C1,WIDE1-1:!4000.00N/07000.00WD
       Position, was originally undefined
       N 40 00.0000, W 070 00.0000

And here is the Digipeater output on 434.9 MHz:

       Digipeater KU2Y-1 audio level = 18(6/5)   [NONE]   ||||||___
       [0.2] W3YP-2>APK5C1,KU2Y-1*:!4000.00N/07000.00WD
       Position, was originally undefined
       N 40 00.0000, W 070 00.0000

I used my [Quansheng UV-5](Quansheng-Ground-Station) to generate this APRS packet.