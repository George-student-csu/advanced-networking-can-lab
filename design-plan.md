# Campus Design Plan

Companion to `ip-addressing.md`. This is the design the Packet Tracer network was built from, updated to match the final tested network (`verification.md`). Items marked **assumed** are not in the lab text.

![Topology sketch](topology-sketch.png)

## 1. Architecture decisions

| Question | Decision | Reason |
|---|---|---|
| Access switches | 2 per floor in Buildings A and B, and 1 per floor in Building C, in each floor's closet (10 total). A 24-port 2960 cannot hold every device, so Building A and B closets use two switches. | Meets "at least one switch in each floor's closet" and keeps every endpoint count satisfiable. |
| Distribution switches | Yes: one Layer 3 switch per building (DSW-A/B/C). | Hierarchical design. SVIs and DHCP per building keep broadcast domains local. |
| Campus core | CORE-SW1 and CORE-SW2 in the Building A server room (the central IT location). | Redundant core; each distribution switch has a fiber-labeled uplink to both cores. |
| Routing | OSPF area 0 on routed /30 links between core and distribution. No VLAN spans two buildings. | Matches the lab's recommendation. A routed design is why wireless and management VLANs are per building. |
| Internet edge | CORE-SW1 - CAMPUS-FW1 - EDGE-RTR1 - ISP-RTR - EXT-HOST1. EDGE-RTR1 does PAT and static NAT; CAMPUS-FW1 enforces policy between inside, DMZ and outside. IDS-IPS1 is attached to CORE-SW1 Gi1/0/6 as a sensor on a mirror port of the CORE-SW1 to CAMPUS-FW1 link, not inline. | Keeps NAT on a Packet Tracer router (simpler and reliable), policy on the firewall. |
| DMZ | VLAN 110 off a dedicated CAMPUS-FW1 interface through DMZ-SW1 (WEB-DMZ1, PROXY-DMZ1). | Public servers are never on an internal VLAN. |
| Server room | The Building A server room holds CORE-SW1, CORE-SW2, CAMPUS-FW1, EDGE-RTR1, IDS-IPS1, UPS-1, and SRV-SW1 with its 8 servers (DNS, 2 application, file, backup, print, NAS, KMS). SRV-SW1 (VLAN 100) is uplinked to DSW-A. | The lab lists the firewall, IDS/IPS, routers, and UPS as server-room equipment. The server gateway is DSW-A's SVI. |
| Wireless | One SSID `NORTHSTAR-CAMPUS` with WPA2-PSK (or the strongest Packet Tracer 9 supports). 7 APs: A F1, A F2, B F1, B F2, C F1, C F2, plus AP-OUTDOOR-01. Each AP's access port is in its building's wireless VLAN. | Roaming across buildings is possible with one SSID, but each building's clients get that building's subnet. |
| Redundancy | Dual cores, dual uplinks per distribution switch. Single firewall, single edge router, single access uplink per switch, and a single uplink from SRV-SW1 to DSW-A. | Feasible in Packet Tracer; remaining single points of failure are documented, not hidden. |
| DHCP, DNS, and printers | DHCP pools run on DSW-A, DSW-B, and DSW-C with the gateway and printer addresses excluded. DNS-SRV1 (10.50.3.130) serves name resolution. All 43 office printers use static addresses. | Leases cannot collide with static devices. The printer address map is in `ip-addressing.md` section 8. |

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

Note: the last column already includes each switch's management VLAN (201 for Building A, 202 for B, 203 for C). Each trunk allows only the VLANs listed for that switch and uses the unused native VLAN 999.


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

## 4. Security policy (as implemented)

| From | To | Policy |
|---|---|---|
| Department VLANs | Internet | Permit (outbound, via PAT) |
| Department VLANs | Servers | Permit. No ACL restricts this traffic in the final network (tests 3 and 7) |
| Department VLANs | Other departments | Permit (needed for the cross-building tests) |
| Wireless VLANs | Servers, Internet | Permit; deny Administration, IT Staff, Management (WLAN_IN on each wireless gateway) |
| Internet | WEB-DMZ1 | Permit TCP 80 and 443 only, via static NAT 203.0.113.8 (outside ACL on CAMPUS-FW1) |
| Internet | Any internal VLAN | Deny, except return traffic for sessions started inside |
| DMZ | Internal VLANs | Deny (DMZ may answer, never initiate inward) (DMZ ACL on CAMPUS-FW1) |
| IT Sandbox | Internal networks | Deny all of 10.50.0.0/16 (Administration, Servers, IT Staff, Management and the rest), except DHCP, DNS to DNS-SRV1, and its own subnet; permit the Internet (SANDBOX_IN on the sandbox gateway) |
| Management VLANs | Network devices | Permit only from IT Staff VLAN 80 (MGMT_PROTECT on each management gateway). KMS-ADMIN1 sits in the Servers VLAN and has no separate ACL |
| Administration | Server-room devices | Permit (no ACL restricts it; test 7) |

## 5. Assumptions and notes for the instructor
1. The department-to-office and lecture-PC splits are assumptions, because the lab does not specify them. They are documented in `ip-addressing.md` section 2.
2. Packet Tracer has no model for an IDS/IPS, KMS device, NAS, UPS, or proxy server. IDS-IPS1, KMS-ADMIN1, NAS1, UPS-1, and PROXY-DMZ1 use the closest available device, labeled with their function.
