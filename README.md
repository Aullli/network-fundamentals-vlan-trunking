# Inter-VLAN Routing using Cisco Packet Tracer

## Overview
This project demonstrates the implementation of inter-VLAN routing using the router-on-a-stick method. The goal is to allow communication between multiple VLANs while maintaining proper network segmentation, commonly used in enterprise and campus networks.

The lab was built and tested using Cisco Packet Tracer.

---

## Topology
The network consists of:
- 1 Router (sub-interfaces with 802.1Q encapsulation)
- 1 Layer 2 Switch
- 3 VLANs:
  - VLAN 10 — Finance
  - VLAN 20 — Staff
  - VLAN 30 — Admin
- 3 End devices (one per VLAN)

Refer to the `topology/` folder for visual diagrams and IP planning.

---

## IP Addressing Scheme

| VLAN | Department | Subnet | Gateway |
|-----|-----------|--------|---------|
| 10 | Finance | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Staff | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Admin | 192.168.30.0/24 | 192.168.30.1 |

---

## Key Configurations
- VLAN creation and access port assignment on the switch
- Trunk configuration using IEEE 802.1Q
- Router sub-interface configuration for each VLAN
- Static IP configuration on end devices
- Inter-VLAN routing verification

Configuration snippets are available in the `configs/` directory.

---

## Verification & Testing
The following checks were performed:
- VLAN mapping validation (`show vlan brief`)
- Trunk status verification (`show interfaces trunk`)
- Router interface validation (`show ip interface brief`)
- Inter-VLAN connectivity testing using ICMP ping

Screenshots of these validations are provided in the `verification/` folder.

---

## Tools Used
- Cisco Packet Tracer
- Draw.io (for topology and IP planning documentation)

---

## Conclusion
This project demonstrates a complete and functional inter-VLAN routing setup using standard Cisco networking practices. It reflects a real-world foundational network infrastructure scenario suitable for entry-level network and infrastructure roles.

---

## File Structure
Inter-VLAN-Routing-Packet-Tracer/
├── topology/
├── configs/
├── verification/
├── packet_tracer/
└── docs/

