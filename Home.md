
# Major Project Milestones
- [x] Rev1 hardware spin
- [x] Speed / tach analog gauges
- [x] OLED and LCD screen support
- [x] ECU interface
- [ ] Shift indicator: audible
- [ ] Shift indicator: screen
- [ ] Rev2 hardware spin

YouTube Video:

[![Img alt text](https://img.youtube.com/vi/6oMHE-MhBiQ/0.jpg)](https://www.youtube.com/watch?v=6oMHE-MhBiQ)

# Project Status

| Rev1 HW Feature | HW Status | SW Status | Rev2 Plans | Notes |
| --- | --- | --- | --- | --- |
| Analog input (4 channels) | Good enough | Not implemented. | Better buffering and filtering. | These ADCs are part of the microcontroller. Because of the type of converter these are I have to pick a specific bandwidth. I don't know what that should be, but I think no more than 100Hz. |
| Analog Output (1 channel) | Good enough | Tested, works. | I might move this to the tach board and get it a dedicated bus. I might add buffering. | Rev1 has this as an I2C DAC on the speedo board. The cabling between these boards, the fact that its multiplexed with the accelerometer, and limitations of the bus format, limit the max sampling rate of this to a few kHz.  I don't like I2C DACs for this because its hard to control them with a timed DMA. This channel is used for the speaker, but it can be used externally. |
| Speaker | Bad | ...works | Unsure | Shift speaker is too quiet. I'm starting to think it should be external anyway so this might go away. |
| Stepper Motors | Minor layout issues, but works for tach, speed and odometer. | Low speeds and RPMs have very visible movement which looks like a problem with integer math.  Occasionally missing steps. | Fix minor layout issues, but mostly nothing. | Using a very standard gauge stepper, the x27. I use the same stepper driver to also drive the odometer, this seems to work fine.  Debating putting an x27 on both boards rather than sending 8 wires across the board-to-board cable just for motors. |
| Idiot Lights | Fine? | Fine? | No change? | Break and beam work, but alternator doesn't.  I haven't tried any other idiot lights. |
| Accelerometer | Good | Good | No plans |  |
| ECU Interface | Good | Good | No Plans | Works with either ODB2 or MUT3, both using K-line. I have a chromed 93 ecu, that's the only thing tested. MUT3 is faster, 400sps when the engine isn't running and ~200sps with the engine running. It's not clear why there is a difference but I assume that the ECU control loop must use more processing time when running, and I also assume that I am supposed to limit the request rate anyway as according to some spec. This is true for ODB2 so I assume its true for MUT3, but I don't have the spec. |
| Bluetooth | Dunno | Nothing | No Plans | I haven't tested this. The Bluetooth module is part of the microcontroller, so I'm positive that works. Buuut, the antenna it integrated into the board. I have no idea if that will work. What's the point? I don't know. I'm thinking you might use it to download ECU data logs that are stored on an SD card on the board, that way you don't have to disassemble. |
| USB | Good | Good | No Plans | USB support is part of the microcontroller. Currently it can be used as a virtual serial port, so it could be used for wired communication to a PC. |
| Screen | Minor layout issues. | Mostly fine. Haven't tested PWM for LCD dimming. | Fix incorrect pinout for LCD.  Fix regulator layout for OLED boost-buck and enable signals. | Since the LCD pinout is wrong I wasn't able to test it, or PWM dimming. The OLED works well but required hand-reworking to add some enable signals. I don't yet know if I can make the OLED brighter. I think I can. OLED requires some code to jitter pixles to prevent burn-in. |
| uSD Card and onboard flash | not tested | not tested | No plans | I assumed this would be used for datalogging. |
| Battery Backup | ? | ? | ? | The board runs off battery power and uses an ignition signal to turn on. This means we should be able to go to sleep when the ignition signals goes away but still retain some memory. The end result right now is that the needles don't know if they were returned to 0 before shutting down, so every power-up they try to zero themselves out. I don't want this to happen all the time becuase it makes a gross noise, and I think it might damage something long-term. |
| External User Control | None | None | No plans | Currently there is no way to control the board at runtime. There are no buttons. You could rigup buttons to the IO. You could add some input panel via I2C. One idea might be to hijack the steering wheel controls (either radio, or cruise). We could also use bluetooth (but... ew...), or the USB serial connection. |
| Screen Mounting | N/A | N/A | 3d-printed mount | Currently I modified the gauge cluster by hand to carve out a small areas for the screen board to sit. A better option would be to mill the center bulb area down an inch, and then use a 3d printed part as the mount. |
| 12V inputs | Good | Good | No plans | There are a number of 12v (well, more than 12v...) tolerant digital inputs. |
| 12V Outputs | None | None | Dunno | Currently there are no native 12v outputs. Whether those be open-drain (outputs that are actually just connecting an external signal to ground) or some kind of relay. I don't know if I should bother as this could be done externally using low-voltage signals from these boards. |
| QWIIC Connectors | None | None | Dunno, maybe | There are a bunch of 3rd party I2C devices that use QWIIC connectors. Maybe I should have a couple to make it easier for people to add hardware of their own.