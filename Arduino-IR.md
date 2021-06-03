# Overview

Initially the Smartmeter IR signal was read with an Arduino and a phototransistor.

![Arduino IR](./resources/ir-dongle/IR_Arduino.png)

# Schematic and board

The schematic is very simple needs only one transistor, a resistor and the phototransistor to work. The optional LED indicates when a datagram is received. For the phototransistor I used a SFH309 from Osram, which is sensitive in the IR range and blocks the ambient light. The Arduino operates purely as a USB to UART bridge and is held in constant reset (no firmware required). 

![Arduino bread board](./resources/ir-dongle/IR_Arduino_schem.png)

The phototransistor was soldered on a small piece of strip board. A long flat ribbon cable connects the IR sensor to the breadboard.

![Arduino bread board](./resources/ir-dongle/IR_Arduino_bb.png)