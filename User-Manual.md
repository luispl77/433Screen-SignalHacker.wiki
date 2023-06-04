This device uses the RFM69HW Hope RF modules, which have a maximum of +20dBm power output (about 6x more power than CC1101 from Flipper Zero),
and they come with a matching network for either 433/315 MHz, 868 MHz or 915 MHz bands, so you need to make sure to buy the correct one for your country's frequency band (US is 315 MHz, Europe 433 MHz, and some places in Asia use 868 or 915 MHz).
The device can support two RFM69HW modules, to enable full-duplex hacking (for RollJam attacks for example, which is not yet implemented). The two modules are refered in the code as "Receiver" and "Transmitter", which are the modules in the front and back of the device, respectively. This is because the module on the front does all the receiving but also replaying, but the module on the back only does all of the signal jamming and no receiving.
# Features:
## Signal Jammer
- Send Constant Wave: Activate a continuous wave of the frequency of choosing and select also the power output, 5-20dBm.
- Send Square Wave: Activate a square wave of the frequency of choosing and select also the power output, 5-20dBm. Default value for the frequency is 2500Hz, which corresponds with 400 us ON period, which is a common bit rate for signals.
### Transmitter Config
Configure the frequency of the signal jammer.

## Receive/Replay
Record raw signals to RAM (maximum of 10000 pulses), and replay them.

## Receiver Config
Configure frequency, threshold, bandwidth, gain, modulation and deviation.
- This function has the RSSI value updating on screen in real-time, to easily see the performance of the receiver while changing frequency, bandwidth, modulation, etc.
- While in Replay/Store, the On-Board LED of the ESP32 is showing the real-time demodulator output of the radio: ON if the 255-RSSI > threshold, OFF otherwise.

## Transmitter Config
Configure the frequency of the signal jammer.

## Graphic Analyzer
This mode draws a line continuously (like an oscilloscope) representing the demodulator output of the receiver. It is useful to see how long a signal is, although the drawing at the moment is quite slow, so sometimes you might just see a pixel per signal. 

## Spectrum Analyzer
This mode sweeps the frequency of the receiver very fast across a range, to determine which frequency has the highest energy (RSSI), effectively estimating the frequency of the wave being received.

## Custom Modes
This is custom written code, for custom functionality.
- It has a "Tesla door" mode, which sends the perfect tesla signal to open the charging door, with max power (+20dBm). This mode sends the code repeatedly (each time the LED flashes one code is sent).
- It also has a "Battery voltage" mode, which reads and tries to estimate the voltage on pin35. You can connect a 3.7V battery to this pin, via a half [voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) (the ESP32 only reads 0-3.3V), and enter this mode to get a reading.

