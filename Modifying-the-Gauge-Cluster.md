# Main Power
The board is powered from battery power which is gets from the Door Ajar lamp.  The board monitors Igniition power, which it gets through the original screw terminals that mount the boards into the gauge cluster, and uses this to enable the power regulators that power the board.

The main board comes with a pigtail 8-pin JST connector which must be soldered to the flexible PCB behind the gauges.  Drill a small hole below the tach board to pass the cables.  Use no-clean liquid flux paste for a better solder connection.

![image](https://github.com/user-attachments/assets/fdda1027-124b-4e83-8f8f-299d5eaedfc0)
![image](https://github.com/user-attachments/assets/ad208377-d18f-4357-8f8c-11d134c21928)
![image](https://github.com/user-attachments/assets/4e68bd6a-35f8-4f0b-9a30-cdbae563561f)


# Warning Lamp Wiring and Screen Boards GPIO Expander

Warning lamps are wired to the JST connector on the display interface board.  These need to be manually soldered to the back of the gauges.  The image below shows which pin on the JST connector needs to be soldered to each bulb socket.

![bulb_diagram](https://github.com/user-attachments/assets/8607004b-d182-423a-a5ad-f343c2588205)


The JST connector (J2) is wired to an IO expander as shown below.  Pins 1,3,5,7 are measured against a comparator of ~3.4 volts (testing has shown its closer to 3.7V).  The others are measured like TTL/CMOS logic and optionally use pull up or pull down resistors as set in software.  They are clamped to the 5V rail to avoid damage from 12V sources.

![image](https://github.com/user-attachments/assets/a1d4407b-cd2c-485d-a212-4432db86bd09)


There is an additional, unpopulated, header which can be used for additional IO.  These inputs are not clamped to a rail and should not exceed 6V.
