# Overview

Initially I have built a [circuit on a breadboard](Arduino-breadboard) with a phototransistor at the end of a long wire connected to an Arduino UNO. It worked great for a while, but then I decided to build a more permanent circuit on a self made PCB. The Arduino was replaced with a FT232RL USB to UART bridge ([datasheet](resources/ir-dongle/FT232R_v104.pdf)). The final assembly on top of the Smartmeter looks like this:

![IR dongle](resources/ir-dongle/smartmeter-full.png)

# Schematic and board layout

I designed the [circuit](resources/ir-dongle/IR_sensor.sch) and [board](resources/ir-dongle/IR_sensor.brd) using the popular [EAGLE sofware](https://www.autodesk.com/products/eagle/free-download) from Autodesk. The IR signal from the energy meter is received with an Osram SFH309 phototransistor and converted to digital TTL level using a LM324 operation amplifier. The op amp circuit is working as a voltage comparator giving non-inverting Schmitt trigger output. The TX signal is connected to the FT232RL, which transmits the signal to the USB host. The shield of the USB socket is connected directly to GND (see [Troubleshooting](#troubleshooting)). Initially I used the [MCP2221](https://www.microchip.com/wwwproducts/en/MCP2221) I2C/UART USB bridge from Microchip (in DIP package) until I found out that it doesn't support the 7-bit data mode required by the OD-type Smartmeter.

![IR dongle schematic](resources/ir-dongle/schematic.png)

The final board layout looks like this:

![IR dongle schematic](resources/ir-dongle/board-layout.png)

Bill of materials with order numbers from [Reichelt Elektronik](https://www.reichelt.de/) required to build the circuit:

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
| 1 | Resistor | 100K | 0207 | METALL 100K |
| 3 | Resistor | 13K | 0207 | METALL 13,0K |
| 1 | Resistor | 10K | 0207 | METALL 10,0K |
| 1 | Resistor | 270R | 0207 | METALL 270 |
| 1 | ABS case enclosure | | 129x40x26 mm | SP 2090 SW |
| 1 | Photo PCB, single-sided | | 160x100 mm | BEL 160X100-1 |

# PCB process

The [CAM output](resources/ir-dongle/CAMOutputs.zip) from the EAGLE CAM processor was loaded into [Gerbv](https://sourceforge.net/projects/gerbv/). Gerbv allows to overlay different CAM layers making up the final layer mask. Specifically, you need to overlay the profile, drill and bottom copper layers and choose black, white and black colors, respectively. Make sure to disable the "Show cross on drill holes" option in the View menu. The layer mask was printed onto [transparent paper](https://www.amazon.de/Hahnem%C3%BChle-10622701-Transparentpapierbl%C3%B6cke-Skizzenpapierbl%C3%B6cke-transparentBlock/dp/B000PVFG7Q).

![Gerbv layers](resources/ir-dongle/gerbv_layers.png)

Further Instructions for processing the PCB can be found [here](resources/ir-dongle/pos_basis_anleitung_d.pdf). To make the PCB, the following steps were done: 
* The printed layer mask was laid flat onto the glass of a [ProMa UV Belichter 1](https://www.reichelt.de/uv-belichtungsgeraet-nutzflaeche-160x250mm-uv-belichter-1-p22190.html?&trstct=pos_1&nbc=1) with the printed side pointing towards the PCB
* The [positive photo PCB](https://www.reichelt.de/fotoplatine-einseitig-160x100mm-1-5mm-35--bel-160x100-1-p33767.html?&nbc=1) (160x100mm) was exposed to UV light for 45 seconds.
* The exposed PCB was developed using [NaOH](https://www.reichelt.de/de/de/shop/produkt/entwickler_natriumhydroxid_1_kg-396207) solution for 2:30 minutes followed by etching in [NaPS](https://www.reichelt.de/de/de/shop/produkt/_etzmittel_natriumpersulfat_600_g_-23424) solution for about 30 min.

After cutting, sanding and drilling (with a battery powered screwdriver) the components were soldered onto the PCB. A good tutorial for soldering the FT232RL SMD chip I found on [youtube](https://youtu.be/-l5D2em4PBI). The SMD pads were thoroughly cleaned with [isopropyl alcohol](https://hoefer-shop.de/technische-chemikalien/isopropanol/1-liter) and pre-tinned before soldering as shown in the video. The dimensions for the case holes and cutouts are given in the Smartmeter [manual](resources/ebz/ebz_manual.pdf).

![board](resources/ir-dongle/board.png)

# Deployment

In order to enable the on-board LED, the programmable outputs C0 and C1 need to be swapped (C0->RXLED#, C1->RXLED#) using the [FT_PROG](https://ftdichip.com/utilities/) application as shown in the screenshot:

![FT Prog programmer](resources/ir-dongle/FT_Prog.png)

# Troubleshooting

## Random USB disconnects ("disabled by hub (EMI?)")

**Symptom:** The dongle drops off the USB bus several times a day and re-enumerates within a fraction of a second. The kernel log shows:

```
usb usb5-port1: disabled by hub (EMI?), re-enabling...
usb 5-1: USB disconnect, device number 7
ftdi_sio ttyUSB1: error from flowcontrol urb
ftdi_sio ttyUSB1: FTDI USB Serial Device converter now disconnected from ttyUSB1
usb 5-1: new full-speed USB device number 8 using ohci-platform
```

Any program reading the meter has to reopen the serial port afterwards. Use the stable `/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_<serial>-if00-port0` path, because the `ttyUSB` number can change.

To check how often it happens and when:

```
journalctl _TRANSPORT=kernel --since "-7d" | grep 'disabled by hub'
```

In my case it happened 5 to 13 times a day, only in the morning and evening, and always at the same second within a 10-minute slot (e.g. `06:53:07`, `07:23:07`). Timestamps on such a fixed grid point to a load that is switched on a timer.

**Cause:** The source was the domestic hot water circulation pump of the heat pump. It runs in interval mode `6x3min` (3 minutes on, every 10 minutes, within the time program), switched by a relay in the heat pump controller. I recorded the pump state from EMS-ESP (`dhw.circ`) and compared it with the disconnects: 114 of 130 disconnects happened exactly when the relay switched the pump **off**. Switching off a motor produces a fast burst of spikes on the house wiring. It coupled into the 5 m USB cable, which runs next to the main supply cable into the electrical cabinet.

The original schematic made the dongle more sensitive: the shield of the USB socket was connected through C3 (10 nF) to **VCC** and through R3 (2 MΩ) to GND. Interference picked up by the cable shield was fed straight into the 5 V supply of the FT232RL. This is fixed in the current schematic: the shield is connected directly to GND, R3 is gone, and C3 stays as an additional 10 nF capacitor between VCC and GND. On an existing board, desolder R3 and solder a wire link into its place.

**Fix:**

* Shield to GND (see above). On its own this did not reduce the number of disconnects, but it is required for the cable shield to work.
* I replaced the old 5 m printer cable with a double shielded USB 2.0 cable (foil and braid) with a ferrite at the host end, and added a clip-on ferrite at the dongle end. Since then there have been no disconnects at all.

**If the problem persists:**

* Keep the USB cable as short as possible and away from mains cables. Cross them at right angles where unavoidable.
* Fix the cause at the source with an RC snubber (e.g. KEMET PMR209, 100 Ω + 100 nF, 250 VAC) across the pump output terminals. This is mains work: have an electrician do it.
* As a temporary test, set the circulation pump to continuous mode (EMS-ESP `dhw.circmode` = `continuous`). If the disconnects stop, the pump is confirmed as the source.

The same switching spikes also caused occasional dropouts of another USB serial adapter on the same host (RS485 to the inverter). Both were fixed by the cable and ferrite change.
