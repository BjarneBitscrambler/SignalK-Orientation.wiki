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
The following example scope capture illustrates the measurements made:
![Scope capture](./images/2021-02-03_UpdateRateAndLatency.png?raw=true "Update Rate and Latency measurements")
The yellow trace shows the NMEA 2000 (CAN bus) traffic. There was only the Signal K server on the bus, so it is the source of all the packets. A **packet is observed every approximately 25 ms**, which is expected given the 40 Hz reporting rate for the Magnetic Heading.

The six visible NMEA 2000 packets are decoded in the table at the top of the scope display. The 2nd and 3rd bytes in the *Data* column reflect the reported Magnetic Heading.

The green trace is from the signal generator input to the *d1_mini*. Observe how the data in the 5th NMEA packet (approx 40 ms after the low -> high transition) changes from 0x00 0x00 to 0x10 0x27, indicating that the Signal K server has reported the changed heading (i.e. signal generator input) on the NMEA 2000 bus. 

### Latency
Since the signal generator was asynchronous with respect to the timing of the *d1_mini* and the *Signal K server*, it was possible to determine the system latency by observing over an extended period the time lag between the signal transition and the appearance of the changed NMEA 2000 packet. The latency varied between about 29 ms to as long as 50 ms, which is consistent with:
- **50 ms** the signal changed just after an update from the *d1_mini*. It took 25 ms before the next update, and then about 25 ms for the *Signal K server* to process it and push it onto the bus
- **29 ms** The signal changed just before an update from the *d1_mini*, which reported the new level. It took another approx 25 ms for *Signal K server* to process it and push it onto the bus.

So one can conclude that the signal path through the router to the Pi,  plus the time to process the data, plus the time to send it to the CAN bus hardware, was about 25 ms in this experiment. It is not known what proportion of this time is attributable to the WiFi router - one could perform an experiment where the *d1_mini* sends directly to the *rPi* acting as an Access Point to determine this.

An upper bound to the latency would then be the *d1_mini* reporting interval (25 ms), plus the transit time through the rest of the chain (25 ms).  If the reporting interval changes, the total latency will increase correspondingly.

## Packet Update Rate
The NMEA 2000 packets were consistently output at the rate sent by the *d1_mini*, i.e. 40 Hz. A small jitter of up to about 5 ms was observed, and attributed to other tasks that the *rPi* was performing. CPU load, using the `top` command was between 32% and 36% during the test. 

The scope was set to capture any intervals between packets longer than 40 ms (recall that the expected interval was 25 ms), and over a duration of 200 minutes there were no such triggers. This indicates that no updates were missed and the entire hardware chain was able to sustain an update rate of 40 Hz.  





