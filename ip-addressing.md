# IP Addressing Plan - Northstar Campus Area Network

Address block: **10.50.0.0/16**. Method: VLSM, largest subnet first, every subnet aligned to its block boundary. All values below were generated and checked by script (no overlaps; every subnet holds its required addresses). **Verify them yourself and with Copilot, and record that in `copilot-design-log.md`.**

## 1. Endpoint counts from the lab specification

| Building | Lecture PCs | Lab PCs | Office workstations | Office printers | Wired total |
|---|---|---|---|---|---|
| A | 10 (12 classrooms - 2 labs) | 30 (20 + 10) | 18 | 18 | 76 |
| B | 9 (10 classrooms - 1 lab) | 15 | 14 | 14 | 52 |
| C | 8 | 0 | 11 | 11 | 30 |
| **Total** | 27 | 45 | 43 | 43 | **158** |

## 2. Assumptions (not stated in the lab - confirm with your instructor)

- Building A offices: CS 5, Business 5, Administration 5, IT 3 (18). Building B: Engineering 7, Math/Science 7 (14). Building C: Humanities 6, Arts/Communication 5 (11).
- Lecture PCs split between the two departments in each building (A: CS 5 / Business 5; B: Engineering 5 / Math-Science 4; C: Humanities 4 / Arts 4). Labs A and B belong to CS; Lab C to Engineering.
- Printers sit in their department's VLAN and use static addresses reserved at the bottom of each subnet.
- IT Sandbox ~10 hosts, Servers 8 devices + 2 spare, DMZ 2 servers + 2 spare, wireless clients A 120 / B 70 / C 60, management counts as listed in section 3.
- Growth allowance: 50% (rounded up). Gateway allowance: 1 address per subnet.
- Gateway = first usable address of each subnet (the SVI on the building distribution switch). DMZ gateway = CAMPUS-FW1 DMZ interface.
- No VLAN spans two buildings (routed design), so wireless and management use one VLAN and subnet per building. This is why those VLANs differ in ID per building.
- DMZ-SW1, CAMPUS-FW1 management, IDS-IPS1 and AP addresses listed under management are reserved for documentation; they are not configurable in Packet Tracer.

## 3. Subnet calculations

Required addresses = hosts + growth + gateway. Host bits h = smallest value where 2^h - 2 >= required. Prefix = 32 - h. Subnet mask follows from the prefix.

| VLAN | Purpose | Hosts | Growth (+50%) | Gateway | Required | Host bits | Prefix | Usable (2^h - 2) |
|---|---|---|---|---|---|---|---|---|
| 10 | Computer Science | 45 | +23 | +1 | 69 | 7 | /25 | 126 |
| 20 | Business | 15 | +8 | +1 | 24 | 5 | /27 | 30 |
| 30 | Engineering | 34 | +17 | +1 | 52 | 6 | /26 | 62 |
| 40 | Mathematics and Science | 18 | +9 | +1 | 28 | 5 | /27 | 30 |
| 50 | Humanities | 16 | +8 | +1 | 25 | 5 | /27 | 30 |
| 60 | Arts and Communication | 14 | +7 | +1 | 22 | 5 | /27 | 30 |
| 70 | Administration | 10 | +5 | +1 | 16 | 5 | /27 | 30 |
| 80 | IT Staff | 6 | +3 | +1 | 10 | 4 | /28 | 14 |
| 90 | IT Sandbox | 10 | +5 | +1 | 16 | 5 | /27 | 30 |
| 100 | Servers | 10 | +5 | +1 | 16 | 5 | /27 | 30 |
| 110 | DMZ | 4 | +2 | +1 | 7 | 4 | /28 | 14 |
| 121 | Wireless - Building A | 120 | +60 | +1 | 181 | 8 | /24 | 254 |
| 122 | Wireless - Building B | 70 | +35 | +1 | 106 | 7 | /25 | 126 |
| 123 | Wireless - Building C | 60 | +30 | +1 | 91 | 7 | /25 | 126 |
| 201 | Management - Building A | 12 | +6 | +1 | 19 | 5 | /27 | 30 |
| 202 | Management - Building B | 7 | +4 | +1 | 12 | 4 | /28 | 14 |
| 203 | Management - Building C | 5 | +3 | +1 | 9 | 4 | /28 | 14 |

