# PacSat Mode

There is a new experimental CubeSatSim mode called PacSat.  PacSat is short for Packet Satellite, and is a design for a digital store-and-forward satellite that has been around for decades. Early PacSats include AO-16 launched in 1990 and AO-51 launched in  2004 and MIR-Sat 1 MO-112 launched in 2021. The most recent operational PacSat was FalconSAT-3 or FO-62 launched in 2007 and re-entered in 2023.  AMSAT is currently building a PacSat which will hopefully launch in the future.  In the meantime, you can try out this mode using the v2 CubeSatSim hardware and an experimental code branch.  

The CubeSat PacSat mode is known as the PacSatSim, and uses 1200 bps AFSK transmissions. A PacSat system has two components: a satellite and a ground station.  The satellite functions as a Bulletin Board Service (BBS) which is essentially a file server in orbit.  Using the ground station, users can download and upload files to the satellite.  In this way, contacts can be made across the globe using this store-and-forward approach of exchanging messages.

# PacSat on the CubeSatSim

A CubeSatSim can act as the PacSat satellite or the PacSat Ground Station.  The PacSat satellite transmits telemetry APRS packets as well as allocating a download channel known as a PassBand (PB) to users.  A typical exchange begins with a ground station requesting a Directory (DIR) from the PacSat which is a list of files that are available.  With this list downloaded, the ground station can request the download of specific files, or upload new files.  After a file or message has been downloaded, the user can reply or comment and upload that message to the PacSat.

The PacSat code used by the CubeSatSim is developed by Chris Thompson VE2TCP/G0KLA of FoxTelem fame.  His PacSat Ground Station looks similar to FoxTelem, and is open source Java code which can run on Linux, Windows, or Mac computers. Unlike FoxTelem, which is just a receiver of telemetry, the PacSat Ground Station receives and transmits.  If run on a CubeSatSim or a CubeSatSim Lite, it utilizes the FM transceiver board, or, in low power Safe mode, the rpitx software transmitter. It can also work with a FM transceiver using audio in, audio out, and Push To Talk (PTT) or VOX for transmit control.  The easiest way to do this is to have two CubeSatSims, or a CubeSatSim and a Lite, or two Lites.

A CubeSatSim will transmit on 434.9 MHz and receive on 435 MHz by default.  But to have a pair of them act as a PacSat and a PacSat Ground Station, they have to have their transmit and receive frequencies opposite of each other.  Typically, I will leave the PacSat transmitting at 434.9 MHz but change the PacSat Ground Station to transmit at 435 MHz.  The CubeSatSim PacSat operates in half-duplex, so in theory they could receive and transmit on the same frequency, but having them on different frequencies makes it much easier to see the interaction between them.

Chris Thompson's PacSat Page has lots of information about PacSat and the AX.25 protocols used to implement it https://www.g0kla.com/pacsat/

# Running the PacSat 

To try out the PacSat mode, you need to be running the `master-b-p` software branch.  These commands will update your software:

       cd
       cd CubeSatSim
       git pull
       git checkout master-b-p
       ./update
       CubeSatSim/config -G

There is a chance that this update might fail in which case you will need to reinstall the software from scratch, or start from a v2.2 Disk image.

You should see APRS packets transmitted at 434.9 MHz (or at a different frequency if you modified it using the `CubeSatSim/config -F command`) about ever 10 seconds or so.

Here's what they will look like in Direwolf:

<img width="961" height="490" alt="Screenshot 2026-03-21 at 12 26 50 AM" src="https://github.com/user-attachments/assets/e7e5dc47-9ebc-4c8d-bd5e-9359be635940" />

If you didn't set your callsign using the `CubeSatSim/config -c` command, the callsign will just be AMSAT.

You will see three types of packets.  

`PBLIST` packets list the status of the PacSet Broadcast or PB.  The PB indicates who is currently able to request files to be broadcast or downloaded.  The default is `PB Empty` which means anyone can request the PB. 

`BBSTAT` packets indicate the status of the Bulletin Board. The default is `Open` 

`TLM1` packets are telemetry packets and contain a binary data block with the same information as is displayed in FoxTelem FSK or BPSK.

`PBLIST` and `BBSTAT` packets are sent about every 30 seconds, while `TLM1` packets are sent every 10 seconds.

To see other packets, you will need a PacSat Ground Station capable of transmitting.

# Running the PacSat Ground Station
 

