# Overview

The Smartmeter dashboard was created with [Grafana](https://grafana.com/), a popular and easy to use tool for visualization of sensor data in the IoT world.

![Fig: Smartmeter dashboard](resources/grafana/grafana-dashboard.png)

# Installation

Arch Linux Package:
```
$ yaourt -S grafana-bin
```
Enable the systemd unit:
```
$ systemctl enable grafana
$ systemctl start grafana
```

# Configuration

The web interface is available at http://YOUR-IP-ADDRESS:3000/login. Log into Grafana using the default credentials "admin" with password "admin".