Host counts: Computer Science: Lab A 20 + Lab B 10 + 5 lecture PCs + 5 offices x (WS+printer); Business: 5 lecture PCs + 5 offices x 2; Engineering: Lab C 15 + 5 lecture PCs + 7 offices x 2; Mathematics and Science: 4 lecture PCs + 7 offices x 2; Humanities: 4 lecture PCs + 6 offices x 2; Arts and Communication: 4 lecture PCs + 5 offices x 2; Administration: 5 offices x 2; IT Staff: 3 offices x 2; IT Sandbox: Isolated test hosts (assumed ~10).

## 4. Addressing table (answers: "what network belongs to every VLAN?")

| VLAN | Department / Purpose | Network address | CIDR | Subnet mask | Default gateway | Usable host range | Broadcast |
|---|---|---|---|---|---|---|---|
| 10 | Computer Science | 10.50.1.0 | /25 | 255.255.255.128 | 10.50.1.1 | 10.50.1.1 - 10.50.1.126 | 10.50.1.127 |
| 20 | Business | 10.50.2.192 | /27 | 255.255.255.224 | 10.50.2.193 | 10.50.2.193 - 10.50.2.222 | 10.50.2.223 |
| 30 | Engineering | 10.50.2.128 | /26 | 255.255.255.192 | 10.50.2.129 | 10.50.2.129 - 10.50.2.190 | 10.50.2.191 |
| 40 | Mathematics and Science | 10.50.2.224 | /27 | 255.255.255.224 | 10.50.2.225 | 10.50.2.225 - 10.50.2.254 | 10.50.2.255 |
| 50 | Humanities | 10.50.3.0 | /27 | 255.255.255.224 | 10.50.3.1 | 10.50.3.1 - 10.50.3.30 | 10.50.3.31 |
| 60 | Arts and Communication | 10.50.3.32 | /27 | 255.255.255.224 | 10.50.3.33 | 10.50.3.33 - 10.50.3.62 | 10.50.3.63 |
| 70 | Administration | 10.50.3.64 | /27 | 255.255.255.224 | 10.50.3.65 | 10.50.3.65 - 10.50.3.94 | 10.50.3.95 |
| 80 | IT Staff | 10.50.3.192 | /28 | 255.255.255.240 | 10.50.3.193 | 10.50.3.193 - 10.50.3.206 | 10.50.3.207 |
| 90 | IT Sandbox | 10.50.3.96 | /27 | 255.255.255.224 | 10.50.3.97 | 10.50.3.97 - 10.50.3.126 | 10.50.3.127 |
| 100 | Servers | 10.50.3.128 | /27 | 255.255.255.224 | 10.50.3.129 | 10.50.3.129 - 10.50.3.158 | 10.50.3.159 |
| 110 | DMZ | 10.50.3.208 | /28 | 255.255.255.240 | 10.50.3.209 | 10.50.3.209 - 10.50.3.222 | 10.50.3.223 |
| 121 | Wireless - Building A | 10.50.0.0 | /24 | 255.255.255.0 | 10.50.0.1 | 10.50.0.1 - 10.50.0.254 | 10.50.0.255 |
| 122 | Wireless - Building B | 10.50.1.128 | /25 | 255.255.255.128 | 10.50.1.129 | 10.50.1.129 - 10.50.1.254 | 10.50.1.255 |
| 123 | Wireless - Building C | 10.50.2.0 | /25 | 255.255.255.128 | 10.50.2.1 | 10.50.2.1 - 10.50.2.126 | 10.50.2.127 |
| 201 | Management - Building A | 10.50.3.160 | /27 | 255.255.255.224 | 10.50.3.161 | 10.50.3.161 - 10.50.3.190 | 10.50.3.191 |
| 202 | Management - Building B | 10.50.3.224 | /28 | 255.255.255.240 | 10.50.3.225 | 10.50.3.225 - 10.50.3.238 | 10.50.3.239 |
| 203 | Management - Building C | 10.50.3.240 | /28 | 255.255.255.240 | 10.50.3.241 | 10.50.3.241 - 10.50.3.254 | 10.50.3.255 |

