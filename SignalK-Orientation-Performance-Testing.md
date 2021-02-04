Here are test results for **Max update rate** and **Latency**, from tests on 2021 Feb 03.

## Setup
- Lolin *d1_mini* (ESP8266) board
- firmware was the *SignalK-Orientation* library current release. `main.cpp` was configured to provide Signal K updates for the **standard sensors** (*freemem, systemHz, IP address, WiFi signal strength, uptime*), plus **headingCompass**, **headingMagnetic**, and **Attitude**. The two heading parameters had a reporting interval of 25 ms (40 Hz); attitude was reporting every 500 ms; the rest of the parameters every 1000 ms.
- before compiling the firmware, the file `net/ws_client.cpp` in the SensESP library was edited to increase the maximum reporting rate, which is only 10 Hz. Line 74 was changed to `app.onRepeat(1, [this]() { this->send_delta(); });` - it originally had **100* instead of **1** ms as the interval between checking for and sending Signal K updates.
- also before compiling the firmware, `orientation_sensor.cpp` was edited to read the digital state of GPIO pin 5 and report that as the heading, instead of the actual compass heading.
- the *d1_mini* connected to the local network using WiFi via a Netgear R6400 router.
- a signal generator was connected to the *d1_mini* GPIO pin 5, and set to output a square wave
- a Raspberry Pi 2 Model B Rev 1.1 was attached to the local network via ethernet cable. The Pi was running Signal K server v1.37.6.
- a CANbus board (Waveshare's *2-Channel Isolated CAN Expansion HAT for Raspberry Pi*) connected to the Pi and provided NMEA 2000 output.

## Method
By monitoring the NMEA 2000 bus simultaneously with the signal generator using an oscilloscope, the NMEA 2000 packet update rate as well as the latency between the signal change and the corresponding output on the bus could be determined.

## Results
The following example 'scope capture illustrates the measurements made:
![Scope capture](./images/2021-02-03_UpdateRateAndLatency.png?raw=true "Update Rate and Latency measurements")





