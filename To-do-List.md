# Currently working on: 

- get spectrum analyser working properly;

# Next
- fix jamming stops working 
- add noise filter to FSK recording
- modify record/replay function to start recording on a button press and not a hold
- get graphical analyzer working well, fix grammar too;
- make recording more accurate (interrupt is taking ~10 us to execute each time I think. probably will require using esp32 timers.)
- Implement SD card functionality for storing signals (file explorer, flipper zero format);

# Done

- update entire code to use static UI.x object (new UI1306LPL version) (Done)

- add pulse changing edge count in Receiver Config, to keep track of past incoming data. (Done, removed LED interrupt, this is much better)

- Add more signal jamming modes other than constant wave: add jamming with square wave, add jamming with a packet, be able to change between FSK/OOK, add mode to sweep frequencies while the jamming signal is active; This will need a restructuring of the code in "JAMMING" (Done)


- Fixing the Record/Replay function. It records the signal completely only half the time. I started using interrupt based recording. (done)

- Implement EEPROM for storing settings after power off;
(TODO: while developing this I realized I need to make some major changes to the way settings are stored, related to the RFM library, There needs to be a way to access settings seaminglessly) (done)

- Change how fast the frequency (and other settings) can be changed: after 3 seconds of holding the increment/decrement, increase order of increment; (done)

- clean up code, remove custom RC car modes, etc; (done)

- change receiver config to include the RSSI and LED measures (maybe use interrupt for LED, second core for RSSI display); (done, without second core, maybe later)

- fix the EEPROM first boot (done, added a byte to address 50 that tells the program to write the default values if it is the first time booting and the EEPROM is empty)


## Feature ideas
These are some ideas that come about when trying to hack devices
- Add a way to determine the bit rate of a signal, to more effectively jam the signal with a packet with correct bitrate;