All VLAN subnets sit inside 10.50.0.0 - 10.50.3.255 with no gaps. 10.50.4.0/24 holds routed links and 10.50.5.0/24 holds loopbacks. **10.50.6.0 - 10.50.255.255 is unassigned and reserved for expansion.** Native VLAN 999 is unused (no hosts, no subnet).

## 5. Building-to-building and infrastructure links

| Link | Network | Side 1 | Side 2 | Medium |
|---|---|---|---|---|
| CORE-SW1 - CORE-SW2 | 10.50.4.0/30 | CORE-SW1 10.50.4.1 | CORE-SW2 10.50.4.2 | Fiber |
| CORE-SW1 - DSW-A | 10.50.4.4/30 | CORE-SW1 10.50.4.5 | DSW-A 10.50.4.6 | Fiber |
| CORE-SW1 - DSW-B | 10.50.4.8/30 | CORE-SW1 10.50.4.9 | DSW-B 10.50.4.10 | Fiber |
| CORE-SW1 - DSW-C | 10.50.4.12/30 | CORE-SW1 10.50.4.13 | DSW-C 10.50.4.14 | Fiber |
| CORE-SW2 - DSW-A | 10.50.4.16/30 | CORE-SW2 10.50.4.17 | DSW-A 10.50.4.18 | Fiber |
| CORE-SW2 - DSW-B | 10.50.4.20/30 | CORE-SW2 10.50.4.21 | DSW-B 10.50.4.22 | Fiber |
| CORE-SW2 - DSW-C | 10.50.4.24/30 | CORE-SW2 10.50.4.25 | DSW-C 10.50.4.26 | Fiber |
| CORE-SW1 - CAMPUS-FW1 (inside) | 10.50.4.28/30 | CORE-SW1 10.50.4.29 | CAMPUS-FW1 inside 10.50.4.30 | Copper |
| CAMPUS-FW1 (outside) - EDGE-RTR1 | 10.50.4.32/30 | CAMPUS-FW1 outside 10.50.4.33 | EDGE-RTR1 10.50.4.34 | Copper |

| Loopback (router ID, static) | Address |
|---|---|
| CORE-SW1 | 10.50.5.1/32 |
| CORE-SW2 | 10.50.5.2/32 |
| DSW-A | 10.50.5.11/32 |
| DSW-B | 10.50.5.12/32 |
| DSW-C | 10.50.5.13/32 |
| EDGE-RTR1 | 10.50.5.21/32 |

Outside / simulated Internet (RFC 5737 documentation ranges, assumed for the lab):

| Segment | Network | Addresses |
|---|---|---|
| EDGE-RTR1 - ISP-RTR | 203.0.113.0/30 | EDGE-RTR1 203.0.113.2, ISP-RTR 203.0.113.1 |
| Public address for WEB-DMZ1 (static NAT) | 203.0.113.8/32 | maps to 10.50.3.210; ISP-RTR needs a route to it via 203.0.113.2 |
| Simulated Internet LAN | 198.51.100.0/24 | ISP-RTR 198.51.100.1, external test host 198.51.100.10 |

## 6. Static addresses

