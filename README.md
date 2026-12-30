# Cisco Four-Branch Enterprise Network – Packet Tracer

## Project Overview

This project implements a four-branch enterprise WAN network using Cisco Packet Tracer. Four branch offices are connected through a central Core Router using point-to-point serial links.

The network demonstrates enterprise routing, subnetting, WAN connectivity, EIGRP routing, route redistribution, SSH remote management and switch port security.

## Network Topology

- 1 Core Router – Cisco 1841
- 4 Branch Routers – Cisco 1841
- 4 Access Switches – Cisco 2950-24
- 8 End Devices – PCs

![Network Topology](docs/topology.png)

## Network Addressing

| Branch | LAN Network | Default Gateway | EIGRP AS |
|---|---|---|---|
| Branch 1 | 192.168.10.0/26 | 192.168.10.62 | 10 |
| Branch 2 | 192.168.10.64/26 | 192.168.10.126 | 20 |
| Branch 3 | 192.168.10.128/26 | 192.168.10.190 | 30 |
| Branch 4 | 192.168.10.192/26 | 192.168.10.254 | 40 |

Subnet mask: `255.255.255.192`

## WAN Addressing

| WAN Connection | Network | Branch IP | Core IP |
|---|---|---|---|
| Branch 1 – Core | 10.10.10.0/30 | 10.10.10.1 | 10.10.10.2 |
| Branch 2 – Core | 10.10.10.4/30 | 10.10.10.5 | 10.10.10.6 |
| Branch 3 – Core | 10.10.10.8/30 | 10.10.10.9 | 10.10.10.10 |
| Branch 4 – Core | 10.10.10.12/30 | 10.10.10.13 | 10.10.10.14 |

WAN subnet mask: `255.255.255.252`

## Technologies and Configurations

- IPv4 subnetting using /26 and /30 networks
- Cisco EIGRP routing
- Four separate EIGRP Autonomous Systems (AS 10, 20, 30 and 40)
- EIGRP redistribution on the Core Router
- PPP encapsulation on serial WAN interfaces
- SSH version 2 remote access
- Local username and password authentication
- Enable secret and login banners
- Five-minute EXEC timeout
- CLI command history configuration
- Switch port security with maximum one MAC address per access port
- Sticky MAC address learning

## Device Names

### Routers
- CORE-ROUTER
- BRANCH1
- BRANCH2
- BRANCH3
- BRANCH4

### Switches
- Switch0
- Switch1
- Switch2
- Switch3

## Verification Commands

```cisco
show ip interface brief
show ip route
show ip protocols
show ip eigrp neighbors
show interfaces serial 0/0/0
show ip ssh
show port-security
show port-security address
show running-config