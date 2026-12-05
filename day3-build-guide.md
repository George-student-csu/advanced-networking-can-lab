# Day 3 Build Guide: Services, Security, Wireless, and Internet

Order matters. Do **[P1]** items first so partial work still shows a communicating network: Internet edge (Part E), servers (C), DMZ (D), then ACLs (G). Wireless (F) and the full endpoint population (A) come after. All commands are in `configs-day3.md`, and nothing here has been run in Packet Tracer.

> **Reality check.** The due date was today, December 4. If it is firm, ask your instructor now about an extension and submit whatever is working with honest status notes. Do not mark anything Complete in the README unless you tested it.

## Part A: Populate the network [P2]

The rubric explicitly checks lab counts, so place **all lab PCs**: Lab A 20 PCs on BLDGA-F1-SW1 fa0/1-20, Lab B 10 PCs on BLDGA-F1-SW2 fa0/1-10, Lab C 15 PCs on BLDGB-F1-SW1 fa0/1-15. Faster method: build one PC, confirm it is set to DHCP, select it, press Ctrl+C then Ctrl+V repeatedly, then cable with the "Automatically choose connection type" cable. Group each lab with a rectangle and a label such as "Lab A - 20 PCs".
For lecture computers, faculty workstations and printers, ask your instructor how fully each repeated group must be populated. A common compromise is one real device per group with a label showing the true count (for example "CS offices: 5 workstations + 5 printers"). Say in the README which groups are representative.

## Part B: DHCP check [P1]

The pools already exist on DSW-A/B/C from Day 2. Set test PCs to DHCP, then confirm with `ipconfig /all` on the PC and `show ip dhcp binding` on the DSW. An address is only correct if it is in the right subnet, above the excluded range, with the right gateway and DNS (10.50.3.130). Extra test PCs for today: **PC-ITS** on BLDGA-F2-SW2 fa0/11 (VLAN 80, expect about 10.50.3.198) and **PC-SBX** on BLDGA-F2-SW2 fa0/17 (VLAN 90, expect about 10.50.3.101).

## Part C: Server room [P1]

Place on SRV-SW1: fa0/1 DNS-SRV1, fa0/2 APP-SRV1, fa0/3 APP-SRV2, fa0/4 FILE-SRV1, fa0/5 BACKUP-SRV1, fa0/6 PRINT-SRV1, fa0/7 NAS1, fa0/8 KMS-ADMIN1. Use Server-PT for the servers and closest-device labels for NAS1 and KMS-ADMIN1. Place a UPS and IDS-IPS1 as labeled icons, and a label on the server room rectangle. Set static IPs from the table at the bottom of `configs-day3.md`. On DNS-SRV1 turn the DNS service on and add the listed records.

## Part D: DMZ [P1]

Cable CAMPUS-FW1 Gi1/3 to DMZ-SW1 Gi0/1, then WEB-DMZ1 to DMZ-SW1 fa0/1 and PROXY-DMZ1 to fa0/2. Set static IPs from the table. On WEB-DMZ1 open Services, HTTP, turn it ON, and edit `index.html` to say "Northstar College". Packet Tracer has no proxy service, so label PROXY-DMZ1 clearly as the proxy server and say so in the README. **Test internally first:** from PC-CS open Desktop > Web Browser and go to `http://10.50.3.210`.

## Part E: Internet connectivity [P1]

Cabling: CORE-SW1 Gi1/0/5 to CAMPUS-FW1 Gi1/1 (inside); CAMPUS-FW1 Gi1/2 to EDGE-RTR1 Gi0/0; EDGE-RTR1 Gi0/1 to ISP-RTR Gi0/0; ISP-RTR Gi0/1 to EXT-HOST1. Paste the blocks for CORE-SW1, CAMPUS-FW1, EDGE-RTR1 and ISP-RTR. How traffic flows: internal clients leave through CAMPUS-FW1, EDGE-RTR1 translates them to 203.0.113.2 (PAT), and the ISP sees only public addresses. The web server is published as 203.0.113.8 by static NAT on EDGE-RTR1, and CAMPUS-FW1 permits only web traffic to it.

IDS/IPS: attach IDS-IPS1 to CORE-SW1 Gi1/0/6. The two `monitor session` lines mirror the firewall link to it. **If Packet Tracer rejects them**, delete those two lines, keep the cable, and label it "logical mirror of the CORE-SW1 to CAMPUS-FW1 link (SPAN not supported in Packet Tracer)". Tell your instructor, since this replaces the "inline" wording in my Day 1 design plan.

