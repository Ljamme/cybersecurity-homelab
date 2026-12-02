# VoIP Lab with Cisco Packet Tracer
category: Other
summary: A step-by-step guide to configuring Voice over IP (VoIP) using a Cisco router, switch, and IP phones.

## Introduction to VoIP
Today I will talk about VoIP (Voice over Internet Protocol). VoIP is a technology that lets you make voice calls over the internet. 

For this lab, I will use the Cisco Packet Tracer simulation with:
* 1 Router (2911)
* 1 Switch (2960-24)
* 2 IP Phones (7960)
* Ethernet cables

Everyday communication uses apps like WhatsApp, Facebook, Discord, Snapchat, and Instagram. In enterprise networking, we use a **PABX** (Private Automatic Branch Exchange), which is organized by a private company. It is also known as a PBX (Private Branch Exchange).

You can download Packet Tracer here: [Cisco NetAcad Packet Tracer](https://www.netacad.com/fr/courses/packet-tracer) (You must register with a valid Gmail address).

## Physical Setup
In the physical view of the IP Phone, you will see two Ethernet ports at the back. These ports support **PoE (Power over Ethernet)**, meaning the phone receives both data and power through the Ethernet cable. You can use the "Zoom in" and "Zoom out" features to explore the device.

## Router Configuration
Here are the commands used to configure the Router for DHCP and VoIP services:

```text
Router>enable
Router#configure terminal
Router(config)#interface fastEthernet 0/0
Router(config-if)#ip address 192.168.10.1 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#exit

Router(config)#ip dhcp pool VOIP
Router(dhcp-config)#network 192.168.10.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.10.1
Router(dhcp-config)#option 150 ip 192.168.10.1
Router(dhcp-config)#exit

Router(config)#telephony-service
Router(config-telephony)#max-ephones 3
Router(config-telephony)#max-dn 3
Router(config-telephony)#ip source-address 192.168.10.1 port 2000
Router(config-telephony)#auto assign 1 to 2
Router(config-telephony)#exit

Router(config)#ephone-dn 1
Router(config-ephone-dn)#number 001
Router(config-ephone-dn)#end

Router#copy running-config startup-config
