# Copilot Design Log

GitHub Copilot was used as a review aid for the subnet math, ACL, DHCP, and NAT work in this project. Each entry shows my prompt, a summary of Copilot's answer, my decision (accepted, modified, or rejected), and my technical reason. I checked every answer against my final addressing plan (`ip-addressing.md`) and the tested configuration (`configs/`, `verification.md`) before deciding.

| # | Topic | Decision |
|---|---|---|
| 1 | Subnet math for 10.50.2.192/27 | Accepted |
| 2 | Wildcard mask for 10.50.3.96/27 | Accepted |
| 3 | DHCP exclusions | Accepted |
| 4 | Static NAT versus PAT | Accepted, with an addition |
| 5 | ACL entry order | Principle accepted, example modified |
| 6 | Review of the DSW-A configuration (21 findings) | Modified: most findings rejected or corrected |

## Interaction 1
**My prompt:** In 10.50.2.192/27, what are the subnet mask, network address, usable host range, and broadcast address? Show the steps.

**Copilot's recommendation:** A /27 leaves 5 host bits, so the mask is 255.255.255.224. The block size is 256 - 224 = 32, so subnets start at 0, 32, 64, 96, 128, 160, 192, and 224. The network address is 10.50.2.192, the broadcast address is 10.50.2.223 (one below the next subnet at 10.50.2.224), and the usable range is 10.50.2.193 to 10.50.2.222.

**Decision:** Accepted

**My technical reason:** I recalculated this by hand and with a script. 192 is 6 x 32, so the network address sits on a block boundary. The broadcast address is the last address of the block (192 + 31 = 223), and the usable range runs from network + 1 to broadcast - 1. This matches the Business row (VLAN 20) in my addressing table. Copilot did not say which address is the gateway or how many hosts fit. In my design the gateway is the first usable address, 10.50.2.193 (the SVI on DSW-A), and a /27 holds 2^5 - 2 = 30 usable hosts.

## Interaction 2
**My prompt:** What wildcard mask matches the subnet 10.50.3.96/27 in a Cisco ACL?

**Copilot's recommendation:** The wildcard mask is 0.0.0.31, so the subnet is matched as `10.50.3.96 0.0.0.31`.

**Decision:** Accepted

**My technical reason:** A wildcard mask is the inverse of the subnet mask. The /27 mask is 255.255.255.224, and 255 - 224 = 31, so the wildcard is 0.0.0.31. A script gave the same result. The 10.50.3.96/27 subnet is my IT Sandbox VLAN, and my SANDBOX_IN ACL uses exactly this match for its deny and permit lines.

## Interaction 3
**My prompt:** In a Cisco DHCP pool, why should I exclude the gateway and printer addresses from the dynamic range? Answer in 3 sentences.

**Copilot's recommendation:** Exclude them so DHCP does not lease those addresses to clients. If an address is assigned both statically and dynamically, devices can experience an IP conflict. Exclusions reserve those addresses while allowing DHCP to assign the rest of the pool.

**Decision:** Accepted

**My technical reason:** This is the reason I used exclusions in my design. Each distribution switch excludes the gateway, the static printers, and a spare at the bottom of each pool. For example, the Business pool excludes 10.50.2.193 to 10.50.2.199: the gateway at .193, five printers at .194 to .198, and a spare at .199. DHCP can then only lease addresses from .200 upward, so a lease cannot collide with a static device. Copilot did not mention that the gateway address belongs to the switch SVI, which is why it must also be excluded. My DHCP test (test 14 in `verification.md`) showed clients receiving addresses in the correct range.

## Interaction 4
**My prompt:** What is the difference between static NAT and PAT? Which should I use for a public web server and which for internal PCs? Answer in 4 sentences.

**Copilot's recommendation:** Static NAT permanently maps one inside address to one public address. PAT lets many inside devices share one public address by distinguishing their connections with port numbers. Use static NAT for a public web server that needs a consistent reachable address, and PAT for internal PCs that need outbound Internet access.

**Decision:** Accepted, with one addition of my own

**My technical reason:** This matches my design on EDGE-RTR1. Static NAT maps the DMZ web server 10.50.3.210 to the public address 203.0.113.8, and PAT translates all internal clients to the single address 203.0.113.2. The translations appear in my EDGE-RTR1 screenshot (`screenshots/EDGE-ROUTER-NAT.png`), and tests 9 and 10 passed. Copilot left out one point: static NAT also lets outside hosts start connections to the inside server, whereas PAT only allows return traffic. That is why my firewall allows only TCP 80 and 443 to 10.50.3.210 from outside. Test 16 shows that a ping to the public address is blocked.

