# Infrared dongle to read Smartmeter IR signal

## Schematic and board layout

The schematic is based on the [FT232RL](https://ftdichip.com/products/ft232rl/) USB full speed to serial UART protocol converter chip from FTDI. Initially I used the [MCP2221](https://www.microchip.com/wwwproducts/en/MCP2221) I2C/UART USB bridge from Microchip (in DIP package) until I found out that it doesn't support the required 7-bit data mode. The OD-type Smartmeter installed in my house sends data with the following parameters:

* baud rate: 9600
* data bits: 7
* parity: even
* stop bits: 1

The IR signal from the energy meter is received with an Osram SFH309 phototransistor and converted to digital TTL level using a LM324 operation amplifier. The op amp circuit is working as a voltage comparator giving non-inverting Schmitt trigger output. The full schematic is shown here:

![IR dongle schematic](https://github.com/ahpohl/smartmeter/blob/development/resources/ir-dongle/schematic.png)

The bill of materials is given in table 1. [ref bill of materials]. Most parts were purchased from Reichelt Electronik.

## PCB process

The board layout was created from the schematic using EAGLE CAD [ref EAGLE cad] and the CAM output loaded in Gerbv for printing [ref to gerbv]. Gerbv allows to stack the layers so that the resulting printout could be used directly as the negative film:

1. profile layer: black
2. drill and holes: white
3. copper bottom layer: black

The layout was printed onto transparent paper and the photo positive PCB exposed to UV light for 45 seconds. The exposed PCB was developed using NaOH for 2:30 minutes and etched in NaPS for about 30 min. in a plastic tray. The materials used are given in Table 2. [ref utilities and materials].

After drilling the holes with a battery powered screwdriver the components were soldered onto the PCB. Unfortunately the FT232RL is not available as a through hole DIP package. A good tutorial for soldering the SMD chip I found on youtube. [https://youtu.be/-l5D2em4PBI]. The SMD pads were thoroughly cleaned with isopropyl alcohol and pre-tinned before soldering as shown in the video.

The final board looks pretty decent [figure]. The dimensions for the case holes and cutouts are given in the Smartmeter manual. [ref].
 