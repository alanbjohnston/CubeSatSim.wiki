In addition to simulating telemetry, the CubeSatSim software can also simulate failures which are shown in the telemetry.  For more information about Simulated Telemetry, see https://github.com/alanbjohnston/CubeSatSim/wiki/Simulated-Telemetry

To turn on simulated failures, type the `CubeSatSim/config -M` command in the Pi Zero 2. One failure at a time can be simulated.  To turn off simulated failures, type `CubeSatSim/config -M 0` You will be prompted for the number of seconds that a failure is simulated before moving on to the next random failure.  Note that failure modes 1-10 are sensor values while failure mode 11 is a FM transmitter failure, so no transmission will be seen in APRS, CW, and SSTV modes.

You can see if simulated failures are active, and which failure, using the `CubeSatSim/config` command on the Pi Zero 2. In addition, if a failure is being simulated, simulated telemetry will be indicated in the CW ID and telemetry (e.g `Simulated Telemetry ON` in FoxTelem or the letter `S` in other modes).

Here is the list of simulated failures and the number used to activate them with the `CubeSatSim/config -M` command

       0  No Failure (turned OFF)
       1  +Y Solar Panel Unplugged
       2  +X Solar Panel Failure
       3  -X Solar Panel Degredation
       4  -Y Solar Panel Short Circuit
       5  Failed I2C Bus 1
       6  Failed I2C Bus 3
       7  Failed Camera
       8  Failed Payload
       9  Failed BME Sensor
      10  Failed MPU Sensor
      11  Failed FM Audio

For example, to simulate a complete payload failure, type: `CubeSatSim/config -M 8`  To turn off all simulated failures, type `CubeSatSim/config -M 0` 

Different telemetry modes allow different failures to be seen.  Failure modes 1-10 can be seen in FoxTelem, while failure modes 5 and 8-11 can be seen in APRS, failure modes 1-6 and 11 can be seen in CW, and only failure modes 5 and 11 can be see in SSTV.

You can also enable random simulated failure mode by the `CubeSatSim/config -U` command.  This will cause the software to randomly switch between the modes 1-10 at a time interval. The default interval is 30 seconds, but you can change it. Note that when in random simulated failure mode, the command `CubeSatSim/config -M 0` does not turn off the random failure mode.  To turn off the random failure mode, you must type `CubeSatSim/config -U` again.

Failures can be simulated with either real or simulated telemetry, depending on which mode the CubeSatSim is.  If the CubeSatSim is not in the simulated telemetry mode, but a failure is simulated, the simulated telemetry indication will be set (e.g `Simulated Telemetry ON` in FoxTelem or the letter `S` in other modes) but only the failure is simulated - the rest of the values are actual sensor data.

If simulated telemetry mode is turned off with the `CubeSatSim/config -t` command, any simulated failure will also be turned off.

For more information about Simulated Telemetry, see https://github.com/alanbjohnston/CubeSatSim/wiki/Simulated-Telemetry
