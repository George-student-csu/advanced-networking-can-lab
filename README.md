# Advanced Networking Lab: AI-Assisted Campus Area Network Design

Course: Advanced Networking. Author: George Miranda.

A Campus Area Network (CAN) for a new college, designed with GitHub Copilot as a review aid and built and tested in Cisco Packet Tracer 9. The campus has three two-story academic buildings, a shared outdoor common area, a central server room, a DMZ, and a simulated Internet connection.

![Final Packet Tracer topology](screenshots/topology-final.png)

## Project status

| Stage | Status |
|---|---|
| Design, VLANs, and IPv4 addressing | Complete |
| Campus build, VLANs, trunks, gateways | Complete |
| OSPF and inter-building routing | Complete |
| DHCP | Complete |
| Servers and DNS | Complete |
| DMZ, Internet, NAT, and firewall | Complete |
| ACLs and security | Complete |
| Wireless | Complete |
| Verification testing | Complete |

## Campus design

| Building | Purpose | Classrooms | Offices | Labs |
|---|---|---|---|---|
| A | Administration and Technology, IT department, server room | 12 | 18 | Lab A (20 PCs), Lab B (10 PCs) |
| B | Science and Engineering | 10 | 14 | Lab C (15 PCs) |
| C | Humanities and Communication | 8 | 11 | None |

All wired endpoints from the lab specification are represented in the Packet Tracer file: **158 endpoints**, made up of 45 lab PCs, 27 lecture PCs, 43 office workstations, and 43 office printers. The server room, DMZ, wireless clients, and access points are in addition to those 158.

The network follows a three-layer hierarchy:
- **Access:** one or two 2960 switches per floor closet (10 access switches in total), plus SRV-SW1 in the server room.
- **Distribution:** one Layer 3 switch per building (DSW-A, DSW-B, DSW-C), which holds that building's VLAN gateways and DHCP pools.
- **Core:** two Layer 3 switches (CORE-SW1, CORE-SW2) in the Building A server room. Every distribution switch has an uplink to both cores.

The topology groups devices into labeled boxes for each building, floor, switch closet, the server room, the DMZ, the Internet, and the outdoor common area.

## Major network devices

| Device | Role |
|---|---|
| CORE-SW1, CORE-SW2 | Redundant campus core (Layer 3 switches) |
| DSW-A, DSW-B, DSW-C | Building distribution switches, inter-VLAN routing, DHCP |
| BLDGA-F1-SW1 to BLDGC-F2-SW1 | Floor access switches (named by building, floor, and number) |
| SRV-SW1 | Server-room access switch |
| CAMPUS-FW1 | Hardware firewall with inside, DMZ, and outside zones |
| EDGE-RTR1 | Internet edge router doing PAT and static NAT |
| ISP-RTR | Simulated ISP |
| DMZ-SW1 | DMZ switch |
| IDS-IPS1 | IDS/IPS sensor, see Security strategy |
| APP-SRV1, APP-SRV2, FILE-SRV1, BACKUP-SRV1, PRINT-SRV1, NAS1, KMS-ADMIN1, DNS-SRV1 | Server-room devices |
| WEB-DMZ1, PROXY-DMZ1 | DMZ web server and proxy server |
| AP-A-F1-01 and six others | Wireless access points on every floor plus AP-OUTDOOR-01 |
| UPS-1 | Uninterruptible power supply for the server room |
| EXT-HOST1 | Simulated external Internet host |

## VLAN strategy

Each department has its own VLAN and subnet, and no VLAN spans two buildings. Buildings are connected by routed links, so wireless and management networks use one VLAN per building.

| VLAN | Purpose | VLAN | Purpose |
|---|---|---|---|
| 10 | Computer Science | 90 | IT Sandbox |
| 20 | Business | 100 | Servers |
| 30 | Engineering | 110 | DMZ |
| 40 | Mathematics and Science | 121, 122, 123 | Wireless (Buildings A, B, C) |
| 50 | Humanities | 201, 202, 203 | Management (Buildings A, B, C) |
| 60 | Arts and Communication | 999 | Native VLAN, unused |
| 70 | Administration | | |
| 80 | IT Staff | | |

Trunks carry only the VLANs each closet needs, with an unused native VLAN 999 and `switchport nonegotiate`.

## Addressing strategy

The campus uses `10.50.0.0/16` with VLSM, largest subnet first, with no overlaps. Each subnet is sized as: hosts, plus 50% growth, plus one gateway address, rounded up to the next power of two. For example, Computer Science needs 45 + 23 + 1 = 69 addresses, which requires 7 host bits, so it uses a /25. The complete calculations, addressing table, static addresses, DHCP design, and printer address map are in `ip-addressing.md`.

- Gateways are the first usable address of each subnet.
- Routed links between devices use /30 networks in `10.50.4.0/24`, and loopbacks used as router IDs use `10.50.5.0/24`.
- `10.50.6.0` and above is unassigned and reserved for expansion.
- DHCP runs on the distribution switches. Gateways and static printers are in excluded ranges, so leases cannot collide with static addresses.
- Servers, the DMZ, network devices, and office printers use static addresses.

## Routing protocol

OSPF area 0 runs on the routed /30 links between the core and distribution switches. User-facing interfaces are passive so no routes are exchanged with end devices. CORE-SW1 originates the default route toward the firewall and Internet using `default-information originate`. Each distribution switch has two equal paths to the core, which provides redundancy.

