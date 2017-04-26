## Specifications

* [LoraWan Specification 1.0](https://www.lora-alliance.org/portals/0/specs/LoRaWAN%20Specification%201R0.pdf)

## Hosted / SAAS backend

* [The Tings Network](https://www.thethingsnetwork.org/)
* [Loriot](https://www.loriot.io/) `Swiss Made`
* [Simfony Mobile](http://simfonymobile.com/simfony-lora-wan)
* [IOT-X by Stream Technologies](http://www.stream-technologies.com/lora/)

## Free Software (Linux)
### Gateway

* [Official packet forwarder](https://github.com/Lora-net/packet_forwarder)
* [Official gateway driver](https://github.com/Lora-net/lora_gateway)

### Network server

* [The Things Network](https://www.thethingsnetwork.org/wiki/Backend/Home)
* [LoRaWAN Server by gotthard](https://gotthardp.github.io/lorawan-server/) `erlang`
* [LoraServer.io](https://www.loraserver.io/) `go`
* [Compraison LoRaWAN Server by gotthard vs LoraServer.io](https://github.com/gotthardp/lorawan-server/issues/19)

## Libraries for end devices

* [Official LoraMac-node](https://github.com/Lora-net/LoRaMac-node)
* [LMIC LoraWAN in C by IBM Zurich](https://www.research.ibm.com/labs/zurich/ics/lrsc/lmic.html)

# Notes

We need to have a network latency lower than 1s.

## Loraserver by gotthard

- Single app application -> Good for small network
- Can only accept connexion via lora packet_forwarder: unsafe [issues](https://github.com/gotthardp/lorawan-server/issues/63) -> we need to use a VPN

## Loraserver.io

- Use MQTT to forward message from gateway to server -> No need to VPN

## Todo

- Compare perf/latency between mqtt/ssl over ethernet and udp + vpn