## Interaction 5
**My prompt:** In a Cisco extended ACL, why does the order of permit and deny lines matter? Give a 3-line example with a DNS permit before a deny.

**Copilot's recommendation:** An ACL is evaluated from top to bottom and stops at the first match, so a broad deny placed first blocks traffic that a later permit was meant to allow. Its example was:

```
access-list 101 permit udp 10.50.0.0 0.0.255.255 any eq 53
access-list 101 permit tcp 10.50.0.0 0.0.255.255 any eq 53
access-list 101 deny ip 10.50.0.0 0.0.255.255 any
```

**Decision:** Accepted the principle. Modified the example before using it.

**My technical reason:** The first-match rule is correct, and my SANDBOX_IN ACL depends on it. My DNS server 10.50.3.130 is inside 10.50.0.0/16, so if the deny to 10.50.0.0/16 came before the DNS permit, the sandbox could not resolve names. I did not copy Copilot's example for four reasons:
- It permits DNS to any destination, but the sandbox should only reach my DNS server, so mine permits UDP port 53 only to `host 10.50.3.130`.
- Its last line denies all traffic from 10.50.0.0/16, which would also block Internet access. My sandbox needs the Internet, so mine denies only traffic toward the internal 10.50.0.0/16 and then ends with `permit ip any any`.
- Its final deny is redundant, because every ACL already ends with an implicit deny.
- It does not allow DHCP, so the sandbox PC would never receive an address. Mine starts with `permit udp any eq bootpc any eq bootps`.

My final ACL is named SANDBOX_IN and is applied inbound on the VLAN 90 SVI. Test 12 shows the sandbox blocked from Administration and the servers.

## Interaction 6
**My prompt:** Review this Cisco Packet Tracer Layer 3 switch configuration for errors,
missing commands, security problems, and commands that Packet Tracer may not
support. List each issue and the exact fix. Do not rewrite the whole config. DSW-A: enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname DSW-A
ip routing
vlan 10
 name COMPSCI
vlan 20
 name BUSINESS
vlan 70
 name ADMIN
vlan 80
 name IT_STAFF
vlan 90
 name IT_SANDBOX
vlan 100
 name SERVERS
vlan 121
 name WLAN_A
vlan 201
 name MGMT_A
vlan 999
 name NATIVE_UNUSED
interface loopback0
 description ROUTER_ID
 ip address 10.50.5.11 255.255.255.255
interface GigabitEthernet1/0/1
 description ROUTED_TO_CORE-SW1
 no switchport
 ip address 10.50.4.6 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/2
 description ROUTED_TO_CORE-SW2
 no switchport
 ip address 10.50.4.18 255.255.255.252
 no shutdown
interface vlan 10
 description COMPSCI_GW
 ip address 10.50.1.1 255.255.255.128
 no shutdown
interface vlan 20
 description BUSINESS_GW
 ip address 10.50.2.193 255.255.255.224
 no shutdown
interface vlan 70
 description ADMIN_GW
 ip address 10.50.3.65 255.255.255.224
 no shutdown
interface vlan 80
 description IT_STAFF_GW
 ip address 10.50.3.193 255.255.255.240
 no shutdown
interface vlan 90
 description IT_SANDBOX_GW
 ip address 10.50.3.97 255.255.255.224
 no shutdown
interface vlan 100
 description SERVERS_GW
 ip address 10.50.3.129 255.255.255.224
 no shutdown
interface vlan 121
 description WLAN_A_GW
 ip address 10.50.0.1 255.255.255.0
 no shutdown
interface vlan 201
 description MGMT_A_GW
 ip address 10.50.3.161 255.255.255.224
 no shutdown
interface GigabitEthernet1/0/3
 description TRUNK_TO_BLDGA-F1-SW1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,121,201
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/4
 description TRUNK_TO_BLDGA-F1-SW2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,121,201
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/5
 description TRUNK_TO_BLDGA-F2-SW1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,121,201
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/6
 description TRUNK_TO_BLDGA-F2-SW2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 70,80,90,201
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/7
 description TRUNK_TO_SRV-SW1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 100,201
 switchport nonegotiate
 no shutdown
