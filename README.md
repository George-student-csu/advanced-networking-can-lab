# Advanced Networking Lab: AI-Assisted Campus Area Network Design

**Student:** George Miranda
**Course:** Advanced Networking
**Due:** December 4, 2026
**Tools:** Cisco Packet Tracer, GitHub, GitHub Copilot

Design and implementation of a Campus Area Network (CAN) for three two-story
academic buildings and an outdoor common area, using Copilot as a design aid.
Every Copilot suggestion is checked before use; see `copilot-design-log.md`.

## Project status

| Stage | Status |
|---|---|
| Design, VLANs, and IPv4 addressing | Complete |
| Campus build, VLANs, trunks, gateways | Complete |
| OSPF and inter-building routing | Complete |
| DHCP | Complete |
| Servers and DMZ | Complete |
| Internet, NAT, and firewall | Complete |
| ACLs and security | Complete |
| Wireless | Complete |
| Verification testing | Complete |

## Repository contents

- `CAN_Project.pkt` - completed Packet Tracer .pkt file containing the completed project
- `README.md` - This document
- `copilot-design-log.md` - Copilot interactions and my evaluation of each
- `day2-build-guide.md` - cabling, build order, test plan, and troubleshooting
- `day3-build-guide.md` - Day 3 build steps, test plan, and troubleshooting
- `day4-guide.md` - Day 4 Test, Fix, Document, Submit
- `design-plan.md` - architecture decisions, switch placement, VLAN plan, and draft security policy
- `ip-addressing.md` - endpoint counts, assumptions, CIDR/VLSM calculations, and the full addressing table
- `topology-sketch.png` - logical topology sketch
- `verification.md` - Verifications done
- `configs/configs-day2.md` - switch, routing, and DHCP configurations for all 16 switches
- `configs/configs-day3.md` - Internet edge, firewall, DMZ, and ACL configurations
- `screenshots/` - Screen shots for all tests and supporting evidence


## Topology sketch

![Logical topology sketch](topology-sketch.png)

## Design summary

**Campus design.** Hierarchical three-layer design. Each floor closet has access
switches. Each building has one Layer 3 distribution switch (DSW-A, DSW-B, DSW-C).
Two core switches (CORE-SW1, CORE-SW2) sit in the Building A server room and
connect to every distribution switch by fiber.

**Major devices.** 10 access switches, 3 distribution switches, 2 core switches,
CAMPUS-FW1 (firewall), IDS-IPS1, represented as a sensor on a mirror port of the core-to-firewall link, EDGE-RTR1, ISP-RTR, a server room (2 application
servers, primary and backup file servers, print server, NAS, KMS administrative
device, UPS), and a DMZ with WEB-DMZ1 and PROXY-DMZ1.

**VLAN strategy.** One VLAN per department (10 to 60), Administration (70),
IT Staff (80), IT Sandbox (90), Servers (100), DMZ (110), wireless per building
(121 to 123), and management per building (201 to 203). No VLAN spans two
buildings. VLAN 999 is an unused native VLAN.

**Addressing strategy.** 10.50.0.0/16 divided with VLSM, largest subnet first.
Each prefix is sized for current hosts plus 50% growth plus a gateway. Routed
links use /30 networks and loopbacks use /32. Everything from 10.50.6.0 up is
reserved for expansion. See `ip-addressing.md` for the calculations.

**Routing protocol.** OSPF area 0 between the core and distribution switches,
with a default route toward the Internet. (Planned; configuration in progress.)

**Wireless design.** One SSID across the campus with the same security policy
everywhere. Seven APs: two per building (one per floor) plus AP-OUTDOOR-01 for
the common area. Each AP is in its building's wireless VLAN. (Planned.)

**Internet connection.** EDGE-RTR1 connects to a simulated ISP, with PAT for
internal clients and static NAT for the public web server. (Planned.)

**DMZ design.** VLAN 110 on a dedicated firewall interface. The public web server
and proxy server live here and never on an internal VLAN. (Planned.)

**Security strategy.** Firewall zones for outside, inside, and DMZ. Internet users
can reach only the DMZ web server on HTTP/HTTPS. The IT Sandbox is blocked from
Administration, Servers, and Management. Management access is limited to the IT
Staff VLAN. A draft policy matrix is in `design-plan.md`. (ACLs planned.)

## Assumptions

The lab does not specify how offices, lecture PCs, and wireless clients divide among
departments, so these splits are my assumptions, listed in `ip-addressing.md`.


