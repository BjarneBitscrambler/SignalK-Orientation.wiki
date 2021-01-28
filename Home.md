# Using the Signal K Orientation Library
This guide supplements information available in the [Orientation Sensor-Fusion library Wiki](https://github.com/BjarneBitscrambler/OrientationSensorFusion-ESP/wiki).

Below are details specific to using the Orientation library with [Signal K](https://github.com/SignalK) / [SensESP](https://github.com/SignalK/SensESP).

## Magnetic Calibration
see also [here](https://github.com/BjarneBitscrambler/OrientationSensorFusion-ESP/wiki/Calibration)

The orientation library provides several output parameters that are useful both when you are performing calibration, and also while
using the orientation output. To make these parameters available, you need to define the Signal K paths they will be output to and
then create instances of the output producers.

The parameters are:
- **Fit** reports the *fit error* of the currently in-use calibration. Lower numbers are better: it starts at 100% when uncalibrated, and you should aim for a value less than 3.5%. Note that Signal K displays this value as a ratio (i.e. a number between [0..1]); multiply by 100 to express it in percent.
-  **Candidate** reports *fit error* of the next prospective calibration (the fusion algorithm is always exploring whether a better calibration can be developed using the latest readings). It has the same units as Fit, and if a better fit is found that prospective calibration will replace the current calibration. It will only be saved to non-volatile memory if you explicitly do so in the sensor web interface.
- **Solver** indicates the complexity of the calibration fitting algorithm, and increases as the number of readings used increases. Solver has possible values of 0 (uncalibrated), 4, 7, and 10 (most sophisticated algorithm).

To ensure a good calibration before saving, keep adding data points via manipulation of the sensor until the Candidate value drops below 3.5
and the Solver value is 10.