ip dhcp excluded-address 10.50.1.1 10.50.1.7
ip dhcp excluded-address 10.50.2.193 10.50.2.199
ip dhcp excluded-address 10.50.3.65 10.50.3.71
ip dhcp excluded-address 10.50.3.193 10.50.3.197
ip dhcp excluded-address 10.50.3.97 10.50.3.100
ip dhcp excluded-address 10.50.0.1 10.50.0.5
ip dhcp pool COMPSCI
 network 10.50.1.0 255.255.255.128
 default-router 10.50.1.1
 dns-server 10.50.3.130
ip dhcp pool BUSINESS
 network 10.50.2.192 255.255.255.224
 default-router 10.50.2.193
 dns-server 10.50.3.130
ip dhcp pool ADMIN
 network 10.50.3.64 255.255.255.224
 default-router 10.50.3.65
 dns-server 10.50.3.130
ip dhcp pool IT_STAFF
 network 10.50.3.192 255.255.255.240
 default-router 10.50.3.193
 dns-server 10.50.3.130
ip dhcp pool IT_SANDBOX
 network 10.50.3.96 255.255.255.224
 default-router 10.50.3.97
 dns-server 10.50.3.130
ip dhcp pool WLAN_A
 network 10.50.0.0 255.255.255.0
 default-router 10.50.0.1
 dns-server 10.50.3.130
router ospf 1
 router-id 10.50.5.11
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
 network 10.50.0.0 0.0.255.255 area 0
end
write memory
**Copilot's recommendation:** I loaded the exact repository file and compared it against the pasted DSW-A block. Findings are configuration-blocked, and the fix must be applied only within DSW-A.## Configuration review

1. Missing DHCP pool for VLAN 201 / MGMT_A
Issue: VLAN 201 has an SVI and exclusions are not needed, but no DHCP pool is defined. This is not necessarily an error unless management hosts require DHCP.

Exact fix, if management hosts should use DHCP:

Text
ip dhcp excluded-address 10.50.3.161 10.50.3.169
ip dhcp pool MGMT_A
 network 10.50.3.160 255.255.255.224
 default-router 10.50.3.161
 dns-server 10.50.3.130
2. Missing DHCP pool for VLAN 100
Issue: VLAN 100 has an SVI, but no ip dhcp pool SERVERS or excluded-address list is present. Servers are often statically addressed, so this is not an error if that is intentional.

Exact fix, only if servers require DHCP:

Text
ip dhcp excluded-address 10.50.3.129 10.50.3.137
ip dhcp pool SERVERS
 network 10.50.3.128 255.255.255.224
 default-router 10.50.3.129
 dns-server 10.50.3.130
3. DHCP VLAN 201 excludes may conflict with access-switch management addresses
Issue: The access switches use the 10.50.3.160/27 management VLAN, but no DHCP pool is configured. If a pool were enabled later, addresses currently assigned to access switches must remain excluded.

Exact fix: Expand the excluded range before enabling DHCP for VLAN 201:

Text
ip dhcp excluded-address 10.50.3.161 10.50.3.166
This preserves the SVI and documented access-switch management addresses through .166.

4. No VLAN interface-level OSPF settings
Issue: Passive-interface default is valid, but passive behavior is not always reliably parsed or implemented in older Packet Tracer versions.

Exact fix: Explicitly passivating all SVI and management interfaces is clearer:

Text
router ospf 1
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
If passive-interface default is unsupported, use individual commands instead:

Text
router ospf 1
 passive-interface Loopback0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan70
 passive-interface Vlan80
 passive-interface Vlan90
 passive-interface Vlan100
 passive-interface Vlan121
 passive-interface Vlan201
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
5. Broad OSPF network statement advertises unwanted interfaces
Issue: network 10.50.0.0 0.0.255.255 area 0 enables OSPF on every interface with an address in 10.50.0.0/16. Passive-interface default prevents neighbor establishment, but it is broad and difficult to audit.

Exact fix: Use interface-specific or exact-subnet statements:

Text
router ospf 1
 network 10.50.4.4 0.0.0.3 area 0
 network 10.50.4.16 0.0.0.3 area 0
 network 10.50.5.11 0.0.0.0 area 0
 network 10.50.1.0 0.0.0.127 area 0
 network 10.50.2.192 0.0.0.31 area 0
 network 10.50.3.64 0.0.0.31 area 0
 network 10.50.3.192 0.0.0.15 area 0
 network 10.50.3.96 0.0.0.31 area 0
 network 10.50.3.128 0.0.0.31 area 0
 network 10.50.0.0 0.0.0.255 area 0
 network 10.50.3.160 0.0.0.31 area 0
