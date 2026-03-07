# Network Architecture

This diagram represents the architecture of the cybersecurity home lab.

The lab uses pfSense as the central firewall to control traffic between
the internet and the internal network.

Internet traffic enters through the WAN interface of the firewall.
The WAN interface is connected to the VMware NAT network.

WAN Network:
192.168.100.0/24

The firewall then routes traffic to the internal LAN network.

LAN Network:
192.168.10.0/24

The LAN interface has the IP address:
192.168.10.1

Internal lab machines connect to the firewall through a virtual switch.
These machines simulate a small enterprise environment for practicing
network security and firewall configuration.

Components in the lab include:

- pfSense firewall
- Internal workstation
- Security testing machine
- Virtual network switches

This architecture allows the lab to simulate real-world network security
scenarios such as traffic filtering, firewall rules, and network
segmentation.
