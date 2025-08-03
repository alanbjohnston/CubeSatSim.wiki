# CubeSatSim Glossary

Here's a handy glossary for the various technical terms and acronyms associated with the CubeSatSim

**AFSK** – Audio Frequency Shift Keying.

**Amp** – Short hand for ampere, which is the SI base unit of electrical current.
Amateur Radio - Is a popular technical hobby and volunteer public service that uses designated radio
frequencies for non-commercial exchange of messages, wireless experimentation, self-training,
and emergency communications. The CubeSatSim transmits telemetry on frequencies within the
Amateur Radio bands.

**AMSAT** - The Radio Amateur Satellite Corporation. AMSAT is a worldwide group of Amateur Radio
Operators who share an active interest in building, launching and then communicating with
each other through non-commercial Amateur Radio satellites.

**APRS** - Automatic Packet Reporting System. APRS is an Amateur Radio-based system for real time digital
communications of information that includes GPS coordinates. APRS data can be displayed on a
map.

**Arduino**– A small single board computer. The Arduino Integrated Development Environment (IDE) is
used to compile software used in the Raspberry Pi Pico for the CubeSatSim project.

**Beacon** - Is the satellite&#39;s signal that signifies its presence to the world and can be tracked by almost any
ground station or Amateur Radio operator. Generally, the signal in beacon primarily has the call
sign of the satellite and may also have health data or telemetry data.

**BPSK**- Binary Phase-Shift Keying. A digital modulation scheme that conveys data by changing, or
modulating, two different phases of a reference signal.

**BME280** – A sensor used to measure relative humidity, barometric pressure and ambient temperature.
The BME280 sensor uses the I2C communications interface bus in the CubeSatSim.

**Bus** - A conductor, or group of conductors, that serve as a common connection for two or more circuits.

**CubeSat** - Is a small satellite with a form factor of 10 cm cubed. A 1U CubeSat has a mass of no more
than 2 kg, and often use commercial off-the-shelf (COTS) components for their electronics and
structure.

**CubeSatSim** - The AMSAT CubeSat Simulator is a tool for education and demonstrations. It can be used
in a classroom or training setting to introduce the basics of nanosatellites, or it can be used to
teach STEM (Science Technology Engineering and Math) concepts, or it can be a stepping stone
in a project to build and launch an actual CubeSat into space.

**CW** - Continuous Wave. AKA Morse Code. The very first digital mode of communication.

**Demodulation** – Is the process of extracting information from a transmitted signal.

**Eye Diagram** – A display in which a digital signal from a receiver is repetitively sampled and applied to
the vertical input (y-axis), while the data rate is used to trigger the horizontal sweep (x-axis). Eye diagrams are displayed and utilized by the FoxTelm software when the CubeSatSim is transmitting in the FSK or BPSK mode.

**FIAB** - Fox-in-a-Box. A small, easily-deployed Fox satellite telemetry receiver (ground station) that utilizes
a Raspberry Pi and an SDR dongle. FIAB can be used as the Ground Station for the CubeSatSim. A
Raspberry Pi image file is available for download or purchase pre-installed on a SD card from
AMSAT.

**FoxTelem** - A software program included with the Fox-In-a-Box ground station image file, used to
decode FSK and BPSK CubeSatSim telemetry.

**FSK** - Frequency Shift Keying. This is the digital modulation technique in which the frequency of the
carrier signal varies according to the digital signal changes. FSK is a type of frequency
modulation.

**GPIO** – General Purpose Input Output. In the context of the CubeSatSim, this is the 40-pin header used
on the Raspberry Pi Zero and Raspberry Pi 4. The GPIO pins on the Raspberry Pi Pico are along
the outside edge of the Pico’s printed circuit board. These GPIO pins are the physical interface
between the Raspberry Pi and the CubeSatSim sensors and peripheral devices.
Ground station – Used to communicate and command satellites in space. (See AMSAT Journal Vol 42,
No. 4 for a detailed description of the CubeSatSim ground station).

**HAB** – High Altitude Balloon. High altitude ballooning is a hobby that allows hobbyist to explore earth’s
upper atmosphere utilizing customized payloads.

**Ham Radio** – A slang term for Amateur Radio.

**HT** - A Handy Talkie (HT) is a term for a portable battery powered radio ham radio transmitter and receiver that you can hold in your hand.

