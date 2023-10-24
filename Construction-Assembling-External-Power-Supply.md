## Assembling the external power supply (voltage regulator) version PCB

This section details and shows images of how to assemble the PCB version that does not have the on-board voltage regulator (aka power supply).

### PCB Differences

The PCB on the left does not have the on-board voltage regulator while the PCB in the right does have it. The PCB on the left requires a regulated supply voltage of 5 V from an external supply. The other PCB requires a battery voltage of greater than about 6 V in order to function. If the battery voltage is to be monitored then the board on the left will require the raw battery voltage pin to be connected, but that is not required for controlling the LED’s. Other than the above differences both boards use the same software and LED connections.

![](images/Construction/Construction27.jpeg)

### Wand Parts

![](images/Construction/Construction28.jpeg)

### Flatten Battery Tabs

The small tabs need to be flattened before assembly, otherwise they will be really hard to insert into their slots. This is easily done with a pair of needle nose pliers or similar tool.

![](images/Construction/Construction29.jpeg)

### Negative Battery Terminal

Insert the terminal into the battery case and push it all the way down while making sure the connection tab goes through the hole so the wire can be attached on the outside. The tab should be bent out a little to make soldering the wire easier.

![](images/Construction/Construction30.jpeg)
![](images/Construction/Construction31.jpeg)
![](images/Construction/Construction32.jpeg)


### Battery Positive Connector

Flatten the tabs and insert the positive connector into the slot. Bend the tab out to make soldering the wire easier.

![](images/Construction/Construction33.jpeg)
![](images/Construction/Construction34.jpeg)


### LED Connectors

Take two 3 pin LED connectors and insert into the base plate as shown.

![](images/Construction/Construction35.jpeg)
![](images/Construction/Construction36.jpeg)

### Power Switch

Solder wires to the power switch and assemble as shown. The long wire is 30 cm and the short one is 8 cm. The short wire goes to the voltage regulator. The long one will later go to the positive battery connector after running through the handle slot. Remember to put the switch nut on before soldering the wire to the regulator.

![](images/Construction/Construction37.jpeg)

### Add Joiner Strips to Base

Slide the battery case onto these rails with the positive battery tab towards the power supply end and on the top. This can be seen in the next photo. Glue can be added after the unit is completely assembled if the rails are not tight enough.

![](images/Construction/Construction38.jpeg)

### Connect Voltage Regulator to Negative Battery Contact

Use a 6 cm piece of wire to connect the negative battery terminal. It is the black wire in this photo.

![](images/Construction/Construction39.jpeg)

### Mount the Handle to the Battery Case

Using two jointer rails slide the handle onto the battery case. Glue can be added later if they are not tight enough.

![](images/Construction/Construction40.jpeg)
![](images/Construction/Construction41.jpeg)

### Positive Battery Cap

Push the long wire from the switch through the middle hole under the handle and solder it to the battery end connector for the positive connection.

![](images/Construction/Construction42.jpeg)


### Adjust the Voltage Regulator

Insert the batteries and slide the battery end connector on to the battery case. The voltage must be set to 5 V before connecting to the PCB. Solder two wires to the output side of about 6 cm length and connect a voltmeter. Push the switch on and measure the voltage. Turn the little brass screw until the voltage is very close to 5 V.

![](images/Construction/Construction43.jpeg)

### PCB Wiring

Cut an 18 cm length of 5 wire conductor and solder into the PCB holes as shown. I used this color coding:

- Black	BS
- Red	+5
- Green	GND
- Blue	L2
- White	L1

![](images/Construction/Construction44.jpeg)
![](images/Construction/Construction45.jpeg)


Insert the PCB into the top half of the case.

![](images/Construction/Construction46.jpeg)

### Final Voltage Regulator and LED Wiring

Solder all the appropriate wires together and cover with heat-shrink to prevent shorts.

The wires are:

- Regulator out GND(-), both white LEDs, green PCB
- Regulator out (+), both red LEDs, red PCB
- Green left LED (closest regulator in), white PCB
- Green right LED, blue PCB
- Regulator in (+), black PCB

![](images/Construction/Construction47.jpeg)
![](images/Construction/Construction48.jpeg)
![](images/Construction/Construction49.jpeg)

### Final Assembly

Screw the voltage regulator to the base. Fold the wires and screw the cover over the regulator. Attach the bottom PCB cover and slide the PCB box into the tray on the handle.

![](images/Construction/Construction50.jpeg)
![](images/Construction/Construction51.jpeg)

### LED Strip Wire

WS2812 LED strips are shipped with the wrong connector for the way the MIW uses them. The wires must be removed and the male gender connector needs to be connected. Trim the wires so they can be routed to the side as shown and carefully solder them to the LED strip. Routing the wires to the side helps to minimize the space between the strips when two LED strips are used. Note that it is also possible to feed the LED strips from the opposite end and changing the setting in the software. This can enable the two strips to fit tighter in the middle but requires longer wires to the far end of each strip. No photos are available for doing this.

![](images/Construction/Construction52.jpeg)
