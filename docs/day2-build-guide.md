# Day 2 Build Guide: Campus Backbone, VLANs, and OSPF

Goal for tonight: all three buildings, core, VLANs, trunks, gateways, inter-VLAN routing and OSPF, proven with at least one working test PC in several VLANs. Internet, DMZ, firewall rules and wireless come later.

> **Deadline check.** The packet lists December 4, 2026 as the due date. If that is still firm, ask your instructor about an extension now. If not, build in the priority order marked **[P1]**, **[P2]** below, so partial work still earns points.

## 1. Devices to place

| Device | Packet Tracer model | Count | Notes |
|---|---|---|---|
| CORE-SW1, CORE-SW2 | 3650-24PS (Layer 3 switch) | 2 | Building A server room |
| DSW-A, DSW-B, DSW-C | 3650-24PS | 3 | One per building |
| Access switches (10 plus SRV-SW1) | 2960-24TT | 11 | Names in section 2 |
| EDGE-RTR1, ISP-RTR | 2911 router | 2 | Place, name and cable now; configure Day 3 |
| CAMPUS-FW1 | ASA 5506-X (or closest) | 1 | Place and name now; configure Day 3 |
| IDS-IPS1 | closest device, labeled | 1 | Place now; see your instructor's guidance on representation |
| Test PCs | PC | 7 | Section 4 |

If your Packet Tracer lacks a model, pick the closest Layer 3 switch that supports `ip routing`, and write the real model in your documentation. Use Packet Tracer's rectangle and text tools to draw and label **Building A, B, C, Floor 1, Floor 2, Server Room and Outdoor Common Area**.

## 2. Cabling [P1]

| Link | Port 1 | Port 2 | Cable |
|---|---|---|---|
| CORE-SW1 to CORE-SW2 | CORE-SW1 Gi1/0/1 | CORE-SW2 Gi1/0/1 | Fiber if available, otherwise copper labeled "fiber backbone" |
| CORE-SW1 to DSW-A | CORE-SW1 Gi1/0/2 | DSW-A Gi1/0/1 | Fiber if available, otherwise copper labeled "fiber backbone" |
| CORE-SW1 to DSW-B | CORE-SW1 Gi1/0/3 | DSW-B Gi1/0/1 | Fiber if available, otherwise copper labeled "fiber backbone" |
| CORE-SW1 to DSW-C | CORE-SW1 Gi1/0/4 | DSW-C Gi1/0/1 | Fiber if available, otherwise copper labeled "fiber backbone" |
| CORE-SW2 to DSW-A | CORE-SW2 Gi1/0/2 | DSW-A Gi1/0/2 | Fiber if available, otherwise copper labeled "fiber backbone" |
| CORE-SW2 to DSW-B | CORE-SW2 Gi1/0/3 | DSW-B Gi1/0/2 | Fiber if available, otherwise copper labeled "fiber backbone" |
| CORE-SW2 to DSW-C | CORE-SW2 Gi1/0/4 | DSW-C Gi1/0/2 | Fiber if available, otherwise copper labeled "fiber backbone" |
| DSW-A to BLDGA-F1-SW1 | DSW-A Gi1/0/3 | BLDGA-F1-SW1 Gi0/1 | Copper straight-through |
| DSW-A to BLDGA-F1-SW2 | DSW-A Gi1/0/4 | BLDGA-F1-SW2 Gi0/1 | Copper straight-through |
| DSW-A to BLDGA-F2-SW1 | DSW-A Gi1/0/5 | BLDGA-F2-SW1 Gi0/1 | Copper straight-through |
| DSW-A to BLDGA-F2-SW2 | DSW-A Gi1/0/6 | BLDGA-F2-SW2 Gi0/1 | Copper straight-through |
| DSW-A to SRV-SW1 | DSW-A Gi1/0/7 | SRV-SW1 Gi0/1 | Copper straight-through |
| DSW-B to BLDGB-F1-SW1 | DSW-B Gi1/0/3 | BLDGB-F1-SW1 Gi0/1 | Copper straight-through |
| DSW-B to BLDGB-F1-SW2 | DSW-B Gi1/0/4 | BLDGB-F1-SW2 Gi0/1 | Copper straight-through |
| DSW-B to BLDGB-F2-SW1 | DSW-B Gi1/0/5 | BLDGB-F2-SW1 Gi0/1 | Copper straight-through |
| DSW-B to BLDGB-F2-SW2 | DSW-B Gi1/0/6 | BLDGB-F2-SW2 Gi0/1 | Copper straight-through |
| DSW-C to BLDGC-F1-SW1 | DSW-C Gi1/0/3 | BLDGC-F1-SW1 Gi0/1 | Copper straight-through |
| DSW-C to BLDGC-F2-SW1 | DSW-C Gi1/0/4 | BLDGC-F2-SW1 Gi0/1 | Copper straight-through |

If you cable different ports than listed, change the matching interface name in that device's config block. Interface mismatches are the most common cause of dead links.

## 3. Build order (maps to your Day 2 steps)

1. **[P1] Place and cable** everything in sections 1 and 2 (steps 1 and 6 of the plan). Rename each device's display name and hostname to the exact names used here (step 2).
2. **[P1] Paste configs: access switches first**, then distribution, then core. Source: `configs-day2.md`. This creates VLANs, trunks, access ports, SVIs, DHCP and OSPF (steps 3 to 5).
3. **[P1] Check links.** On each DSW, run `show interfaces trunk` and `show ip interface brief`. Trunks should be up and the SVIs should show up/up.
4. **[P1] Place test PCs** (section 4), set each to **DHCP**, and test gateways (step 7).
5. **[P1] OSPF.** On CORE-SW1 run `show ip ospf neighbor`. You should see 4 neighbors (CORE-SW2, DSW-A, DSW-B, DSW-C). Each DSW should show 2 (both cores). Then run `show ip route ospf` (steps 9 and 10).
6. **[P2] Inter-VLAN and inter-building pings** (steps 8 and 10), table in section 5.
7. **[P2] Save** the `.pkt` often, take screenshots, and commit configs and screenshots to GitHub.

