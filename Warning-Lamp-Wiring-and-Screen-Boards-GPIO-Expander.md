Warning lamps are wired to the JST connector on the display interface board.  These need to be manually soldered to the back of the gauges.  The image below shows which pin on the JST connector needs to be soldered to each bulb socket.

![bulb_diagram](https://github.com/user-attachments/assets/8607004b-d182-423a-a5ad-f343c2588205)


The JST connector (J2) is wired to an IO expander as shown below.  Pins 1,3,5,7 are measured against a comparator of ~3.4 volts (testing has shown its closer to 3.7V).  The others are measured like TTL/CMOS logic and optionally use pull up or pull down resistors as set in software.  They are clamped to the 5V rail to avoid damage from 12V sources.

![image](https://github.com/user-attachments/assets/a1d4407b-cd2c-485d-a212-4432db86bd09)


There is an additional, unpopulated, header which can be used for additional IO.  These inputs are not clamped to a rail and should not exceed 6V.