| Device | Address | VLAN |
|---|---|---|
| DNS-SRV1 | 10.50.3.130/27 | 100 |
| APP-SRV1 | 10.50.3.131/27 | 100 |
| APP-SRV2 | 10.50.3.132/27 | 100 |
| FILE-SRV1 | 10.50.3.133/27 | 100 |
| BACKUP-SRV1 | 10.50.3.134/27 | 100 |
| PRINT-SRV1 | 10.50.3.135/27 | 100 |
| NAS1 | 10.50.3.136/27 | 100 |
| KMS-ADMIN1 | 10.50.3.137/27 | 100 |
| WEB-DMZ1 | 10.50.3.210/28 | 110 |
| PROXY-DMZ1 | 10.50.3.211/28 | 110 |
| CAMPUS-FW1 DMZ interface (gateway) | 10.50.3.209/28 | 110 |
| BLDGA-F1-SW1 | 10.50.3.162/27 | 201 |
| BLDGA-F1-SW2 | 10.50.3.163/27 | 201 |
| BLDGA-F2-SW1 | 10.50.3.164/27 | 201 |
| BLDGA-F2-SW2 | 10.50.3.165/27 | 201 |
| SRV-SW1 | 10.50.3.166/27 | 201 |
| DMZ-SW1 | 10.50.3.167/27 | 201 |
| CAMPUS-FW1 (mgmt) | 10.50.3.168/27 | 201 |
| IDS-IPS1 (mgmt) | 10.50.3.169/27 | 201 |
| AP-A-F1-01 | 10.50.3.170/27 | 201 |
| AP-OUTDOOR-01 | 10.50.3.171/27 | 201 |
| AP-A-F2-01 | 10.50.3.172/27 | 201 |
| BLDGB-F1-SW1 | 10.50.3.226/28 | 202 |
| BLDGB-F1-SW2 | 10.50.3.227/28 | 202 |
| BLDGB-F2-SW1 | 10.50.3.228/28 | 202 |
| BLDGB-F2-SW2 | 10.50.3.229/28 | 202 |
| AP-B-F1-01 | 10.50.3.230/28 | 202 |
| AP-B-F2-01 | 10.50.3.231/28 | 202 |
| BLDGC-F1-SW1 | 10.50.3.242/28 | 203 |
| BLDGC-F2-SW1 | 10.50.3.243/28 | 203 |
| AP-C-F1-01 | 10.50.3.244/28 | 203 |
| AP-C-F2-01 | 10.50.3.245/28 | 203 |

## 7. DHCP design

DHCP runs on the building distribution switches (DSW-A/B/C), one pool per client VLAN. Servers, DMZ and management VLANs are static. DNS handed to clients: **10.50.3.130** (DNS-SRV1).

| VLAN | Pool network | Excluded (static) range | Dynamic range | Notes |
|---|---|---|---|---|
| 10 | 10.50.1.0/25 | 10.50.1.1 - 10.50.1.7 | 10.50.1.8 - 10.50.1.126 | 5 printers static from 10.50.1.2 |
| 20 | 10.50.2.192/27 | 10.50.2.193 - 10.50.2.199 | 10.50.2.200 - 10.50.2.222 | 5 printers static from 10.50.2.194 |
| 30 | 10.50.2.128/26 | 10.50.2.129 - 10.50.2.137 | 10.50.2.138 - 10.50.2.190 | 7 printers static from 10.50.2.130 |
| 40 | 10.50.2.224/27 | 10.50.2.225 - 10.50.2.233 | 10.50.2.234 - 10.50.2.254 | 7 printers static from 10.50.2.226 |
| 50 | 10.50.3.0/27 | 10.50.3.1 - 10.50.3.8 | 10.50.3.9 - 10.50.3.30 | 6 printers static from 10.50.3.2 |
| 60 | 10.50.3.32/27 | 10.50.3.33 - 10.50.3.39 | 10.50.3.40 - 10.50.3.62 | 5 printers static from 10.50.3.34 |
| 70 | 10.50.3.64/27 | 10.50.3.65 - 10.50.3.71 | 10.50.3.72 - 10.50.3.94 | 5 printers static from 10.50.3.66 |
| 80 | 10.50.3.192/28 | 10.50.3.193 - 10.50.3.197 | 10.50.3.198 - 10.50.3.206 | 3 printers static from 10.50.3.194 |
| 90 | 10.50.3.96/27 | 10.50.3.97 - 10.50.3.100 | 10.50.3.101 - 10.50.3.126 | no static clients |
| 121 | 10.50.0.0/24 | 10.50.0.1 - 10.50.0.5 | 10.50.0.6 - 10.50.0.254 | no static clients |
| 122 | 10.50.1.128/25 | 10.50.1.129 - 10.50.1.133 | 10.50.1.134 - 10.50.1.254 | no static clients |
| 123 | 10.50.2.0/25 | 10.50.2.1 - 10.50.2.5 | 10.50.2.6 - 10.50.2.126 | no static clients |

