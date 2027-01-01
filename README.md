# Secure Self-Healing Enterprise Network Using OSPF

## Project Overview
Designed and simulated a secure enterprise network using Cisco Packet Tracer. The network connects three departments — HR, Engineering and Finance — using three routers and OSPF dynamic routing.

The project demonstrates dynamic routing, access control and automatic route recovery when a network link fails.

## Objectives
- Build a multi-router enterprise network.
- Configure OSPF for dynamic routing.
- Implement ACL rules to restrict HR-to-Finance traffic.
- Test network connectivity between departments.
- Demonstrate automatic routing recovery after a link failure.

## Network Architecture
- 3 Routers
- 6 PCs
- 3 Departmental LANs
- OSPF dynamic routing
- Extended Access Control List (ACL)
- Redundant router connections

## IP Addressing

| Department | Network | Default Gateway |
|---|---|---|
| HR | 192.168.10.0/24 | 192.168.10.1 |
| Engineering | 192.168.20.0/24 | 192.168.20.1 |
| Finance | 192.168.30.0/24 | 192.168.30.1 |

## Technologies Used
- Cisco Packet Tracer
- OSPF (Open Shortest Path First)
- IPv4 Addressing
- Extended ACL
- Router Configuration
- Network Troubleshooting

## Security Implementation
An extended ACL named `BLOCK_HR_FINANCE` was configured on Router0 to block traffic from the HR network to the Finance network while permitting other IP traffic.

**Note:** This is a stateless ACL. It also affects Finance-initiated traffic to HR when reply packets are evaluated by the same rule.

## OSPF Failover Testing
1. Verified connectivity between Engineering and Finance.
2. Disconnected the direct Router0–Router2 link.
3. Verified that OSPF selected an alternate route through Router1.
4. Confirmed successful connectivity during the link failure.
5. Reconnected the direct link and verified OSPF neighbour recovery and route restoration.

## Test Results
- HR-to-Finance traffic: Blocked as intended.
- Engineering-to-Finance connectivity: Successful.
- OSPF neighbours: FULL state after convergence.
- Alternate route during link failure: Verified.
- Connectivity after link restoration: 0% packet loss.

## What I Learned
- Configuring routers and IP addressing.
- Understanding OSPF neighbour relationships.
- Implementing extended ACL rules.
- Reading routing tables.
- Troubleshooting network connectivity.
- Understanding dynamic route recovery.

## Project Status
Core network implementation and testing completed using Cisco Packet Tracer.

## Author
Preethi U

**Note:** This project is a network simulation developed for learning and demonstrating enterprise networking concepts.