**I2C** - Inter Integrated Circuit bus. A synchronous, multi-master/multi-slave, single-ended, serial communication bus used to
communicate between the Raspberry Pi Zero and various sensors in the CubeSatSim.

**IDE** - Integrated Development Environment. An IDE is a software application that helps programmers
develop software code efficiently.

**IHU** – Internal Housekeeping Unit. Housekeeping data includes items like temperature, voltage and
attitude.

**Image File** – Is a file that contains a complete copy of another drive or SD Card. Also known as a disk image. An image file containing common ground station software is available for the Raspberry Pi. The image can be
downloaded and flash onto an SD Card for quickly setting up a CubeSatSim ground station.

**IMU** – Internal Measurement Unit. An IMU often contains an accelerometer and gyroscope.

**INA219** – A sensor for measuring current and voltage. In the CubeSatSim, the INA219 sensors are
connected to the Raspberry Pi Zero via the Pi’s I2C bus.

**ISM Band** - Portions of the radio spectrum reserved internationally for Industrial, Scientific, and Medical
(ISM) purposes.

**LED** – Light Emitting Diode.

**LEO** – Low Earth Orbit. LEO is an orbit that is relatively close to Earth’s surface. It is communally
considered an altitude of less than 1000 km above Earth.

**Mode** - A Mode can be defined as how something is done or how it happens. The CubeSatSim uses five
different forms of modulation, or modes, to send information to the ground stations. These
modes are CW, FSK, BPSK, APRS, and SSTV.

**Modulation** - Is the process of encoding information in a transmitted signal.

**MPU6050** – Is an IMU sensor that combines a gyroscope and accelerometer and uses a standard I2C bus
for data communication.

**OSCAR** – Orbiting Satellite Carrying Amateur Radio.

**Payload** - A payload is made up of scientific instruments and all the electronics that support a given
mission. The CubeSatSim simulates a satellite payload and can be used as a high altitude balloon
payload.

**Phasor diagram** - A graphical representation, plotted on a coordinate system, of the phase relationship
of the two phases of a BPSK modulated signal sent from the CubeSatSim. It shows the
transitions from one phase state to the other and is displayed when decoding BPSK in the
FoxTelm software.

**PSU** – Power Supply Unit. The battery board functions as the PSU in the CubeSatSim.

**QSSTV** - A software program included with the Fox-In-a-Box ground station image file, used to decode
CubeSatSim Slow Scan TV pictures.

**Raspberry Pi** – Is a single-board computer made by the Raspberry Pi Foundation, a UK charity that aims
to educate people in computing and create easier access to computing education. Two different
form factors of the Raspberry Pi are used in the CubeSatSim (Raspberry Pi Zero and Raspberry Pi
Pico).

**RBF** – Remove Before Flight. For the CubeSatSim, the RBF switch activates the CubeSatSim and allows
operation using internal battery power.

**Repeater** - A radio repeater receives a radio signal on one frequency and retransmits the signal on a different repeater.  A cross-band repeater receives on one radio band and retransmits on a different radio band.

**RF** – Radio Frequency.

**RSSI** – Received Signal Strength Indicator.

**Telemetry** - The process of recording and transmitting the readings of an instrument or sensor.

**Sensor** - A device which detects or measures a physical property and records, indicates, or otherwise
responds to the physical property.

**SDR** - Software Defined Radio. A SDR is a radio communication system that uses software for the
modulation and demodulation of radio signals.

**SNR** - Signal-To-Noise ratio. SNR is the ratio between the desired information or the power of a signal
and the undesired signal or the power of the background noise.

**SSTV** - Slow Scan Television. SSTV is a way of sending pictures over a voice bandwidth channel using
audio tones.

**UHF** - Ultra-High Frequency. UHF radio frequencies range between 300 MHz and 3 GHz. The CubeSatSim
transmits and receives in the UHF range of radio frequencies.

**USB** - The Universal Serial Bus (USB) interface common on computers for charging and data communications.  There are different types of connectors including micro USB, USB-C, etc.

**Volt** - The SI unit of electromotive force, the difference of potential that would drive one ampere of
current against one ohm resistance.

**Waterfall display** - Is a graphical representation of the signals across a frequency range, generally color-
coded to indicate signal amplitude or strength, displayed over time.

**Web SDR** – A software program included with the Fox-In-a-Box ground station image file, can be used to
decode CubeSatSim Packet telemetry.

