# Verification Results

Every row below starts as "Not yet tested". I change the Actual and Result columns only after I run the test in Packet Tracer, and I add a screenshot link as evidence. Expected values come from my design (see `ip-addressing.md` and `configs/`).

## Required tests

| # | Test | Source | Destination | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | Department workstation to local gateway | PC-CS | 10.50.1.1 | Reachable | Reachable | Pass | [Test1](screenshots/Test1.png) |
| 2 | Department workstation to another building | PC-CS | PC-ENG | Reachable | Reachable | Pass | [Test2](screenshots/Test2.png) |
| 3 | Department workstation to campus server | PC-CS | FILE-SRV1 10.50.3.133 | Reachable | Reachable | Pass | [Test3](screenshots/Test3.png) |
| 4 | Wireless client to wireless gateway | Smartphone (Building A) | 10.50.0.1 | Reachable | Reachable | Pass | [Test4](screenshots/Test4.png) |
| 5 | Wireless client to campus server | Smartphone | FILE-SRV1 10.50.3.133 | Reachable | Reachable | Pass | [Test5](screenshots/Test5.png) |
| 6 | Wireless client to Internet | Smartphone | 198.51.100.10 | Reachable | Reachable | Pass | [Test6](screenshots/Test6.png) |
| 7 | Administrative workstation to authorized server | PC-ADM (10.50.3.72) | APP-SRV1 10.50.3.131 | Reachable | Reachable | Pass | [Test7](screenshots/Test7.png) |
| 8 | IT workstation to infrastructure device | PC-ITS | BLDGA-F1-SW1 10.50.3.162 | Reachable | Reachable | Pass | [Test8](screenshots/Test8.png) |
| 9 | Internal workstation to Internet | PC-CS | 198.51.100.10 | Reachable, source translated by PAT | Reachable, source translated by PAT | Pass | [Test9](screenshots/Test9.png) |
| 10 | External host to DMZ web server | EXT-HOST1 | http://203.0.113.8 | Web page loads | Web page loaded | Pass | [Test10](screenshots/Test10.png) |
| 11 | External host to internal workstation | EXT-HOST1 | PC-CS 10.50.1.8 | Blocked | Blocked | Pass | [Test11](screenshots/Test11.png) |
| 12 | IT Sandbox to prohibited administrative resource | PC-SBX | PC-ADM 10.50.3.72 and FILE-SRV1 10.50.3.133 | Blocked | Reachable | Fail | [Test12](screenshots/Test12.png) |
| 13 | Inter-building routing | PC-ENG | PC-HUM 10.50.3.9 | Reachable | Reachable | Pass | [Test13](screenshots/Test13.png) |
| 14 | DHCP assignment | Each test PC | `ipconfig /all` | Correct subnet, gateway, DNS | Correct subnet, gateway, DNS | Pass | [Test14](screenshots/Test14.png) |
| 15 | DNS name resolution | PC-CS | web-dmz1.northstar.test | Resolves to 10.50.3.210 | Resolved to 10.50.3.210 | Pass | [Test15](screenshots/Test15.png) |

## Extra tests

| # | Test | Source | Destination | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|---|---|
| 16 | Public web server only allows web ports | EXT-HOST1 | ping 203.0.113.8 | Blocked | Blocked | Pass | [Test16](screenshots/Test16.png) |
| 17 | Management network is protected | PC-CS | BLDGA-F1-SW1 10.50.3.162 | Blocked (PC-ITS succeeds) | Reachable (PC-ITS succeeds) | Fail | [Test17](screenshots/Test17.png) |

## Why the blocked tests are correct

Fill these in after the tests run. Use the evidence you actually saw.

- **Test 11:** The external host has no path to private space. The ISP router has no route to 10.0.0.0/8 addresses, and CAMPUS-FW1 allows only web traffic to the DMZ server and return traffic for connections that started inside. Failure means the internal network is not exposed.
- **Test 12:** SANDBOX_IN denies traffic from the sandbox to the rest of 10.50.0.0/16 except DNS. Failure means the sandbox is isolated. Cite the hit count from `show access-lists` on the distribution switch.
- **Test 16:** Only TCP 80/443 to 10.50.3.210 is permitted from outside, so ping to the public address is dropped.
- **Test 17:** MGMT_PROTECT permits only the IT network (10.50.3.192/28) to reach management addresses.

## Supporting output



- `show ip ospf neighbor` on CORE-SW1 and each distribution switch | [CoreSW1](screenshots/SW1-OSPF.png) |
- `show ip route ospf` on DSW-A | [DSW-A OSPF Route](screenshots/DSW-A-OSPF-ROUTE.png) |
- `show ip nat translations` on EDGE-RTR1 | [Edge Router NAT](screenshots/EDGE-ROUTER-NAT.png) |


## Problems found and fixed

| Problem | Cause | Fix |
|---|---|---|
| | | |
