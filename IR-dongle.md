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

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

| Quantity | Type | Package| Supplier | Order No. |  
|---|---|---|---|
|1|     RS232-Interface-Brücke, USB zu UART|	SSOP-28|	FT 232 RL
|1|	Operationsverstärker, Quad, 1.2 MHz|	DIP-14 |	LM 324 N
|1|	IC-Sockel, 14-polig, superflach, gedreht, vergold| DIP-14|	GS 14P
|1|	Stiftleiste, 40-polig, Raster 2,54mm|	RM2.54	|	BKL 10120206
|1|	USB-Einbaubuchse, Serie B, gew., Printmontage|	USB-B |	USB BW
|1|	Einstellpotentiometer, liegend, 10 kOhm, 10 mm|		|	PT 10-L 10K
|1|	Fototransistor, NPN, 730...1120nm, 24°|	THT-3mm	|	SFH 309 FA
|1|	LED, 5 mm, bedrahtet, grün, 20 mcd, 30°|	THT-5mm	|	KBT L-7113GD
|1|	Bipolartransistor, NPN, 45V, 0,8A, 0,625W|	TO-92	|	BC 337-25
|1|	EMV Ferrit-Entstörfilter axial, 90 Ohm @ 100 MHz|	|	BEAD 4-90
|1|	Folienkondensator, 10nF, 250V, 100°C|	RM5.0	|MMK 10N 250
|3|	Keramik-Kondensator 100N|	RM5.0	|KERKO 100N
|1|	Keramik-Kondensator 10N	| RM2.5| |KERKO 10N
|1|	Elko, radial, 4,7 µF, 50 V, RM 2,5, 85°C, 2000 h, 20%|	RM2.5	|	M-A 4,7U 50-2
|2|	Elko, radial, 1,0 µF, 250 V, RM 2,5, 85°C, 2000h, 20%|		|	M-A 1,0U 250
|1|	Widerstand, Metallschicht, 2,0 MOhm, 0207, 0,6 W, 1%|	0207	|	METALL 2,00M
|1|	Widerstand, Metallschicht, 100 kOhm, 0207, 0,6 W, 1%|	0207	|	METALL 100K
|3|	Widerstand, Metallschicht, 13,0 kOhm, 0,6 W, 1%|	0207	| METALL 13,0K
|1|	Widerstand, Metallschicht, 10,0 kOhm, 0,6 W, 1%|	0207	| METALL 10,0K
|1|	Widerstand, Metallschicht, 270 Ohm, 0,6 W, 1%|	0207		| METALL 270
|1|	Kunststoffgehäuse, 129 x 40 x 26 mm|		|	SP 2090 SW
|1|	Fotoplatine, einseitig, 160x100mm, 1,5mm, 35µ|		| BEL 160X100-1


## PCB process

The board layout was created from the schematic using [EAGLE CAD](https://www.autodesk.com/products/eagle/free-download) and the CAM output loaded in [Gerbv](https://sourceforge.net/projects/gerbv/) for printing. Gerbv allows to stack the layers so that the resulting printout could be used directly as the negative film:

![Gerbv layers](https://github.com/ahpohl/smartmeter/blob/development/resources/ir-dongle/gerbv_layers.png)

The layout was printed onto transparent paper and the photo positive PCB exposed to UV light for 45 seconds (ProMa UV Belichter 1). The exposed PCB was developed using NaOH solution for 2:30 minutes and etched in NaPS solution for about 30 min. in a plastic tray. The materials used are given in Table 2. [ref utilities and materials].

After drilling the holes with a battery powered screwdriver the components were soldered onto the PCB. Unfortunately the FT232RL is not available as a through hole DIP package. A good tutorial for soldering the SMD chip I found on [youtube](https://youtu.be/-l5D2em4PBI). The SMD pads were thoroughly cleaned with isopropyl alcohol and pre-tinned before soldering as shown in the video.

The final board looks pretty decent [figure]. The dimensions for the case holes and cutouts are given in the Smartmeter [manual](https://github.com/ahpohl/smartmeter/blob/master/resources/ebz/ebz_manual.pdf). In order to enable the on-board LED, the programmable outputs of the FT232RL were changed with the [FT_PROG](https://ftdichip.com/utilities/) application:

* CBUS0: RXLED#
* CBUS1: TXLED#
 