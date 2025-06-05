# Battery Power and 'Lamp' Signal
The board is powered from battery power which is gets from the Door Ajar lamp.  The board monitors Igniition power, which it gets through the original screw terminals that mount the boards into the gauge cluster, and uses this to enable the power regulators that power the board.

The main board comes with a pigtail 8-pin JST connector which must be soldered to the flexible PCB behind the gauges.  Drill a small hole below the tach board to pass the cables.  Use no-clean liquid flux paste for a better solder connection.

![image](https://github.com/user-attachments/assets/5e3620fc-5b74-4566-a410-059237c280eb)
![image](https://github.com/user-attachments/assets/b20ec73d-912c-45e0-aef4-d7a610b916f6)
![image](https://github.com/user-attachments/assets/3329bac8-653e-4834-bc7d-b6ceb3ee5279)



# Screen Board Mounting Modifications


## Option1: Manually 

This is a bit more of an art than a science, but center the PCB in the middle of the bulb cluster, approximately 0.057" from the top.  Mark the outline of the board and remove 0.06" of material from that area. Use putty epoxy to build appropriate mounting ledges.

![image](https://github.com/user-attachments/assets/02772c41-49dc-429a-a77a-0ba35dece686)

![image](https://github.com/user-attachments/assets/81522f24-5014-4b9f-958a-cb05347d3ed0)


## Option2: Machining + 3d-print 

Machine away 0.6" of material from the entire center cluster area and use the 3d-printed mounting bracket.
![image](https://github.com/user-attachments/assets/ef7da833-58c0-404c-807b-124d25665dd9)



# Warning Lamp Wiring and Screen Boards GPIO Expander

Warning lamps are wired to the JST connector on the display interface board.  These need to be manually soldered to the back of the gauges.  The image below shows which pin on the JST connector needs to be soldered to each bulb socket.

![bulb_diagram](https://github.com/user-attachments/assets/8607004b-d182-423a-a5ad-f343c2588205)


The JST connector (J2) is wired to an IO expander as shown below.  Pins 1,3,5,7 are measured against a comparator of ~3.4 volts (testing has shown its closer to 3.7V).  The others are measured like TTL/CMOS logic and optionally use pull up or pull down resistors as set in software.  They are clamped to the 5V rail to avoid damage from 12V sources.

![image](https://github.com/user-attachments/assets/a1d4407b-cd2c-485d-a212-4432db86bd09)


There is an additional, unpopulated, header which can be used for additional IO.  These inputs are not clamped to a rail and should not exceed 6V.
