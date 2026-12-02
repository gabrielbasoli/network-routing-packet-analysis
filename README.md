# Network Routing & Packet Analysis

## Project Overview

This hands-on networking lab was developed using Cisco Packet Tracer to demonstrate fundamental networking concepts, inter-network communication, Cisco IOS configuration and packet analysis.

The project is part of my practical learning journey in Cybersecurity, with a focus on Network Security, SOC and Blue Team fundamentals.

## Objectives

- Configure Cisco routers and switches using Cisco IOS.
- Implement IPv4 addressing and subnet configuration.
- Establish communication between different networks.
- Configure default gateways and switch management interfaces.
- Analyze Ethernet frames and IPv4 packets.
- Understand MAC address changes during routing.
- Analyze ICMP traffic and TTL behavior.
- Perform connectivity tests and network troubleshooting.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- Cisco 2911 Router
- Cisco Catalyst 2960 Switches
- IPv4
- Ethernet
- ARP
- ICMP

## Network Topology

![Network Topology](network-topology.png)

*Illustrative diagram of the network implemented in Cisco Packet Tracer.*

The network consists of two separate IPv4 subnets connected through a Cisco router.


## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| R1 | G0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| SW1 | VLAN 1 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| SW2 | VLAN 1 | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | FastEthernet0 | 192.168.2.20 | 255.255.255.0 | 192.168.2.1 |

## Router Configuration

```bash
enable
configure terminal
hostname R1

interface GigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface GigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

end
copy running-config startup-config
```

## Switch 1 Configuration

```bash
enable
configure terminal
hostname SW1

interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.1.1

end
copy running-config startup-config
```

## Switch 2 Configuration

```bash
enable
configure terminal
hostname SW2

interface vlan 1
ip address 192.168.2.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.2.1

end
copy running-config startup-config
```

## Network Verification

The following Cisco IOS commands were used to verify device configuration and network operation:

```bash
show ip interface brief
show ip route
show mac address-table
show running-config
```

Both networks were directly connected to the router, eliminating the need for static or dynamic routing protocols in this scenario.

## Packet Analysis

Cisco Packet Tracer Simulation Mode was used to inspect ICMP packets and Ethernet frames.

### Observed Packet Behavior

| Field | Router Inbound | Router Outbound |
|---|---|---|
| Source IP | 192.168.1.10 | 192.168.1.10 |
| Destination IP | 192.168.2.20 | 192.168.2.20 |
| Source MAC | 000A.4124.2352 | 0001.6368.3802 |
| Destination MAC | 0001.6368.3801 | 0002.17DB.0EA7 |
| TTL | 128 | 127 |
| Protocol | ICMP | ICMP |

### Key Findings

- Source and destination IP addresses remained unchanged during routing.
- The router replaced the Layer 2 source and destination MAC addresses.
- The TTL value decreased by one when the packet crossed the router.
- Layer 2 switches forwarded frames without decrementing the IP TTL.
- ARP supports IPv4-to-MAC address resolution on the local network.
- ICMP Echo Request and Echo Reply were used to validate connectivity.

## Connectivity Tests

| Source | Destination | Protocol | Result |
|---|---|---|---|
| PC0 | PC1 | ICMP | Successful |
| PC1 | PC0 | ICMP | Successful |
| SW1 | SW2 | ICMP | Successful |
| SW2 | SW1 | ICMP | Successful |

## Troubleshooting

During the laboratory, the following issues were identified and corrected:

| Issue | Resolution |
|---|---|
| Incorrect IPv4 configuration | Reviewed and corrected host addressing |
| Incorrect physical interface connection | Reconnected the cable to the intended router and switch interfaces |

These activities reinforced the importance of verifying physical connectivity, logical addressing and device configuration.

## Cybersecurity Relevance

Understanding network communication is essential for cybersecurity operations, particularly in:

- Security Operations Centers (SOC)
- Network traffic analysis
- Network monitoring
- Incident investigation
- Network troubleshooting
- Blue Team operations

This laboratory provides a foundation for understanding normal network behavior and identifying potential anomalies in future security monitoring scenarios.

## Skills Developed

- Cisco IOS configuration
- IPv4 addressing
- Network routing and switching
- Default gateway configuration
- ARP and ICMP fundamentals
- Ethernet frame analysis
- Packet inspection
- Network troubleshooting
- Technical documentation


## Technical Evidence

The following screenshots document the configuration, connectivity validation and packet analysis performed in Cisco Packet Tracer.

### 1. Router Interface Status

Command: `show ip interface brief`

Both GigabitEthernet interfaces are correctly configured and operational (up/up), enabling communication between the two IPv4 networks.

![Router Interface Status](evidence/router-interface-status.png)

### 2. Routing Table

Command: `show ip route`

The routing table confirms that both IPv4 networks are directly connected to the router. No additional static routes are required for communication between these subnets.

![Router Routing Table](evidence/router-routing-table.png)

### 3. MAC Address Table

Command: `show mac address-table`

The switch dynamically learns source MAC addresses and associates them with their respective physical interfaces.

![MAC Address Table](evidence/mac-address-table.png)

### 4. ARP Table

Command: `arp -a`

The ARP table demonstrates the association between the default gateway IPv4 address and its corresponding MAC address. When communicating with a remote network, the host forwards Ethernet frames to its default gateway.

![ARP Table](evidence/arp-table.png)

### 5. ICMP Connectivity Test

Command: `ping 192.168.2.20`

Connectivity between PC0 and PC1 was successfully validated. After an initial timeout, subsequent tests achieved 0% packet loss, confirming successful inter-network communication.

![ICMP Connectivity Test](evidence/icmp-connectivity-test.png)

### 6. Inbound Packet Analysis

The inbound ICMP Echo Request was inspected at the router using Simulation Mode.

Observed characteristics:

- Source IP: 192.168.1.10
- Destination IP: 192.168.2.20
- Source MAC: 000A.4124.2352
- Destination MAC: 0001.6368.3801
- TTL: 128
- ICMP Type: 8 (Echo Request)

![Inbound PDU](evidence/icmp-inbound-pdu.png)

### 7. Outbound Packet Analysis

After routing the packet, the router creates a new Ethernet frame for the destination network.

Observed characteristics:

- Source IP: 192.168.1.10
- Destination IP: 192.168.2.20
- Source MAC: 0001.6368.3802
- Destination MAC: 0002.17DB.0EA7
- TTL: 127
- ICMP Type: 8 (Echo Request)

![Outbound PDU](evidence/icmp-outbound-pdu.png)

### Packet Analysis Summary

| Field | Inbound | Outbound |
|---|---|---|
| Source IP | 192.168.1.10 | 192.168.1.10 |
| Destination IP | 192.168.2.20 | 192.168.2.20 |
| Source MAC | 000A.4124.2352 | 0001.6368.3802 |
| Destination MAC | 0001.6368.3801 | 0002.17DB.0EA7 |
| TTL | 128 | 127 |

The analysis demonstrates that Ethernet MAC addresses change during routing, while the original source and destination IP addresses remain unchanged in this scenario. The router also decrements the TTL by one.

These observations reinforce fundamental packet analysis skills relevant to Network Security, SOC operations, Blue Team and network troubleshooting.


## Project Status

- Network topology configured
- Inter-network communication validated
- Packet behavior analyzed
- Connectivity tests completed

## Author

Gabriel Henrique Guadallini Basoli

Cybersecurity Student | Network Security | SOC | Blue Team

## Disclaimer

This project was developed in a simulated educational environment using Cisco Packet Tracer as part of guided practical cybersecurity and networking studies.