Printers and the gateway live in the excluded range, so a DHCP lease can never collide with a static address.

## 8. Printer static addresses

Every office printer uses a static address from the excluded range of its department's DHCP pool (section 7), so a dynamic lease cannot collide with it. Printers share their department's VLAN, gateway and mask. DNS for all printers is 10.50.3.130. In each office the workstation uses the odd switch port and its printer uses the next even port.

| Department (VLAN) | Printers | Address range | Mask | Gateway |
|---|---|---|---|---|
| CS (10) | 5 | 10.50.1.2 - 10.50.1.6 | 255.255.255.128 | 10.50.1.1 |
| BUS (20) | 5 | 10.50.2.194 - 10.50.2.198 | 255.255.255.224 | 10.50.2.193 |
| ADM (70) | 5 | 10.50.3.66 - 10.50.3.70 | 255.255.255.224 | 10.50.3.65 |
| ITS (80) | 3 | 10.50.3.194 - 10.50.3.196 | 255.255.255.240 | 10.50.3.193 |
| ENG (30) | 7 | 10.50.2.130 - 10.50.2.136 | 255.255.255.192 | 10.50.2.129 |
| MS (40) | 7 | 10.50.2.226 - 10.50.2.232 | 255.255.255.224 | 10.50.2.225 |
| HUM (50) | 6 | 10.50.3.2 - 10.50.3.7 | 255.255.255.224 | 10.50.3.1 |
| ART (60) | 5 | 10.50.3.34 - 10.50.3.38 | 255.255.255.224 | 10.50.3.33 |
| **Total** | **43** | | | |

