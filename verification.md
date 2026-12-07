# Verification Results

Every row below starts as "Not yet tested". I change the Actual and Result columns only after I run the test in Packet Tracer, and I add a screenshot link as evidence. Expected values come from my design (see `ip-addressing.md` and `configs/`).

## Required tests

| # | Test | Source | Destination | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | Department workstation to local gateway | PC-CS | 10.50.1.1 | Reachable | Reachable | Pass | [test1](screenshots/test1.png) |
| 2 | Department workstation to another building | PC-CS | PC-ENG | Reachable | Reachable | Pass | [test2](screenshots/test2.png) |
| 3 | Department workstation to campus server | PC-CS | FILE-SRV1 10.50.3.133 | Reachable | | Not yet tested | |
| 4 | Wireless client to wireless gateway | Smartphone (Building A) | 10.50.0.1 | Reachable | | Not yet tested | |
| 5 | Wireless client to campus server | Smartphone | FILE-SRV1 10.50.3.133 | Reachable | | Not yet tested | |
| 6 | Wireless client to Internet | Smartphone | 198.51.100.10 | Reachable | | Not yet tested | |
| 7 | Administrative workstation to authorized server | PC-ADM (10.50.3.72) | APP-SRV1 10.50.3.131 | Reachable | | Not yet tested | |
| 8 | IT workstation to infrastructure device | PC-ITS | BLDGA-F1-SW1 10.50.3.162 | Reachable | | Not yet tested | |
| 9 | Internal workstation to Internet | PC-CS | 198.51.100.10 | Reachable, source translated by PAT | | Not yet tested | |
| 10 | External host to DMZ web server | EXT-HOST1 | http://203.0.113.8 | Web page loads | | Not yet tested | |
| 11 | External host to internal workstation | EXT-HOST1 | PC-CS 10.50.1.8 | **Blocked** | | Not yet tested | |
| 12 | IT Sandbox to prohibited administrative resource | PC-SBX | PC-ADM 10.50.3.72 and FILE-SRV1 10.50.3.133 | **Blocked** | | Not yet tested | |
| 13 | Inter-building routing | PC-ENG | PC-HUM 10.50.3.9 | Reachable | | Not yet tested | |
| 14 | DHCP assignment | Each test PC | `ipconfig /all` | Correct subnet, gateway, DNS | | Not yet tested | |
| 15 | DNS name resolution | PC-CS | web-dmz1.northstar.test | Resolves to 10.50.3.210 | | Not yet tested | |

## Extra tests

| # | Test | Source | Destination | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|---|---|
| 16 | Public web server only allows web ports | EXT-HOST1 | ping 203.0.113.8 | **Blocked** | | Not yet tested | |
| 17 | Management network is protected | PC-CS | BLDGA-F1-SW1 10.50.3.162 | **Blocked** (PC-ITS succeeds) | | Not yet tested | |

## Why the blocked tests are correct

Fill these in after the tests run. Use the evidence you actually saw.

- **Test 11:** The external host has no path to private space. The ISP router has no route to 10.0.0.0/8 addresses, and CAMPUS-FW1 allows only web traffic to the DMZ server and return traffic for connections that started inside. Failure means the internal network is not exposed.
- **Test 12:** SANDBOX_IN denies traffic from the sandbox to the rest of 10.50.0.0/16 except DNS. Failure means the sandbox is isolated. Cite the hit count from `show access-lists` on the distribution switch.
- **Test 16:** Only TCP 80/443 to 10.50.3.210 is permitted from outside, so ping to the public address is dropped.
- **Test 17:** MGMT_PROTECT permits only the IT network (10.50.3.192/28) to reach management addresses.

## Supporting output

Add screenshots to the `screenshots/` folder and link them above. Useful ones:

- `show ip ospf neighbor` on CORE-SW1 and each distribution switch
- `show ip route ospf` on DSW-A
- `show access-lists` on the switch that holds SANDBOX_IN (shows hit counts)
- `show ip nat translations` on EDGE-RTR1
- Simulation Mode view of a dropped packet for tests 11 and 12

## Problems found and fixed

| Problem | Cause | Fix |
|---|---|---|
| | | |
