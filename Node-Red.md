# Overview

[Node-RED][8] is a programming tool for wiring together hardware devices with an easy to use web interface. The Node-Red mqtt client subscribes to the `smartmeter/state` and `smartmeter/status` topics and forwards the Smartmeter json string to the PostgresQL client node. The flow is configured to send an email alert when the online/offline status changes.

![Fig: Node Red flow screenshot](resources/nodejs/node-red-flow.png)

# Installation