## Part F: Wireless [P2]

1. Place an **Access Point-PT** at each location and cable it to its switch port: AP-A-F1-01 on BLDGA-F1-SW1 fa0/23, AP-OUTDOOR-01 on BLDGA-F1-SW2 fa0/23, AP-A-F2-01 on BLDGA-F2-SW1 fa0/23, AP-B-F1-01 on BLDGB-F1-SW2 fa0/23, AP-B-F2-01 on BLDGB-F2-SW1 fa0/23, AP-C-F1-01 on BLDGC-F1-SW1 fa0/23, AP-C-F2-01 on BLDGC-F2-SW1 fa0/23. Put AP-OUTDOOR-01's icon in the common area between the buildings.
2. On each AP: Config tab, Port 1, set the SSID `NORTHSTAR-CAMPUS`, WPA2-PSK, AES and your lab passphrase (the same everywhere; do not store it in the repo).
3. Use **Smartphone-PT** or **Tablet PC-PT** as wireless clients, since they have Wi-Fi built in. Laptop-PT needs its wired module swapped for a wireless one (power off, swap, power on). On each client open Config, Wireless0, enter the same SSID, security and passphrase, and set IP to DHCP.
4. Place clients near the Building A, B and C APs and the outdoor AP. Expected leases: Building A about 10.50.0.6, B about 10.50.1.134, C about 10.50.2.6. Moving a client from one AP to another should connect it to the same SSID but give it that building's subnet, which is correct for this routed design.

## Part G: Security [P1]

Paste the ACL blocks onto DSW-A, DSW-B and DSW-C. They enforce: IT Sandbox cannot reach Administration, Servers, IT Staff, management or any other internal network (it keeps DHCP, its gateway, DNS and the Internet); wireless clients cannot reach Administration, IT Staff or management; management networks accept connections only from the IT Staff VLAN. The firewall allows the Internet to reach only the web server on ports 80 and 443, and the DMZ cannot start connections into the campus.

## Predicted test results (record real results and screenshots in `verification.md`)

| # | Lab test | Command or action | Expected |
|---|---|---|---|
| 1 | Dept workstation to local gateway | PC-CS: `ping 10.50.1.1` | Success |
| 2 | Dept workstation to other building | PC-CS: `ping 10.50.2.138` (PC-ENG) | Success |
| 3 | Dept workstation to campus server | PC-CS: `ping 10.50.3.133` (FILE-SRV1) | Success |
| 4 | Wireless client to wireless gateway | Smartphone at Building A: `ping 10.50.0.1` | Success |
| 5 | Wireless client to campus server | Smartphone: `ping 10.50.3.133` | Success |
| 6 | Wireless client to Internet | Smartphone: `ping 198.51.100.10` | Success |
| 7 | Admin workstation to server-room device | PC-ADM: `ping 10.50.3.131` (APP-SRV1) | Success |
| 8 | IT workstation to infrastructure device | PC-ITS: `ping 10.50.3.162` (BLDGA-F1-SW1) | Success |
| 9 | Internal workstation to Internet | PC-CS: `ping 198.51.100.10` | Success, translated by PAT |
| 10 | External host to public web server | EXT-HOST1 browser: `http://203.0.113.8` | Web page loads |
| 11 | External host to internal workstation (must fail) | EXT-HOST1: `ping 10.50.1.8` | Fails: the ISP has no route to private space, and CAMPUS-FW1 would also block it |
| 12 | IT Sandbox to prohibited resource (must fail) | PC-SBX: `ping 10.50.3.72` (PC-ADM) and `ping 10.50.3.133` | Fails (SANDBOX_IN denies it) |
| 13 | Inter-building routing | PC-ENG: `ping 10.50.3.9` (PC-HUM) | Success |
| 14 | DHCP assignment | `ipconfig /all` on each PC | Address in correct subnet, correct gateway and DNS |
| 15 | DNS resolution | PC-CS: `ping web-dmz1.northstar.test` | Resolves to 10.50.3.210 |
| 16 | Extra: public web is restricted | EXT-HOST1: `ping 203.0.113.8` | Fails (only web ports are allowed) |
| 17 | Extra: management is protected | PC-CS: `ping 10.50.3.162` | Fails (MGMT_PROTECT); PC-ITS succeeds |

