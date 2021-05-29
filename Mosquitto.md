# Overview

I have chosen the [Eclipse Mosquitto](https://mosquitto.org/) MQTT broker because of the good [API documentation](https://mosquitto.org/api/files/mosquitto-h.html) and its simplicity to use (C API). I suspect any other MQTT implementation, i.e. [PAHO](https://www.eclipse.org/paho/), would work equally well although I haven't tried any other apart from Mosquitto. 

# Installation

Arch Linux package:
```
$ yaourt -S mosquitto
```

# Configuration

The Mosquitto broker has many configuration options and optionally supports password authentication and TLS connection encryption security. For Smartmeter without TLS security only a very basic set of options needs to be enabled:

```
$ nano /etc/mosquitto/mosquitto.conf

listener 1883
password_file /etc/mosquitto/pwfile
```

The password file needs to be created:
```
$ mosquitto_passwd -c /etc/mosquitto/pwfile
$ mosquitto_passwd /etc/mosquitto/pwfile mqtt mqtt
```

For optional TLS connection encryption additionally the following keys need to be enabled:
```
listener 8883
certfile /etc/mosquitto/ssl/cert.pem
keyfile /etc/mosquitto/ssl/privkey.pem
dhparamfile /etc/mosquitto/ssl/dhparam.pem
cafile /etc/ssl/certs/ca-certificates.crt
```

For the Diffie-Hellman (DH) key-exchange parameters:
```
$ openssl dhparam -out /etc/mosquitto/ssl/dhparam.pem 2048
```