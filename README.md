# Networking-Lab

Technologies: Cisco Packet Tracer, Windows Server 2025 (Simulated), VLANs, Layer 2/3 Security.

## Overview

The implementation of a secure corporate network infrastructure is demonstrated by this project. From initial setup and department segmentation to mitigating sophisticated security threats like Rogue DHCP and unauthorized device access, it covers the entire lifecycle of an IT ticket.

## Infrastructure Setup
1. Network Topology & Segmentation
   
To guarantee redundancy and scalability, I created a three-tier architecture (Edge, Core, and Access).

- VLAN 10 (HR): Gateway 192.168.10.1
- VLAN 20 (Finance): Gateway 192.168.20.1
- Core Routing: A Cisco 3560 Multilayer Switch was used to implement inter-VLAN routing

2. Corporate Server Configuration (DHCP & DNS)
   
Configured a centralized Corp-Server to automate IP assignment.

- Reduced manual IP configuration errors by 100% using DHCP Pools.
- PC-Finance and PC-HR successfully receive IPs in their respective subnets via the ip helper-address command on the Core Switch.

## Security

1. Port Security
   To prevent unauthorized hardware from connecting to the office wall jacks, I implemented Port Security.

- Connected an unauthorized "Attacker" Server.
- The switchport immediately entered a shutdown state (Red Light), effectively blocking the intruder.
     
3. Departmental Privacy (ACLs)
   Implemented Extended Access Control Lists (ACLs) to ensure the Finance department's sensitive data is unreachable by the HR department.
   
 - Ping from PC-HR to Finance-Server returns Destination Host Unreachable.

## Advanced Troubleshooting

1. Rogue DHCP Mitigation

   Simulated a "Shadow IT" scenario where an unauthorized server was plugged into the network and began handing out false gateway information.

- A rogue server redirected traffic to 192.168.10.50.
- Implemented DHCP Snooping.
- By setting Fa0/24 as a Trusted Port, the switch automatically dropped the rogue "DHCP Offer" packets.

# Technical Evidence

## ARP Table Verification

This table proves the switch is correctly mapping Layer 3 IPs to Layer 2 MAC addresses.
```
Core-Switch>show arp
Internet  192.168.10.101          57  0001.C912.B7D8  ARPA   Vlan10
Internet  192.168.20.100          11  00D0.D373.9C59  ARPA   Vlan20
```
## DHCP Snooping Binding

Proves the switch is actively monitoring and securing IP assignments.
```
Access-01>show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  --------------------
00:D0:D3:73:9C:59   192.168.10.101   86400       dhcp-snooping   10    FastEthernet0/1
```

<img width="1888" height="726" alt="Networking" src="https://github.com/user-attachments/assets/7f982e97-20c9-4538-a435-e7c9c2bd586b" />