## Wireless design

One SSID, `NORTHSTAR-CAMPUS`, is used on every access point with the same WPA2-PSK security policy, so a wireless client does not need to switch networks. There are seven access points: one on each floor of each building and one outdoor AP (AP-OUTDOOR-01) covering the common area. Each AP connects to its floor's access switch in the building's wireless VLAN. A client that roams to another building keeps the same SSID and receives that building's wireless subnet, which is correct for a routed design. Wireless clients are placed in each building and in the outdoor area. The wireless passphrase is not stored in this repository.

## Internet connection

The campus connects as follows: CORE-SW1 to CAMPUS-FW1 (inside), CAMPUS-FW1 to EDGE-RTR1, EDGE-RTR1 to ISP-RTR, and ISP-RTR to the external test host EXT-HOST1 on the simulated Internet. EDGE-RTR1 translates internal addresses with PAT to 203.0.113.2, and publishes the DMZ web server at 203.0.113.8 with static NAT. The addresses use the RFC 5737 documentation ranges. CORE-SW1 has a default route toward the firewall.

## DMZ design

The DMZ is VLAN 110 (`10.50.3.208/28`) on a dedicated CAMPUS-FW1 interface through DMZ-SW1. It contains the public web server WEB-DMZ1 (10.50.3.210) and the proxy server PROXY-DMZ1 (10.50.3.211). Public servers are never on an internal department VLAN. The web server is reachable from the Internet on TCP 80 and 443 only, and the DMZ cannot start connections into the campus.

## Security strategy

| Control | Purpose |
|---|---|
| Firewall zones (inside 100, DMZ 50, outside 0) | Separate the campus, the DMZ, and the Internet |
| Outside ACL | Allow only web traffic to the DMZ web server, plus return traffic |
| DMZ ACL | Deny DMZ-initiated traffic into 10.50.0.0/16 |
| SANDBOX_IN ACL | Isolate the IT Sandbox: DHCP, DNS, and the Internet only |
| WLAN_IN ACL | Wireless clients cannot reach Administration, IT Staff, or management networks |
| MGMT_PROTECT ACL | Only the IT Staff network may reach management addresses |
| PAT | Internal clients are hidden behind one public address |
| IDS/IPS sensor | IDS-IPS1 is attached to a mirror port on CORE-SW1 that copies the CORE-SW1 to CAMPUS-FW1 link, so it can inspect traffic between the campus and the Internet |

## Verification summary

All 15 required tests and 2 extra tests checked in Packet Tracer. The tests cover workstation, wireless, server, inter-building, DHCP, DNS, and Internet connectivity Results, screenshots and resulst are correct are in `verification.md`.

## GitHub Copilot usage

Copilot was used as a design and review aid for subnet calculations, OSPF design, a security review of a distribution-switch configuration, and ACL review. Each interaction is logged in `copilot-design-log.md` with the prompt, a summary of the response, whether it was accepted, modified, or rejected, and the technical reason. Several recommendations were corrected or rejected after checking them against the design.

## Repository contents

| File or folder | Description |
|---|---|
| `README.md` | This summary |
| `ip-addressing.md` | Endpoint counts, assumptions, CIDR/VLSM calculations, addressing table, static addresses, DHCP design, and printer address map |
| `design-plan.md` | Architecture decisions, switch placement, VLAN plan, and security policy |
| `copilot-design-log.md` | Copilot interactions and evaluation of each |
| `verification.md` | Test results and evidence |
| `CAN_Project.pkt` | The final Cisco Packet Tracer 9 file |
| `topology-sketch.png` | Logical topology sketch from the design stage |
| `day2-build-guide.md`,day3-build-guide.md`,`day4-guide.md` | Build and testing guides used during the project |
| `configs/configs-day2.md` | Switch, routing, and DHCP configurations for all switches |
| `configs/configs-day3.md` | Internet edge, firewall, DMZ, and ACL configurations |
| `screenshots/` | Test and proof screenshots and the final topology image |

## Known limitations

- **IDS/IPS:** Packet Tracer has no IDS/IPS device, so IDS-IPS1 is a labeled sensor on a mirror port rather than a device inspecting traffic inline.
- **Closest-device labeling:** Packet Tracer has no proxy, NAS, KMS, or UPS model. PROXY-DMZ1, NAS1, KMS-ADMIN1, and UPS-1 are the closest available devices, labeled with their function.
- **Single points of failure:** SRV-SW1 connects only to DSW-A, so the server gateway depends on one distribution switch. CAMPUS-FW1 and EDGE-RTR1 are also single devices. A production design would add redundancy.
- **Wireless modeling:** Packet Tracer does not model radio coverage, so coverage is shown through AP placement, labels, and documentation.
- **Access point addresses:** AP management addresses in `ip-addressing.md` are reserved for documentation and are not configurable in Packet Tracer.
- **Simulation only:** the configurations were verified in Packet Tracer by the tests in `verification.md`. They have not been run on real hardware, and some commands differ on real Cisco devices.
- **Packet Tracer drawing objects:** some of the rectangles that group the labs, buildings, floors, and server room did not always display after the .pkt file was saved and reopened. The grouping is also documented outside the file: design-plan.md (section 2, "Where everything sits") lists which devices belong to each building, floor, and closet, device names carry the building and floor (for example BLDGA-F2-SW1), and screenshots/topology-final.png shows the labeled layout.
