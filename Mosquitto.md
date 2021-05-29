# Overview

I have chosen the [Eclipse Mosquitto](https://mosquitto.org/) MQTT broker because of the good [API documentation](https://mosquitto.org/api/files/mosquitto-h.html) and its simplicity to use (C API). I suspect any other MQTT implementation, i.e. [PAHO](https://www.eclipse.org/paho/), would work equally well although I haven't tried any other apart from Mosquitto. 

# Installation

Arch Linux package:
```
$ yaourt -S mosquitto
```

# Configuration

The Mosquitto broker has many configuration options and optionally supports password authentication and TLS connection encryption security. 

## Password authentication

For Smartmeter without TLS security only a very basic set of options needs to be enabled.
```
$ nano /etc/mosquitto/mosquitto.conf

listener 1883
password_file /etc/mosquitto/pwfile
```
The password file with default username `mqtt` and password `mqtt` needs to be created:
```
$ mosquitto_passwd -c -b pwfile mqtt mqtt
```

## Optional TLS security

For TLS connection encryption additionally the following keys need to be enabled:
```
listener 8883
certfile /etc/mosquitto/ssl/cert.pem
keyfile /etc/mosquitto/ssl/privkey.pem
dhparamfile /etc/mosquitto/ssl/dhparam.pem
cafile /etc/ssl/certs/ca-certificates.crt
```
The Diffie-Hellman (DH) key-exchange parameters need to be created:
```
$ openssl dhparam -out /etc/mosquitto/ssl/dhparam.pem 2048
```

# Automated startup

```
$ systemctl enable mosquitto
$ systemctl start mosquitto
```