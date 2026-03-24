# Project Notes — Inter-VLAN Routing (Router-on-a-Stick)

## Objective
Implement inter-VLAN routing using a single router interface with 802.1Q sub-interfaces (router-on-a-stick) to enable communication between multiple VLANs while maintaining proper network segmentation.

## Network Design Overview
- VLAN 10: Finance (192.168.10.0/24)
- VLAN 20: Staff (192.168.20.0/24)
- VLAN 30: Admin (192.168.30.0/24)
- One Cisco router connected to a switch via trunk port
- End devices placed on access ports based on VLAN assignment

## Key Configuration Concepts
- VLAN segmentation on Layer 2 switch
- 802.1Q trunking between switch and router
- Router sub-interfaces for each VLAN
- Static IP addressing on end devices
- Default gateway pointing to router sub-interface IP

## Assumptions
- Native VLAN remains VLAN 1 for simplicity in a lab environment
- No additional security hardening (ACL, DHCP snooping, etc.) implemented
- This project focuses on core VLAN and inter-VLAN routing functionality

## Validation Steps
- Verified VLAN-to-port mapping using `show vlan brief`
- Verified trunk status using `show interfaces trunk`
- Verified router sub-interfaces using `show ip interface brief`
- Confirmed inter-VLAN connectivity using ICMP ping between hosts

## Outcome
All VLANs are able to communicate through the router while remaining logically segmented at Layer 2. The implementation demonstrates a foundational enterprise networking scenario commonly used in small to medium environments.

## Possible Enhancements
- Implement ACLs to restrict inter-VLAN traffic
- Change native VLAN to a non-default VLAN
- Add DHCP service per VLAN
- Extend topology with additional switches
