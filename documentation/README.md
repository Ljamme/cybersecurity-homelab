# pfSense Installation

This document describes the installation of pfSense in the cybersecurity home lab.

## Environment

Virtualization platform: VMware Workstation  
Firewall: pfSense  
Network mode: NAT (WAN) and Host-only (LAN)

## Installation Steps

1. Download pfSense ISO.
2. Create a new virtual machine in VMware.
3. Allocate:
   - 2 GB RAM
   - 20 GB disk
4. Attach the pfSense ISO and start the VM.
5. Follow the installer and select default options.

## Network Configuration

WAN Interface:
192.168.100.x (VMware NAT)

LAN Interface:
192.168.10.1

## Web Interface

Access the firewall using:

https://192.168.10.1

Default credentials:
admin / pfsense