For each must-fail test, your write-up should explain why the failure shows correct behavior. In packet tracer Simulation mode you can show the frame being dropped. Also capture `show access-lists` on DSW-A (hit counters) and `show ip nat translations` on EDGE-RTR1.

## If something fails

| Symptom | Likely cause |
|---|---|
| Internal PC cannot reach the Internet | Missing default route on CORE-SW1, EDGE-RTR1 return route, or the ASA interface names do not match your model |
| Ping to the Internet fails but traffic leaves | ICMP replies blocked: check `inspect icmp` or the `echo-reply` ACL line on CAMPUS-FW1 |
| External host cannot load the web page | Static NAT line missing, ISP route to 203.0.113.8 missing, or HTTP service off on WEB-DMZ1 |
| Sandbox PC gets no address | `permit udp any eq bootpc any eq bootps` must be the first ACL line |
| IT PC cannot reach switch management IPs | Check MGMT_PROTECT permits the IT Staff subnet and OSPF routes are present |
| Wireless client connects but gets no IP | SSID or passphrase mismatch, or the AP port is not in the building's wireless VLAN |

## Part H: Copilot interactions 5 and 6

You should have four logged. These two bring you to six. Log real prompts and your own decisions.

**Prompt 5 (Sandbox ACL).**

```
On a Cisco Layer 3 switch (Packet Tracer) the IT Sandbox VLAN 90 uses 10.50.3.96/27 with its gateway at 10.50.3.97 on the switch SVI. Clients get addresses by DHCP from that switch. Write a named extended ACL for the SVI that: lets DHCP work, lets the sandbox reach its own gateway, lets it query DNS server 10.50.3.130 on UDP 53, blocks it from the Administration subnet 10.50.3.64/27, Servers subnet 10.50.3.128/27, and IT Staff subnet 10.50.3.192/28, blocks all other 10.50.0.0/16, and allows the Internet. Say whether it should be applied in or out and why.
```

Check: DHCP permit (`udp any eq bootpc any eq bootps`) comes first; gateway and DNS permits come before the denies; wildcard masks are the inverse of the masks (/27 is 0.0.0.31, /28 is 0.0.0.15); the deny for 10.50.0.0/16 comes after the specific permits; `permit ip any any` is last; and it is applied **inbound** on `interface vlan 90`. Any ordering or wildcard error is a real correction to log.

**Prompt 6 (firewall and NAT design).**

```
Campus design: CORE-SW1 (inside), CAMPUS-FW1 (Cisco ASA, three zones: inside 100, DMZ 50, outside 0), EDGE-RTR1 doing PAT and a static NAT for the DMZ web server 10.50.3.210 to public 203.0.113.8, then an ISP router. Where should NAT be done, and what ACLs does the ASA need so the Internet can reach only the web server on TCP 80, the DMZ cannot start connections into the campus, and inside users can reach the Internet? Does the ASA ACL use the real address or the public address?
```

Check: with NAT on EDGE-RTR1, the ASA sees the real address 10.50.3.210, so the outside ACL must name 10.50.3.210. If Copilot says to use 203.0.113.8 on the ASA ACL, that is true only when the ASA itself does the NAT, so decide whether it applies to my design. Also check that it does not permit `any any` inbound and does not open the DMZ to the campus.

## GitHub for Day 3

1. Upload `configs-day3.md`, then edit its filename to `configs/configs-day3.md` to move it into the folder. Commit: `Add Day 3 edge, firewall, DMZ and ACL configs`.
2. Upload screenshots into the `screenshots` folder as you capture them (for example `web-from-internet.png`, `sandbox-ping-blocked.png`). Commit: `Add Day 3 test screenshots`.
3. Update the README status table to reflect what you really finished.
4. Update `design-plan.md` and the README so the IDS/IPS line says it is represented as a sensor on a mirror port of the CORE-SW1 to CAMPUS-FW1 link, not inline. Also add this sentence under Assumptions in `ip-addressing.md`: "DMZ-SW1, CAMPUS-FW1 management, IDS-IPS1 and AP addresses listed under management are reserved for documentation; they are not configurable in Packet Tracer."
5. Add your two new entries to `copilot-design-log.md` and commit: `Add Day 3 Copilot interactions`.