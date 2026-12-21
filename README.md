# enterprise-multisite-network-security
Public repository · Networking · Cybersecurity · Cisco Packet Tracer
# Enterprise Multi-Site Network Infrastructure with Network Security Implementation

## Project Overview

Designed and implemented a simulated enterprise network infrastructure connecting three office locations: Chennai, Bangalore and Hyderabad, using Cisco Packet Tracer.

The project demonstrates enterprise network design, VLAN segmentation, dynamic routing, WAN connectivity, network security, redundancy and network monitoring.

## Network Architecture

- Chennai – Headquarters
- Bangalore – Branch Office 1
- Hyderabad – Branch Office 2
- Simulated ISP and external server

## Technologies Implemented

- Cisco Packet Tracer
- VLANs and IEEE 802.1Q trunking
- Inter-VLAN routing
- OSPF dynamic routing (Area 0)
- NAT/PAT
- Extended Access Control Lists
- DHCP and DNS
- SSH Version 2
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Sticky MAC Port Security
- Rapid PVST+
- LACP EtherChannel

## Key Implementation Results

- Established OSPF FULL adjacencies between CHNR1 and three neighboring routing devices.
- Verified 12 OSPF-learned internal routes on CHNR1.
- Achieved 40 successful ping replies across 10 recorded inter-site connectivity tests.
- Verified external server connectivity from the IT networks at all three locations.
- Successfully tested DNS resolution and HTTP access from all three IT locations.
- Implemented Guest VLAN isolation using extended ACLs.
- Demonstrated Port Security violation detection.
- Verified DHCP Snooping bindings and LACP EtherChannel operation.
- Tested STP root bridge selection and failover behavior.

## Network Security

The project includes Guest network isolation, SSH-based remote administration, DHCP Snooping, DAI configuration and MAC-based Port Security.

**Verification limitation:** DAI was configured and activated, but packet-level enforcement could not be independently demonstrated because Packet Tracer consistently reported zero inspection counters. OSPF authentication was not implemented.

## Repository Structure

```text
enterprise-multisite-network-security/
├── README.md
├── Packet-Tracer/
├── Documentation/
├── Topology/
├── Screenshots/
└── Results/
```

## How to Use

1. Download the Cisco Packet Tracer project file from the `Packet-Tracer` folder.
2. Open it using Cisco Packet Tracer.
3. Inspect the network topology and device configurations.
4. Refer to the documentation folder for implementation details and verification results.

## Project Status

Core network implementation and documented verification tests completed.

## Author

Saravanakumar A

## Tools

Cisco Packet Tracer | Cisco IOS CLI | Enterprise Networking | Network Security
