# Debian Router

## Overview

This section documents the setup of a Debian virtual machine configured as a router in my Virtual HomeLab.

The router connects two internal networks and provides internet access to internal machines. It also handles network traffic using NAT and firewall rules, and provides automatic IP configuration through DHCP.

The goal is to understand how routing and basic network services work in a Linux environment.

## Network Configuration

|Network|Router IP|
|---|---|
|Internal Network 1|`192.168.10.254`|
|Internal Network 2|`192.168.20.254`|

_Network topology diagram coming soon._

## Configuration Guides

The following guides document the different configuration steps:

1. [Configure Debian Router](1-Connect-a-client-and-a-server-together.md)
2. [Configure Internet Access Through the Router](./2-Internet-access-through-router.md)
3. [Configure DHCP Server on the Router](./3-Configure-DHCP-server-on-router.md)

## Technologies

- **Debian:** Linux operating system.
- **VirtualBox:** Virtualization platform.
- **nftables:** Firewall and NAT management.
- **ISC DHCP Server:** Automatic IP address assignment.

## Learning Objectives

- Understand IP routing and packet forwarding.
- Configure a Linux machine as a router.
- Understand NAT and firewall rules.
- Configure a DHCP server.
- Troubleshoot network connectivity.