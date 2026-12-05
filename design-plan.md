# Campus Design Plan (Day 1)

Companion to `ip-addressing.md`. Decisions here drive the Packet Tracer build, so change them now rather than mid-build. Items marked **assumed** are not in the lab text; confirm with your instructor.

![Topology sketch](topology-sketch.png)

## 1. Architecture decisions

| Question | Decision | Reason |
|---|---|---|
| Access switches | 2 per floor in Buildings A and B, and 1 per floor in Building C, in each floor's closet (10 total). A 24-port 2960 cannot hold every device, so Building A and B closets use two switches. | Meets "at least one switch in each floor's closet" and keeps every endpoint count satisfiable. |
| Distribution switches | Yes: one Layer 3 switch per building (DSW-A/B/C). | Hierarchical design. SVIs and DHCP per building keep broadcast domains local. |
| Campus core | CORE-SW1 and CORE-SW2 in the Building A server room (the central IT location). | Redundant core; each distribution switch has a fiber uplink to both cores. |
| Routing | OSPF area 0 on routed /30 links between core and distribution. No VLAN spans two buildings. | Matches the lab's recommendation. A routed design is why wireless and management VLANs are per building. |
| Internet edge | CORE-SW1 - IDS-IPS1 - CAMPUS-FW1 - EDGE-RTR1 - ISP-RTR. EDGE-RTR1 does PAT and static NAT; CAMPUS-FW1 enforces policy between inside, DMZ and outside. | Keeps NAT on a Packet Tracer router (simpler and reliable), policy on the firewall. |
| DMZ | VLAN 110 off a dedicated CAMPUS-FW1 interface through DMZ-SW1 (WEB-DMZ1, PROXY-DMZ1). | Public servers are never on an internal VLAN. |
| Server room | SRV-SW1 (VLAN 100) uplinked to DSW-A. | Server gateway is DSW-A's SVI. |
| Wireless | One SSID `NORTHSTAR-CAMPUS` with WPA2-PSK (or the strongest Packet Tracer 9 supports). 7 APs: A F1, A F2, B F1, B F2, C F1, C F2, plus AP-OUTDOOR-01. Each AP's access port is in its building's wireless VLAN. | Roaming across buildings is possible with one SSID, but each building's clients get that building's subnet. |
| Redundancy | Dual cores, dual uplinks per distribution switch. Single firewall, single edge router, single access uplink per switch. | Feasible in Packet Tracer; remaining single points of failure are documented, not hidden. |

## 2. Where everything sits

| Building / closet | Switch | Devices | VLANs on its uplink |
|---|---|---|---|
| A, floor 1 | BLDGA-F1-SW1 | Lab A (20 PCs), AP-A-F1-01 | 10, 121, 201 |
| A, floor 1 | BLDGA-F1-SW2 | Lab B (10), CS lecture PCs (5), Business lecture PCs (5), AP-OUTDOOR-01 | 10, 20, 121, 201 |
| A, floor 2 | BLDGA-F2-SW1 | CS offices (5), Business offices (5), WS + printers, AP-A-F2-01 | 10, 20, 121, 201 |
| A, floor 2 | BLDGA-F2-SW2 | Administration (5 offices), IT staff (3), IT Sandbox hosts (3 representative PCs) | 70, 80, 90, 201 |
| B, floor 1 | BLDGB-F1-SW1 | Lab C (15), Engineering lecture PCs (5) | 30, 202 |
| B, floor 1 | BLDGB-F1-SW2 | Math/Science lecture PCs (4), AP-B-F1-01 | 40, 122, 202 |
| B, floor 2 | BLDGB-F2-SW1 | Engineering offices (7), AP-B-F2-01 | 30, 122, 202 |
| B, floor 2 | BLDGB-F2-SW2 | Math/Science offices (7) | 40, 202 |
| C, floor 1 | BLDGC-F1-SW1 | Humanities (4) + Arts (4) lecture PCs, AP-C-F1-01 | 50, 60, 123, 203 |
| C, floor 2 | BLDGC-F2-SW1 | Humanities offices (6), Arts offices (5), AP-C-F2-01 | 50, 60, 123, 203 |

