# Multi-Branch Network Infrastructure Design (EC4060)

**University of Jaffna, Faculty of Engineering — EC4060: Computer and Data Network**

## About
This project designs and simulates a scalable, secure network for a faculty with 
4 academic departments (Computer, EEE, Civil, Mechanical), an Interdisciplinary 
Studies department, an Administration section, a CCTV system, and Wi-Fi.

Each team member independently designed and simulated a full network in Cisco 
Packet Tracer using VLSM subnetting, VLANs, and inter-VLAN routing, with at least 
30% spare capacity built into every subnet for future growth. The team then 
compared all three designs and selected the strongest one.

## Team
| Member | Student ID | Design |
|---|---|---|
| Purathanie N. | 2024/E/098 | [Purathanie-Design1](./Purathanie-Design1) — selected |
| Vihanga A.G.D | 2024/E/008 | [Chamal-Design2](./Chamal-Design2) |
| Dhanasene K.G.C.S | 2024/E/056 | [Dinithi-Design3](./Dinithi-Design3) |

## My contribution — Purathanie-Design1
Design 1 uses a single Layer-3 switch as the core, handling inter-VLAN routing, 
DHCP (19 pools), and access-list–based security in one device. It was the design 
the team selected, because it had complete, verified test coverage:
- Inter-VLAN routing and 19 active SVIs
- Staff-only access to departmental printers (enforced and verified via ACL counters)
- Student traffic blocked from Administration and CCTV subnets
- CCTV ↔ Administration connectivity
- DHCP tested across multiple VLANs
- A working Wi-Fi subnet
- Scalability proven by adding new devices without re-addressing

Full subnet tables, VLAN plan, access-list configuration, and Packet Tracer 
test screenshots are in [`/Report`](./Report) and [`/Purathanie-Design1`](./Purathanie-Design1).

## Repository structure
```
Report/ — Full group report (all 3 designs, comparison, conclusion)
Presentation/ — Group presentation slides
Purathanie-Design1/ — My Packet Tracer file (selected design)
Chamal-Design2/ — Teammate's Packet Tracer file
Dinithi-Design3/ — Teammate's Packet Tracer file
```

## Tools used
Cisco Packet Tracer, VLSM subnetting, VLAN/inter-VLAN routing, DHCP, extended ACLs
