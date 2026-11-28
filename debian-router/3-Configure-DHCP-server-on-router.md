## Introduction

In this step, I configured a DHCP server on my Debian router.

The goal is to automatically assign IP addresses to devices connected to the LAN network.

Without DHCP, I would need to configure an IP address manually on each device.

With DHCP, the router can automatically provide:

- An IP address
- A subnet mask
- A default gateway

## Install the DHCP Server

I used `isc-dhcp-server` to provide the DHCP service.

First, I installed the package:

```bash
sudo apt update
sudo apt install isc-dhcp-server
```

## Configure the DHCP Server

The main configuration file is:

```
/etc/dhcp/dhcpd.conf
```

I edited this file:

```bash
sudo vim /etc/dhcp/dhcpd.conf
```

I added the following configuration:

```
subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.100 192.168.10.200;
    option routers 192.168.10.254;
}

subnet 192.168.20.0 netmask 255.255.255.0 {
    range 192.168.20.100 192.168.20.200;
    option routers 192.168.20.254;
}
```

![DHCP configuration](screenshots/20-configure-DHCP-server.png)


### Understanding the configuration

- `subnet`: Defines the LAN network.
    
- `netmask`: Defines the network mask.
    
- `range`: Defines the IP addresses that the DHCP server can assign to clients.
    
- `option routers`: Defines the default gateway. In my lab, it is the LAN IP address of the Debian router.    

I configured two different subnets because my router has two LAN interfaces.

**Note:** I did not configure DNS servers in this file. The DHCP server currently provides IP addresses and default gateways, but not DNS server addresses.

## Configure the DHCP Network Interfaces

The DHCP server must listen on the LAN interfaces.

My router has the following network interfaces:

![Network interfaces of the router](screenshots/21-check-interface-router.png)

I edited the following file:

```bash
sudo nano /etc/default/isc-dhcp-server
```

I configured the LAN interfaces:

```
INTERFACESv4="enp0s8 enp0s9"
```

![DHCP network interfaces configuration](screenshots/22-configure-DHCP-network.png)

## Validate and Start the DHCP Service

Before starting the service, I checked the DHCP configuration for syntax errors:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

After checking the configuration, I restarted the DHCP service:

```bash
sudo systemctl restart isc-dhcp-server
```

I also enabled the service to start automatically when the router boots:

```bash
sudo systemctl enable isc-dhcp-server
```

To check the service status:

```bash
sudo systemctl status isc-dhcp-server
```

![Starting the DHCP service](screenshots/23-start-DHCP-service.png)

## Test the DHCP Server

To test the DHCP server, I started my Debian client and configured its network interface to use DHCP.

I edited the following file on the client:

```bash
sudo vim /etc/network/interfaces
```

I configured the network interface to obtain its IP address automatically using DHCP.

![Configuration of the client interface for the DHCP](screenshots/24-configuration-network-client-to-DHCP.png)

Then, I rebooted the client machine:

```bash
sudo reboot
```

After the reboot, I used the following commands to check the network configuration:

```bash
ip addr
ip route
```

- `ip addr`: Displays the network interfaces and their IP addresses.
- `ip route`: Displays the routing table and the default gateway.

![check the client interfaces after the DHCP configuration](screenshots/25-check-client-interfaces.png)

### Test network connectivity

I also tested the network connection:

```bash
ping 192.168.10.254
ping 1.1.1.1
ping 8.8.8.8
```

![Check the connectivity of the client](screenshots/26-check-connectivity.png)

These tests check:
- Connection between the client and the router.
- Internet connectivity using public IP addresses.

## Result

The DHCP server is now working on my Debian router.

My client can automatically receive its network configuration without manual settings.

My Debian router now provides:
- DHCP: Automatically assigns IP addresses to LAN clients.
- Routing: Connects the LAN network to the WAN network.
- NAT: Allows LAN clients to access the Internet through the router.