## 4. Test PCs

| PC name | Connect to | VLAN | Expected DHCP address | Expected gateway |
|---|---|---|---|---|
| PC-CS | BLDGA-F1-SW1 fa0/1 | 10 | 10.50.1.8 (first free lease) | 10.50.1.1 |
| PC-BUS | BLDGA-F1-SW2 fa0/16 | 20 | 10.50.2.200 (first free lease) | 10.50.2.193 |
| PC-ADM | BLDGA-F2-SW2 fa0/1 | 70 | 10.50.3.72 (first free lease) | 10.50.3.65 |
| PC-ENG | BLDGB-F1-SW1 fa0/1 | 30 | 10.50.2.138 (first free lease) | 10.50.2.129 |
| PC-MS | BLDGB-F1-SW2 fa0/1 | 40 | 10.50.2.234 (first free lease) | 10.50.2.225 |
| PC-HUM | BLDGC-F1-SW1 fa0/1 | 50 | 10.50.3.9 (first free lease) | 10.50.3.1 |
| PC-ART | BLDGC-F1-SW1 fa0/5 | 60 | 10.50.3.40 (first free lease) | 10.50.3.33 |

Optional server test: place DNS-SRV1 on SRV-SW1 fa0/1 with static IP 10.50.3.130, mask 255.255.255.224, gateway 10.50.3.129.

Packet Tracer assigns leases in order, so the exact addresses can differ if you connect PCs in a different order. What must hold: the address lies in the right subnet and above the excluded range.

## 5. Predicted test results (record real results in `verification.md`)

Run pings from each PC's **Desktop > Command Prompt**. The first ping often times out while ARP resolves, so run it twice.

| # | Test | Command | Expected |
|---|---|---|---|
| 1 | PC-CS to its gateway | `ping 10.50.1.1` | Success |
| 2 | PC-BUS to its gateway | `ping 10.50.2.193` | Success |
| 3 | PC-CS to PC-BUS (inter-VLAN, same building) | `ping 10.50.2.200` | Success (no ACLs yet) |
| 4 | PC-CS (A) to PC-ENG (B) | `ping 10.50.2.138` | Success, routed through core |
| 5 | PC-CS (A) to PC-HUM (C) | `ping 10.50.3.9` | Success |
| 6 | PC-ENG (B) to PC-HUM (C) | `ping 10.50.3.9` | Success |
| 7 | PC-ADM to PC-MS (A to B) | `ping 10.50.2.234` | Success |
| 8 | PC-CS to DNS-SRV1 (optional) | `ping 10.50.3.130` | Success |

Evidence to capture: `show ip ospf neighbor` on CORE-SW1, `show ip route ospf` on DSW-A, `show vlan brief` and `show interfaces trunk` on one access switch, `show ip dhcp binding` on a DSW, and each successful ping.

## 6. If something fails

| Symptom | Likely cause | Check |
|---|---|---|
| PC gets 169.254.x.x | Port in wrong VLAN, trunk down, or DHCP pool missing | `show vlan brief`, `show interfaces trunk`, `show ip dhcp pool` on the DSW |
| SVI shows down/down | VLAN missing, or no active port or trunk carrying it | `show vlan brief`; confirm the trunk's allowed list includes the VLAN |
| OSPF neighbor missing | Interface still shut, IP mismatch, or passive interface | `show ip interface brief`; the routed port must be `no passive-interface` |
| PC pings gateway but not other VLANs | `ip routing` missing, or OSPF not advertising | `show ip route`, `show running-config | section ospf` |
| Ping to another building fails once, then works | ARP delay | Ping again |
| Command rejected | Packet Tracer difference | See the notes at the top of `configs-day2.md`; log the fix in Copilot log |

## 7. Copilot interactions for Day 2 (log your real prompts and decisions)

**Prompt A (OSPF).**

```
I have two Layer 3 core switches and three Layer 3 distribution switches in Cisco Packet Tracer. Routed point-to-point links use these /30 networks: 10.50.4.0/30 (CORE-SW1 to CORE-SW2), 10.50.4.4/30 (CORE-SW1 to DSW-A), 10.50.4.8/30 (CORE-SW1 to DSW-B), 10.50.4.12/30 (CORE-SW1 to DSW-C), 10.50.4.16/30 (CORE-SW2 to DSW-A), 10.50.4.20/30 (CORE-SW2 to DSW-B), 10.50.4.24/30 (CORE-SW2 to DSW-C). All user VLAN SVIs are inside 10.50.0.0/16. Write the OSPF area 0 configuration for DSW-A that keeps the user SVIs passive, and explain each command. Flag anything that may not work in Packet Tracer.
```

Check: correct wildcard masks (0.0.0.3 for a /30, 0.0.255.255 for the /16), a unique router ID, SVIs passive but routed ports not, and no invented commands.

**Prompt B (review your own config).** Paste the DSW-A block from `configs-day2.md` and ask:

```
Review this Cisco Packet Tracer Layer 3 switch configuration for errors, missing commands, and security problems. List each issue and the exact fix.
```

This is the best prompt for your required correction entry: decide which of Copilot's findings are real (check each against the config and Packet Tracer's behavior) and which are wrong, and log both.

## 8. Commit to GitHub when done

Upload `configs-day2.md`, your screenshots (into a `screenshots` folder), and the `.pkt` file if your class allows it. Suggested message: `Add Day 2 device configs and test evidence`. Update the README status table.