| Printer | Address | Gateway | VLAN | Switch | Port |
|---|---|---|---|---|---|
| A-CS-PRN01 | 10.50.1.2/25 | 10.50.1.1 | 10 | BLDGA-F2-SW1 | fa0/2 |
| A-CS-PRN02 | 10.50.1.3/25 | 10.50.1.1 | 10 | BLDGA-F2-SW1 | fa0/4 |
| A-CS-PRN03 | 10.50.1.4/25 | 10.50.1.1 | 10 | BLDGA-F2-SW1 | fa0/6 |
| A-CS-PRN04 | 10.50.1.5/25 | 10.50.1.1 | 10 | BLDGA-F2-SW1 | fa0/8 |
| A-CS-PRN05 | 10.50.1.6/25 | 10.50.1.1 | 10 | BLDGA-F2-SW1 | fa0/10 |
| A-BUS-PRN01 | 10.50.2.194/27 | 10.50.2.193 | 20 | BLDGA-F2-SW1 | fa0/12 |
| A-BUS-PRN02 | 10.50.2.195/27 | 10.50.2.193 | 20 | BLDGA-F2-SW1 | fa0/14 |
| A-BUS-PRN03 | 10.50.2.196/27 | 10.50.2.193 | 20 | BLDGA-F2-SW1 | fa0/16 |
| A-BUS-PRN04 | 10.50.2.197/27 | 10.50.2.193 | 20 | BLDGA-F2-SW1 | fa0/18 |
| A-BUS-PRN05 | 10.50.2.198/27 | 10.50.2.193 | 20 | BLDGA-F2-SW1 | fa0/20 |
| A-ADM-PRN01 | 10.50.3.66/27 | 10.50.3.65 | 70 | BLDGA-F2-SW2 | fa0/2 |
| A-ADM-PRN02 | 10.50.3.67/27 | 10.50.3.65 | 70 | BLDGA-F2-SW2 | fa0/4 |
| A-ADM-PRN03 | 10.50.3.68/27 | 10.50.3.65 | 70 | BLDGA-F2-SW2 | fa0/6 |
| A-ADM-PRN04 | 10.50.3.69/27 | 10.50.3.65 | 70 | BLDGA-F2-SW2 | fa0/8 |
| A-ADM-PRN05 | 10.50.3.70/27 | 10.50.3.65 | 70 | BLDGA-F2-SW2 | fa0/10 |
| A-ITS-PRN01 | 10.50.3.194/28 | 10.50.3.193 | 80 | BLDGA-F2-SW2 | fa0/12 |
| A-ITS-PRN02 | 10.50.3.195/28 | 10.50.3.193 | 80 | BLDGA-F2-SW2 | fa0/14 |
| A-ITS-PRN03 | 10.50.3.196/28 | 10.50.3.193 | 80 | BLDGA-F2-SW2 | fa0/16 |
| B-ENG-PRN01 | 10.50.2.130/26 | 10.50.2.129 | 30 | BLDGB-F2-SW1 | fa0/2 |
| B-ENG-PRN02 | 10.50.2.131/26 | 10.50.2.129 | 30 | BLDGB-F2-SW1 | fa0/4 |
| B-ENG-PRN03 | 10.50.2.132/26 | 10.50.2.129 | 30 | BLDGB-F2-SW1 | fa0/6 |
| B-ENG-PRN04 | 10.50.2.133/26 | 10.50.2.129 | 30 | BLDGB-F2-SW1 | fa0/8 |
| B-ENG-PRN05 | 10.50.2.134/26 | 10.50.2.129 | 30 | BLDGB-F2-SW1 | fa0/10 |
| B-ENG-PRN06 | 10.50.2.135/26 | 10.50.2.129 | 30 | BLDGB-F2-SW1 | fa0/12 |
| B-ENG-PRN07 | 10.50.2.136/26 | 10.50.2.129 | 30 | BLDGB-F2-SW1 | fa0/14 |
| B-MS-PRN01 | 10.50.2.226/27 | 10.50.2.225 | 40 | BLDGB-F2-SW2 | fa0/2 |
| B-MS-PRN02 | 10.50.2.227/27 | 10.50.2.225 | 40 | BLDGB-F2-SW2 | fa0/4 |
| B-MS-PRN03 | 10.50.2.228/27 | 10.50.2.225 | 40 | BLDGB-F2-SW2 | fa0/6 |
| B-MS-PRN04 | 10.50.2.229/27 | 10.50.2.225 | 40 | BLDGB-F2-SW2 | fa0/8 |
| B-MS-PRN05 | 10.50.2.230/27 | 10.50.2.225 | 40 | BLDGB-F2-SW2 | fa0/10 |
| B-MS-PRN06 | 10.50.2.231/27 | 10.50.2.225 | 40 | BLDGB-F2-SW2 | fa0/12 |
| B-MS-PRN07 | 10.50.2.232/27 | 10.50.2.225 | 40 | BLDGB-F2-SW2 | fa0/14 |
| C-HUM-PRN01 | 10.50.3.2/27 | 10.50.3.1 | 50 | BLDGC-F2-SW1 | fa0/2 |
| C-HUM-PRN02 | 10.50.3.3/27 | 10.50.3.1 | 50 | BLDGC-F2-SW1 | fa0/4 |
| C-HUM-PRN03 | 10.50.3.4/27 | 10.50.3.1 | 50 | BLDGC-F2-SW1 | fa0/6 |
| C-HUM-PRN04 | 10.50.3.5/27 | 10.50.3.1 | 50 | BLDGC-F2-SW1 | fa0/8 |
| C-HUM-PRN05 | 10.50.3.6/27 | 10.50.3.1 | 50 | BLDGC-F2-SW1 | fa0/10 |
| C-HUM-PRN06 | 10.50.3.7/27 | 10.50.3.1 | 50 | BLDGC-F2-SW1 | fa0/12 |
| C-ART-PRN01 | 10.50.3.34/27 | 10.50.3.33 | 60 | BLDGC-F2-SW1 | fa0/14 |
| C-ART-PRN02 | 10.50.3.35/27 | 10.50.3.33 | 60 | BLDGC-F2-SW1 | fa0/16 |
| C-ART-PRN03 | 10.50.3.36/27 | 10.50.3.33 | 60 | BLDGC-F2-SW1 | fa0/18 |
| C-ART-PRN04 | 10.50.3.37/27 | 10.50.3.33 | 60 | BLDGC-F2-SW1 | fa0/20 |
| C-ART-PRN05 | 10.50.3.38/27 | 10.50.3.33 | 60 | BLDGC-F2-SW1 | fa0/22 |