ip ospf ... area 0 interface configuration is even clearer, but Packet Tracer support varies.

6. No OSPF authentication
Issue: OSPF adjacencies use unauthenticated hello packets. In a real network this permits spoofed routing updates.

Exact fix: Configure identical authentication on both uplinks and DSW-A. For simple password authentication:

Text
interface GigabitEthernet1/0/1
 ip ospf authentication
 ip ospf authentication-key <password>
interface GigabitEthernet1/0/2
 ip ospf authentication
 ip ospf authentication-key <password>
On the connected CORE switches:

Text
router ospf 1
 area 0 authentication
or, depending on the desired scope:

Text
interface GigabitEthernet1/0/2
 ip ospf authentication
 ip ospf authentication-key <password>
MD5 is preferable:

Text
interface GigabitEthernet1/0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 <password>
Packet Tracer support for OSPF interface authentication may be limited. Treat authentication as a lab enhancement rather than assuming it is implemented correctly in the simulator.

7. No management-plane security
Issue: There are no passwords, local users, SSH, exec timeout, or secure management ACLs.

Exact fixes:

Text
enable secret <strong-password>
username <admin-name> privilege 15 secret <strong-password>
ip domain-name example.local
crypto key generate rsa
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0
line console 0
 login local
 exec-timeout 10 0
Packet Tracer may not support all RSA-key or SSH commands on Layer 3 switch models. A fallback is local console/VTY passwords:

Text
line console 0
 password <password>
 login
line vty 0 4
 password <password>
 login
 transport input telnet ssh
Do not configure Telnet-only if SSH is available.

8. Native VLAN 999 must exist on neighboring switches
Issue: Every trunk explicitly uses VLAN 999 as native, but the neighboring access switches must also contain and use VLAN 999 consistently.

Exact fix: Verify each linked switch has:

Text
vlan 999
 name NATIVE_UNUSED
and on the DSW-A side and access-switch side:

Text
switchport trunk native vlan 999
switchport trunk allowed vlan <expected-vlan-list>
switchport nonegotiate
Using an unused, dedicated native VLAN is more secure than VLAN 1, but native VLAN mismatches may break all untagged traffic.

9. switchport trunk allowed omits native VLAN 999
Issue: If the platform implements native VLANs outside the allowed-VLAN list, adding native VLAN 999 explicitly avoids ambiguity.

Exact fix:

Text
switchport trunk allowed vlan 999,10,121,201
Repeat with VLAN 999 included on every trunk. This is model-dependent: on some switches native VLAN 999 is not allowed to appear as part of allowed vlan.

10. Trunks lack switchport trunk encapsulation dot1q
Issue: Some multilayer-switch platforms do not default to 802.1Q for trunks.

Exact fix: Place this before switchport mode trunk:

Text
interface GigabitEthernet1/0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
Repeat for Gi1/0/3 through Gi1/0/7. Packet Tracer switches that already default to dot1q may reject this command; switchport trunk encapsulation dot1q is also unnecessary on platforms that do not support ISL.

11. RSTP configuration may be unsupported
Issue: spanning-tree mode rapid-pvst is not supported by every Packet Tracer switch model or may fail silently.

Exact fix: If rejected:

Text
no spanning-tree mode rapid-pvst
spanning-tree mode pvst
12. no switchport availability and interface numbering
Issue: Packet Tracer switch models differ greatly in supported routed interface names and whether Gi1/0/1 exists.

Exact fix: Enter the interface on the actual installed model:

Text
interface GigabitEthernet1/0/1
 no switchport
If no switchport is rejected, the switch model or IOS image does not support routed ports. Use routed links through an actual router, or switch to a model in Packet Tracer that supports Layer 3 switching.

13. Loopback0 is passive in practice
Issue: The Loopback0 address is included by network 10.50.0.0 0.0.255.255 area 0. The loopback advertises correctly even if it is passive, but other routers will not receive hellos from it.

Exact fix: Explicitly make Loopback0 passive:

Text
router ospf 1
 passive-interface Loopback0
This is security-oriented and avoids unnecessary neighbor attempts.

14. OSPF router ID change may require a restart
Issue: router-id 10.50.5.11 does not always take effect while OSPF is already running.

Exact fix:

Text
clear ip ospf process
Confirm when prompted or reload the switch if Packet Tracer does not support this command:

