# Overview

In Feb 2020 my analogue ferraris energy counter was replaced with a [smartmeter](https://www.ebzgmbh.de/), which has an IR sender diode at the top and sends consumption data every second.

![Elektronischer Basiszähler DD3](resources/ebz/eBZ_DD3_image_small.png)

There are two versions of the meter, the OD-types and the SM-types. According to the [manual](resources/ebz/ebz_manual.pdf), the OD-type which happens to be installed at my site, uses the following communication parameters: 9600 Baud, 7 data bits, even parity and 1 stop bit. The datagram looks like this:

```
$ picocom -b 9600 -d 7 -y e /dev/ttyUSB0

/EBZ5DD3BZ06ETA_107                # '/' start marker, serial number

1-0:0.0.0*255(1EBZ0100507409)      # custom ID
1-0:96.1.0*255(1EBZ0100507409)     # device ID
1-0:1.8.0*255(000125.25688570*kWh) # energy meter
1-0:16.7.0*255(000259.20*W)        # total power 
1-0:36.7.0*255(000075.18*W)        # L1 phase power
1-0:56.7.0*255(000092.34*W)        # L2 phase power
1-0:76.7.0*255(000091.68*W)        # L3 phase power
1-0:32.7.0*255(232.4*V)            # L1 phase voltage
1-0:52.7.0*255(231.7*V)            # L2 phase voltage
1-0:72.7.0*255(233.7*V)            # L3 phase voltage
1-0:96.5.0*255(001C0104)           # status
0-0:96.8.0*255(00104443)           # sensor lifetime in secs, 0x
!                                  # '!' end marker
```

# Installation

The Smartmeter daemon can be installed from source or through the Arch Linux package manager (no .deb package yet). 

From source:

```
git clone https://github.com/ahpohl/smartmeter.git
make
sudo make install
```

Arch Linux package:

```
yaourt -S smartmeter
```

# Configuration

The Smartmeter daemon is configured with a configuration file `/etc/smartmeter.conf`. At least the serial device of the IR dongle, the MQTT hostname, port and topic to publish to needs to be set. Optionally the daemon supports MQTT password authentication and TLS connection encryption (but no client certificates yet). I recommend enabling at least password authentication. TLS is probably not needed if the Smartmeter and the MQTT broker are located on the same internal network and not sending over the internet. The electricity tariff usually consists of two components, a price per kWh and a monthly (yearly) charge. Setting the price plan here enables automatic bill calculations later on.

```
$ nano /etc/smartmeter.conf

# Serial device of IR dongle
serial_device /dev/ttyUSB0

# MQTT broker hostname or IP address 
mqtt_broker localhost

# MQTT port, usually 1883 for plain connections and 8883 for TLS encrypted connections
mqtt_port 1883
#mqtt_port 8883

# MQTT topic to publish the output to
mqtt_topic smartmeter

# MQTT password authentication
mqtt_user mqtt
mqtt_password mqtt

# MQTT TLS connections
# either CA file or CA path must be given in order to enable TLS
# if both are given, then CA file takes preference
#mqtt_tls_cafile /etc/ssl/certs/ca-certificates.crt
#mqtt_tls_capath /etc/ssl/certs

# Electricity tariff
# basic rate per month and price per kWh
plan_basic_rate 14.66
plan_price_kwh 0.2426
```

# Startup

If the daemon is installed from source, I recommend running the daemon under a dedicated user `smartmeter` and enable some of the systemd `Protect*` sandboxing features. The Arch Linux package creates the user for you and contains a systemd service unit:

```
$ systemctl enable smartmeter.service
$ systemctl start smartmeter.service
```