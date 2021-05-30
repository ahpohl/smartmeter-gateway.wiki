# Overview

From the [Node-RED](https://nodered.org/) website: "Node-RED is a programming tool for wiring together hardware devices, APIs and online services in new and interesting ways. It provides a browser-based editor that makes it easy to wire together flows using the wide range of nodes in the palette that can be deployed to its runtime in a single-click."

I have chosen Node-RED for this project because it makes it very easy to glue together the different components that make up the complete Smartmeter. The Node-Red mqtt client subscribes to the `smartmeter/state` topic and forwards the Smartmeter json string to the PostgresQL client node. The flow optionally subscribes to the `smartmeter/status` topic and sends an email alert when the online/offline status of the Smartmeter changes.

![Fig: Node Red flow screenshot](resources/nodejs/node-red-flow.png)

# Installation

