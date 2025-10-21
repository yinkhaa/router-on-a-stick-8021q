# Router-on-a-Stick (Inter-VLAN Routing) — Cisco Packet Tracer

![Topology](router_on_a_stick_layout_C.png)

## Project Overview
This lab demonstrates Router-on-a-Stick inter-VLAN routing using a Cisco 2911 router and a Cisco 2960 switch.  
It’s suitable for interviews, portfolios, and visa sponsorship evidence of networking competence.

**What’s included**
- `ROUTER ON A STICK.pkt` — Packet Tracer file (runnable)
- `router_on_a_stick_layout_C.png` — topology diagram
- `README.md` — this document
- Example router & switch configuration and verification steps

## Topology Summary
- Router: Cisco 2911 (G0/0 subinterfaces)
- Switch: Cisco 2960
- PCs: 4 (2 in VLAN 10 Sales, 2 in VLAN 20 Engineering)
- Trunk: Router G0/0 ⇄ Switch G0/1 (802.1Q)

## IP Addressing
| VLAN | Department | Subnet | Gateway |
|------:|-----------|--------:|--------:|
| 10 | SALES | 10.10.10.0/24 | 10.10.10.1 |
| 20 | ENGINEERING | 10.10.20.0/24 | 10.10.20.1 |

**PC addresses**
- PC1: 10.10.10.11/24 (GW 10.10.10.1)  
- PC2: 10.10.10.12/24 (GW 10.10.10.1)  
- PC3: 10.10.20.21/24 (GW 10.10.20.1)  
- PC4: 10.10.20.22/24 (GW 10.10.20.1)

## Minimal Configuration (copy/paste to Packet Tracer CLI)

### Router (2911)
