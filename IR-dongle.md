# Infrared dongle to read Smartmeter IR signal

## Schematic and board layout

The schematic is based on the [FT232RL](https://ftdichip.com/products/ft232rl/) USB full speed to serial UART protocol converter chip from FTDI:

![IR dongle schematic](https://github.com/ahpohl/smartmeter/blob/development/resources/ir-dongle/schematic.png)

The IR signal from the energy meter is received with an Osram SFH309 phototransistor and converted to digital TTL level using a LM324 operation amplifier. The op amp circuit is working as a voltage comparator giving non-inverting Schmitt trigger output.

Initially I used the [MCP2221](https://www.microchip.com/wwwproducts/en/MCP2221) I2C/UART USB bridge from Microchip (in DIP package) until I found out that it doesn't support the required 7-bit data mode. The OD-type Smartmeter installed in my house sends data with the following parameters:

* baud rate: 9600
* data bits: 7
* parity: even
* stop bits: 1

The bill of materials, parts were purchased from [Reichelt Electronik](https://www.reichelt.de/):

| Quantity | Type | Value | Package | Order No. |  
| --- | --- | --- | --- | --- |
| 1 | FT232RL USB to UART | | SSOP-28 | FT 232 RL |
| 1 | LM324 Operational amplifier | | DIP-14 | LM 324 N |
| 1 | IC socket | 14 pin | DIP-14 | GS 14P |
| 1 | Pin header | 40 pin | RM2.54 | BKL 10120206 |
| 1 | USB panel socket | | USB-B | USB BW |
| 1 | Potentiometer | 10K | 10mm | PT 10-L 10K |
| 1 | Phototransistor | 730...1120nm | THT-3mm | SFH 309 FA |
| 1 | LED green | 20 mcd | THT-5mm | KBT L-7113GD |
| 1 | Transistor NPN | 0.8A | TO-92 | BC 337-25 |
| 1 | EMC ferrite filter | 90R | | BEAD 4-90 |
| 1 | Film Capacitor | 10nF | RM5.0 | MMK 10N 250 |
| 3 | Ceramic capacitor | 100nF | RM5.0 | KERKO 100N |
| 1 | Ceramic capacitor | 10nF | RM2.5 | KERKO 10N |
| 1 | Capacitor | 4.7 µF | RM2.5 | M-A 4,7U 50-2 |
| 2 | Capacitor | 1 µF | RM2.5 | M-A 1,0U 250 |
| 1 | Resistor | 2M | 0207 | METALL 2,00M |
| 1 | Resistor | 100K | 0207 | METALL 100K |
| 3 | Resistor | 13K | 0207 | METALL 13,0K |
| 1 | Resistor | 10K | 0207 | METALL 10,0K |
| 1 | Resistor | 270R | 0207 | METALL 270 |
| 1 | ABS case enclosure | | 129x40x26 mm | SP 2090 SW |
| 1 | Photo PCB, single-sided | | 160x100 mm | BEL 160X100-1 |

## PCB process

The board layout was created from the schematic using [EAGLE CAD](https://www.autodesk.com/products/eagle/free-download) and the CAM output loaded in [Gerbv](https://sourceforge.net/projects/gerbv/) for printing:

![Gerbv layers](https://github.com/ahpohl/smartmeter/blob/development/resources/ir-dongle/gerbv_layers.png)

The negative layout was printed onto transparent paper and the positive photo PCB (Bungard) exposed to UV light for 45 seconds (ProMa UV Belichter 1). Instructions for processing the PCB can be found [here](https://www.bungard.de/images/downloads/anleitungen/pos_basis_anleitung_d.pdf). The exposed PCB was developed using NaOH solution for 2:30 minutes and etched in NaPS solution for about 30 min. in a plastic tray.

After cutting, sanding and drilling the holes with a battery powered screwdriver the components were soldered onto the PCB. Unfortunately the FT232RL is not available as a through hole DIP package. A good tutorial for soldering the SMD chip I found on [youtube](https://youtu.be/-l5D2em4PBI). The SMD pads were thoroughly cleaned with isopropyl alcohol and pre-tinned before soldering as shown in the video.

![board with smd enlargement](https://github.com/ahpohl/smartmeter/blob/development/resources/ir-dongle/board.png)

## Deployment

In order to enable the on-board LED, the programmable outputs C0 and C1 were swapped with the [FT_PROG](https://ftdichip.com/utilities/) application:

![FT Prog programmer](https://github.com/ahpohl/smartmeter/blob/development/resources/ir-dongle/FT_Prog.png)

The dimensions for the case holes and cutouts are given in the Smartmeter [manual](https://github.com/ahpohl/smartmeter/blob/master/resources/ebz/ebz_manual.pdf). The finished board inside the case looks like this:

![Board inside case](https://github.com/ahpohl/smartmeter/blob/development/resources/ir-dongle/inside_case.png)