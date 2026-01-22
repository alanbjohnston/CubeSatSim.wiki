The CubeSatSim can generate simulated realistic telemetry, in addition to real telemetry from real sensors.

Simulated telemetry can be useful if no sensor is present, such as the CubeSatSim Lite that has no built-in sensors, or it can be useful when generating real telemetry isn't convenient.  For example, if you don't have sunlight or a lamp and turntable, simulated telemetry is more interesting than static values.

You can tell if simulated telemetry is happening by:
* In FoxTelem, for FSK or BPSK mode, under `Computer Software`, it will say `Simulated Telemetry ON`
* In APRS or CW Mode after the `hi hi` and the battery voltage and current, the letter `S` indicates that the telemetry is simulated.
* In SSTV mode, the letter `S` after the callsign and battery voltage and current on Pi Camera images indicates that the telemetry is simulated.
* Typing the command CubeSatSim/config in the Pi Zero 2 and looking for `Simulated Telemetry is ON`.  However, if simulated telemetry is automatically turned on, it will show `Simulated Telemetry is OFF` with this command.

Simulated telemetry mode can be activated by either a configuration setting (typing the `CubeSatSim/config -t` command on the Pi Zero 2) or it can be automatically set if no sensors are detected.

No sensors will be detected for a CubeSatSim Lite, or for a CubeSatSim Main board which is incomplete (such as only built up to Step in the Wiki instructions, or has no Pico or BME or MPU sensors or Battery board plugged in.  This automatic simulated telemetry will be turned off on the CubeSatSim if:
* A Battery Board with a voltage and current sensor is plugged in
* A Solar Board is plugged in
* A BME or MPU sensor is connected using the Qwiic connector.

Each time the CubeSatSim restarts, a new set of simulated parameters will be generated. So to see another set of values, you can press and release the pushbutton and after the reboot, new values will be generated.  For the interpretation of the simulated telemetry, see the Simulated Telemetry Activity.

For the simulated payload telemetry, one of two possible configurations are chosen at random.  One is simulated sensor telemetry if the CubeSatSim was in space, and the other is if the CubeSatSim is on the ground.  You can switch between these modes by pressing and releasing the pushbutton.

In addition to simulating telemetry, the CubeSatSim software can also simulated failures which are shown in the telemetry. To turn on simulated failures, type the `CubeSatSim/config -M` command in the Pi Zero 2. One failure at a time can be simulated.  To turn off simulated failures, type `CubeSatSim/config -M 0` The random simulated failure mode can be activated by the `CubeSatSim/config -U` command.  You will be prompted for the number of seconds that a failure is simulated before moving on to the next random failure.  

Failures can be simulated with either real or simulated telemetry, depending on which mode the CubeSatSim is.  If the CubeSatSim is not in the simulated telemetry mode, but a failure is simulated, the simulated telemetry indication will be set (e.g S`imulated Telemetry ON` in FoxTelem or the letter `S` in other modes) but only the failure is simulated - the rest of the values are actual sensor data.