Note: the last column already includes each switch's management VLAN (201 for Building A, 202 for B, 203 for C). When you configure trunks, allow only the VLANs listed for that switch and use the unused native VLAN 999.

Packet Tracer simplification: you do not have to draw every printer and PC. Place representative devices and label each group with the real count (for example "Lab A - 20 PCs"). The rubric asks for correct counts, so show them in labels and documentation.

## 3. VLAN plan

| VLAN | Name | Subnet | Gateway lives on |
|---|---|---|---|
| 10 | COMPSCI | 10.50.1.0/25 | DSW-A |
| 20 | BUSINESS | 10.50.2.192/27 | DSW-A |
| 30 | ENGINEERING | 10.50.2.128/26 | DSW-B |
| 40 | MATH_SCIENCE | 10.50.2.224/27 | DSW-B |
| 50 | HUMANITIES | 10.50.3.0/27 | DSW-C |
| 60 | ARTS_COMM | 10.50.3.32/27 | DSW-C |
| 70 | ADMIN | 10.50.3.64/27 | DSW-A |
| 80 | IT_STAFF | 10.50.3.192/28 | DSW-A |
| 90 | IT_SANDBOX | 10.50.3.96/27 | DSW-A |
| 100 | SERVERS | 10.50.3.128/27 | DSW-A |
| 110 | DMZ | 10.50.3.208/28 | CAMPUS-FW1 |
| 121 / 122 / 123 | WLAN_A / B / C | 10.50.0.0/24, 10.50.1.128/25, 10.50.2.0/25 | DSW-A / B / C |
| 201 / 202 / 203 | MGMT_A / B / C | 10.50.3.160/27, 10.50.3.224/28, 10.50.3.240/28 | DSW-A / B / C |
| 999 | NATIVE_UNUSED | none | none |

## 4. Draft security policy (you will turn this into ACLs on Day 3 or 4)

| From | To | Policy |
|---|---|---|
| Department VLANs | Internet | Permit (outbound, via PAT) |
| Department VLANs | Servers | Permit required services (DNS, file, print, web); deny the rest |
| Department VLANs | Other departments | Permit (the lab requires cross-building tests); tighten if time allows |
| Wireless VLANs | Servers, Internet | Permit; deny Administration, IT Staff, Management |
| Internet | WEB-DMZ1 | Permit TCP 80 (and 443) only, via static NAT 203.0.113.8 |
| Internet | Any internal VLAN | Deny (only return traffic for sessions started inside) |
| DMZ | Internal VLANs | Deny (DMZ may answer, never initiate inward) |
| IT Sandbox | Administration, Servers, Management | Deny; permit Internet only |
| Management VLANs, KMS-ADMIN1 | Network devices | Permit only from IT Staff VLAN 80 |
| Administration | Server-room devices | Permit the services it needs |

## 5. Open questions for your instructor
1. Are my department-to-office and lecture-PC splits acceptable, since the lab doesn't specify them?
2. Is Copilot Free acceptable as the Copilot access method?
3. Which Packet Tracer device may represent the IDS/IPS and KMS device (closest-device labeling is allowed)?

## 6. Copilot prompts to run today (log the real results in `copilot-design-log.md`)
Run at least two today. Use your own numbers so you can check the answers.

1. "A subnet must support 45 hosts plus 50% growth and one gateway. How many host bits, what CIDR prefix, and what is the subnet mask? Show the arithmetic."
   Check it by hand: 45 + 23 + 1 = 69, and 2^7 - 2 = 126 >= 69, so the answer should be /25. If it picks /24 or /26, that's a correction worth logging.
2. "Given 10.50.0.0/16, allocate these VLANs with VLSM, largest first, with no overlaps: [paste your host counts]. Give network, mask, gateway, usable range, broadcast."
   Compare every row with `ip-addressing.md`. Look for overlaps, a host assigned the broadcast address, and oversized subnets.
3. Later: ask it to review one ACL for security mistakes, or to confirm that a command exists in Packet Tracer.

Your log entries must contain your actual prompts and your own accept/modify/reject reasons. Do not copy mine.
