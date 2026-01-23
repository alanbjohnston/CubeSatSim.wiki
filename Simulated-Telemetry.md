The CubeSatSim can generate simulated realistic telemetry, in addition to real telemetry from real sensors.

Simulated telemetry can be useful if no sensor is present, such as the CubeSatSim Lite that has no built-in sensors, or it can be useful when generating real telemetry isn't convenient.  For example, if you don't have sunlight or a lamp and turntable, simulated telemetry is more interesting than static values.

You can tell if simulated telemetry is happening by:
* Listening to the CW ID when the CubeSatSim powers up.  If you hear the letter `S` after the callsign, it means simulated telemetry is active. (You may also hear the letter `C` before the `S` which indicates that command and control is active.)
* In FoxTelem, for FSK or BPSK mode, under `Computer Software`, it will say `Simulated Telemetry ON`
* In APRS or CW Mode after the `hi hi` and the battery voltage and current, the letter `S` indicates that the telemetry is simulated. (You may also see the letter `C` before the `S` which indicates that command and control is active.)
* In SSTV mode, the letter `S` after the callsign and battery voltage and current on Pi Camera images indicates that the telemetry is simulated.
* Typing the command `CubeSatSim/config` in the Pi Zero 2 and looking for `Simulated Telemetry is ON`.  However, if simulated telemetry is automatically turned on, it will show `Simulated Telemetry is OFF` with this command.

Simulated telemetry mode can be activated by either a configuration setting (typing the `CubeSatSim/config -t` command on the Pi Zero 2) or it can be automatically set if no sensors are detected.

No sensors will be detected for a CubeSatSim Lite, or for a CubeSatSim Main board which is incomplete (such as only built up to Step 1 in the Wiki instructions, or has no Pico and BME and MPU sensors and Solar and Battery board plugged in.  This automatic simulated telemetry will be turned off on the CubeSatSim Lite if:
* A Battery Board with a voltage and current sensor is plugged in
* A Solar Board is plugged in
* A BME or MPU sensor is connected using the Qwiic connector.

Each time the CubeSatSim restarts, a new set of simulated parameters will be generated. So to see another set of values, you can press and release the pushbutton and after the reboot, new values will be generated.  For the interpretation of the simulated telemetry, see the Simulated Telemetry Activity Guide.

For the simulated payload telemetry, one of two possible configurations are chosen at random.  One is simulated sensor telemetry if the CubeSatSim was in space, and the other is if the CubeSatSim is on the ground.  You can switch between these modes by pressing and releasing the pushbutton which will randomly pick a new configuration.

In addition to simulating telemetry, the CubeSatSim software can also simulate failures which are shown in the telemetry. To turn on simulated failures, type the `CubeSatSim/config -M` command in the Pi Zero 2. One failure at a time can be simulated.  To turn off simulated failures, type `CubeSatSim/config -M 0` The random simulated failure mode can be activated by the `CubeSatSim/config -U` command.  You will be prompted for the number of seconds that a failure is simulated before moving on to the next random failure.  Note that failure modes 1-10 are sensor values while failure mode 11 is a FM transmitter failure, so no transmission will be seen in APRS, CW, and SSTV modes.

Failure modes 1-10 can be seen in FoxTelem, while failure modes 5 and 8-11 can be seen in APRS, failure modes 1-6 and 11 can be seen in CW, and only failure modes 5 and 11 can be see in SSTV.

Failures can be simulated with either real or simulated telemetry, depending on which mode the CubeSatSim is.  If the CubeSatSim is not in the simulated telemetry mode, but a failure is simulated, the simulated telemetry indication will be set (e.g `Simulated Telemetry ON` in FoxTelem or the letter `S` in other modes) but only the failure is simulated - the rest of the values are actual sensor data.





