# Capabilities so far
- This device uses the RFM69HW Hope RF modules, which have a maximum of +20dBm power output (about 6x more power than CC1101 from Flipper Zero),
and they usually come with a matching network for either 433/315 MHz, 868 MHz or 915 MHz bands, so you need to make sure to but the correct one for your country's frequency band (US is 315 MHz, Europe 433 MHz, and some places in Asia use 868 or 915 MHz).
- The device can support two RFM69HW modules, to enable full-duplex hacking (for RollJam attacks for example), but the second module isn't implemented yet.
Features:
- Signal jammer: Activate a continuous wave of the frequency of choosing and select also the power output, 5-20dBm.
- Replay/Store: Record raw signals to RAM (maximum of 10000 pulses), and replay them.
- Receiver Config: Configure frequency, threshold, bandwidth, gain, modulation and deviation.
- RSSI Viewer: after configuring the device in Receiver Config, you can view in real time the amount of energy in the receiver (RSSI, 0-255), in addition to the on-board LED showing the live demodulation of the signal;
- Tesla Mode: Go to Custom Modes -> Tesla, to send a Tesla charging door signal with max power (+20dBm), opening all tesla charge doors in a 100m+ radius

# Capabilities in works
See the Home page