Text
reload
15. DHCP exclusions do not cover gateway or reservations precisely
Issue: Exclusions include .1 through .7 on VLAN 10, although only the gateway and a small range need reservation. This is not fatal but leaves those addresses unavailable. The WLAN range excludes .1-.5, and the IT staff range excludes .193-.197; these ranges are reasonable only if adjacent devices need reservations.

Exact fix: Reduce exclusions to only reserved addresses. For example:

Text
no ip dhcp excluded-address 10.50.1.1 10.50.1.7
ip dhcp excluded-address 10.50.1.1 10.50.1.1
Repeat for .193, .65, .193, .97, and .1 only. The pool system reserves the default gateway automatically, so the gateway does not need to be excluded by some implementations.

16. DHCP server has no DNS server fallback or domain name
Issue: dns-server 10.50.3.130 assumes that host is functioning. There is no domain-name, and Packet Tracer may reject the pool if the DNS server is unreachable or not configured.

Exact fix:

Text
ip domain-name example.local
ip dhcp pool COMPSCI
 domain-name example.local
 dns-server 10.50.3.130
Repeat domain-name as needed. Packet Tracer DHCP pools may require only network, default-router, and dns-server.

17. Missing end/save behavior
Issue: The pasted block does appear to leave out end and write memory from the displayed text. The repository file includes both.

Exact fix:

Text
end
write memory
18. Missing STP protections on access trunks
Issue: Trunk links should enable root guard or BPDU guard where appropriate, and unused ports should be shut down.

Exact fix: Shutdown unused ports and protect access-facing ports:

Text
interface range GigabitEthernet1/0/8 - 48
 shutdown
 switchport mode access
 switchport access vlan 999
 switchport nonegotiate
Packet Tracer interface ranges, Gi port counts, and bpduguard support vary. Use the exact range supported by the selected switch model.

19. VLAN 999 and native VLAN security
Issue: VLAN 999 contains no access interfaces and is intended as a native VLAN. This is good, but unused VLAN 999 should not have an SVI or routing.

Exact fix: No SVI is needed:

Text
! Do not configure interface Vlan999
If it is accidentally created, remove it:

Text
no interface vlan 999
20. Missing service password-encryption
Issue: Plaintext or reversible-password storage is used elsewhere in the configuration or common lab configurations.

Exact fix:

Text
service password-encryption
Packet Tracer generally supports this command, but it is weak encryption and should not be considered real security.

21. Commands unsupported in Packet Tracer
Issue: Packet Tracer is not a full IOS implementation.

Exact fix: For unsupported commands, remove or replace them with known-supported alternatives:

switchport trunk encapsulation dot1q — remove on switches that only support dot1q.
switchport nonegotiate — remove if rejected.
passive-interface default — remove and use explicit passive-interface commands if rejected.
OSPF authentication and MD5 — remove or test individually because Packet Tracer versions vary.
SSH/RSA key commands — use console or Telnet only if the selected switch model does not support SSH.
spanning-tree mode rapid-pvst — fall back to PVST.
clear ip ospf process — reload the switch if unsupported.
Interface ip ospf commands — use OSPF network statements if interface-level commands are unsupported.
The repository URL confirms the DSW-A block is consistent with the generated lab configuration.
**Decision:** Modified. I accepted a small number of findings as checks or
contingencies, rejected most of the rest, and corrected several wrong fixes.

**My technical reason:** I compared all 21 findings against my DSW-A
configuration and addressing plan.

Rejected as incorrect or harmful:
- Reducing DHCP exclusions to the gateway only (finding 15) would let DHCP lease
  the static printer addresses. VLAN 10 excludes .1 to .7 for the gateway, five
  printers, and a spare.
- Excluding only up to .166 on VLAN 201 (finding 3) would leave .167 to .172
  uncovered, because my 11 management devices use .162 to .172. VLAN 201 and
  the Servers VLAN are static by design, so neither needs a DHCP pool.
- Adding VLAN 999 to the trunk allowed lists (finding 9) would let the
  intentionally unused native VLAN carry traffic.
- The proposed shutdown range Gi1/0/8-48 does not exist on a 24-port model.

Accepted or kept as reference: confirming native VLAN 999 on both trunk ends
(finding 8), restarting OSPF after a router-ID change (14), and the Packet
Tracer fallbacks (4, 10, 11, 12, 21), to be used only if a command is rejected.

Deferred: exact-subnet OSPF statements (5). I verified the eight SVI statements
are correct, but I kept one /16 statement because all campus addressing is in 10.50.0.0/16, and passive-interface default keeps the user VLANs from
forming neighbors.
