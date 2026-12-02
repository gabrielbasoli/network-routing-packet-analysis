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

```text
PC0 (192.168.1.10)
        |
       SW1
        |
   G0/0 - R1 - G0/1
                  |
                 SW2
                  |
         PC1 (192.168.2.20)
```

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
