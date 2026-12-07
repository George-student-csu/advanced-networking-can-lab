# Day 4: Test, Fix, Document, Submit

Rule for today: **a result goes in `verification.md` only if you saw it happen.** The expected column is a prediction. The actual column is what Packet Tracer showed.

## Step 1: Back up the file
1. In Packet Tracer: **File > Save As** `CAN_Project_Final_Backup.pkt`.
2. Then **Save As** `CAN_Project.pkt` and keep working in that one.
3. Re-save a numbered copy (`CAN_Project_v2.pkt`) after each major fix.

## Step 2: Save all device configs
Packet Tracer only keeps configs that were saved. On every switch, router, and the ASA, run:

```
end
write memory
```

On the ASA use `write memory` from privileged mode. Skipping this is the most common reason a reopened file "loses" its configuration.

## Step 3: Check the network before the 15 tests
Run these first. If they fail, the tests will fail for the same reason.

| Where | Command | What you should see |
|---|---|---|
| CORE-SW1 | `show ip ospf neighbor` | DSW-A, DSW-B, DSW-C, and CORE-SW2 as FULL |
| CORE-SW1 | `show ip route 0.0.0.0` | Default route via 10.50.4.30 |
| DSW-A | `show ip route ospf` | Routes to the other buildings and 0.0.0.0/0 |
| DSW-A | `show ip interface brief` | All SVIs up/up |
| CAMPUS-FW1 | `show interface ip brief` | Three interfaces up |
| EDGE-RTR1 | `show ip interface brief` | Both interfaces up |

Take a screenshot of the OSPF neighbor output now. It is evidence for the repo.

## Step 4: Run the tests
Do them in order. For each one:

1. Run the command from the source device (Desktop > Command Prompt, or Web Browser for test 10).
2. Screenshot the result with the device name visible.
3. Fill in the **Actual** and **Result** columns in `verification.md`.

Tip for pings: the first ping often times out while ARP resolves. Run it twice and record the second result.

| # | Source | Command |
|---|---|---|
| 1 | PC-CS | `ping 10.50.1.1` |
| 2 | PC-CS | `ping 10.50.2.138` |
| 3 | PC-CS | `ping 10.50.3.133` |
| 4 | Smartphone | `ping 10.50.0.1` |
| 5 | Smartphone | `ping 10.50.3.133` |
| 6 | Smartphone | `ping 198.51.100.10` |
| 7 | PC-ADM | `ping 10.50.3.131` |
| 8 | PC-ITS | `ping 10.50.3.162` |
| 9 | PC-CS | `ping 198.51.100.10`, then `show ip nat translations` on EDGE-RTR1 |
| 10 | EXT-HOST1 | Web Browser: `http://203.0.113.8` |
| 11 | EXT-HOST1 | `ping 10.50.1.8` (should fail) |
| 12 | PC-SBX | `ping 10.50.3.72` and `ping 10.50.3.133` (should fail) |
| 13 | PC-ENG | `ping 10.50.3.9` |
| 14 | each PC | `ipconfig /all` |
| 15 | PC-CS | `ping web-dmz1.northstar.test` |

For tests 11 and 12, also use **Simulation Mode**: send the ping, step through, and screenshot the point where the packet is dropped. Then run `show access-lists` on the switch with SANDBOX_IN and screenshot the hit counter. That is your proof the block is deliberate.

## Step 5: If a test fails
Use the order from the assignment, with the most likely causes for this design:

| Check | Where to look in this network |
|---|---|
| Link up, interface enabled | `show ip interface brief`; red link light in Packet Tracer |
| IP, mask, gateway | `ipconfig /all` on the PC. If it shows 169.254.x.x, DHCP failed |
| Port in correct VLAN | `show vlan brief` on the access switch |
| Trunk working | `show interfaces trunk`; check the allowed VLAN list |
| VLAN exists | `show vlan brief` on each switch the VLAN crosses |
| Layer 3 interface | `show ip interface brief` on the distribution switch |
| Route to destination | `show ip route` on the distribution and core switches |
| Return path | `show ip route` on the *far* device. The reply needs a route back |
| ACL blocking | `show access-lists` and look for counters that increase |
| Firewall blocking | CAMPUS-FW1 `show access-list` and `show xlate` |
| NAT | EDGE-RTR1 `show ip nat translations` and `show ip nat statistics` |

Change one thing at a time, retest, and write the problem and fix in the **Problems found and fixed** table. A fault you found and repaired is good evidence of real work.

## Step 6: Clean up the Packet Tracer file
- Delete stray test devices and spare cables.
- Rename the devices to match `ip-addressing.md`.
- Use the **Note** tool (the "T" in the toolbar) to label: Building A, B, C; floors; the server room; the DMZ; the Internet; the outdoor wireless area; and VLAN areas.
- Use the **rectangle** tool to draw boxes around each building and the server room.

## Step 7: README outline
Open `README.md`, click the pencil, and make sure these headings exist. Each section should be a short paragraph or table, taken from `design-plan.md` and `ip-addressing.md`.

```markdown
# Northstar Campus Network

## Overview
## Buildings
## Architecture (core, distribution, access)
## VLAN strategy
## IPv4 addressing strategy
## Routing strategy
## Wireless strategy
## Server architecture
## DMZ
## Firewall and security strategy
## Internet connectivity
## Verification summary
## Copilot usage summary
## Repository contents
## Known limitations
```

Two notes for the README:
- **Verification summary:** write only totals you actually have, such as "X of 15 required tests passed, with the two must-fail tests blocked as designed". Link to `verification.md`.
- **Known limitations:** be honest. For example, say the IDS/IPS is represented as a sensor on a mirror port, and list any test that did not pass.

## Step 8: Review the Copilot log
For each entry check these four things:
1. The prompt is quoted or summarized accurately.
2. The decision is stated as accepted, modified, or rejected.
3. The technical reason is specific, such as "the wildcard mask 0.0.0.31 matches a /27" rather than "it looked right".
4. At least one entry is rejected or modified, and you explain what was wrong. Day 2 interaction 4 covers this.

You need at least five entries. Run prompt 6 from the Day 3 guide if you have fewer.

## Step 9: GitHub final check
The repo should contain:

```
README.md
copilot-design-log.md
ip-addressing.md
verification.md
design-plan.md
topology-sketch.png
day2-build-guide.md
day3-build-guide.md
day4-guide.md
configs/configs-day2.md
configs/configs-day3.md
screenshots/...
```

Then:
- Open the repo in a private or incognito window to confirm it is visible.
- Search for any password or passphrase. There should be none.
- Click the commits count and confirm there are many separate commits.
- Upload the `.pkt` with **Add file > Upload files**.

## Step 10: Reopen test
1. Close Packet Tracer completely.
2. Reopen it and open the **exact file you will submit**.
3. Run tests 1, 3, 6, 10, and 12 again.
4. If a device lost its config, you missed `write memory` in Step 2. Fix it and save again.

## Step 11: Submit
Submit the GitHub repository link and the final `.pkt`. Confirm your instructor has access.
