# Currently working on: 

- Implement EEPROM for storing settings after power off;
(TODO: while developing this I realized I need to make some major changes to the way settings are stored, related to the RFM library, There needs to be a way to access settings seaminglessly)

# Next: 

- Change how fast the frequency (and other settings) can be changed: after 3 seconds of holding the increment/decrement, increase order of increment;
- Add more signal jamming modes other than constant wave: add jamming with square wave, add jamming with a packet, be able to change between FSK/OOK, add mode to sweep frequencies while the jamming signal is active;
- Implement SD card functionality for storing signals;
- make recording more accurate (interrupt is taking ~10 us to execute each time I think)

# Done

Fixing the Record/Replay function. It records the signal completely only half the time. I started using interrupt based recording. (done)
