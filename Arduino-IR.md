# Overview

Initially the Smartmeter IR signal was read with an Arduino and a phototransistor.

![Arduino IR](./resources/ir-dongle/IR_Arduino.png)

# Board and schematic

The schematic is very simple and only need one transistor, a resistor and the phototransistor to work. The LED and the second transistor is optional. For the phototransistor I used a SFH309 from Osram, which is IR sensitive and blocks the ambient light. The Arduino is run in constant reset and does not need a firmware. It operates purely as a USB to UART bridge. 

![Arduino bread board](./resources/ir-dongle/IR_Arduino_schem.png)

The phototransistor was soldered on a small piece of strip board with a long flat ribbon cable connecting the sensor to the breadboard. Everything else was built on bread board with jumper wires.

![Arduino bread board](./resources/ir-dongle/IR_Arduino_bb.png)