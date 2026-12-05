# Copilot Design Log

## Interaction 1
**My prompt:** I'm designing a campus network from 10.50.0.0/16 using VLSM. For each network
below, show the arithmetic: required addresses = hosts + 50% growth (rounded
up) + 1 for the gateway, then the host bits, CIDR prefix, subnet mask, and
number of usable hosts.

- Computer Science: 45 hosts
- Business: 15 hosts
- Humanities: 16 hosts
- IT Staff: 6 hosts
- Wireless Building A: 120 hosts
**Copilot's recommendation:** Using required addresses = hosts + ⌈hosts × 50%⌉ + 1 gateway, choose the smallest subnet whose usable-host count meets that requirement. Allocating from largest to smallest:

Network	Arithmetic	Required addresses	Host bits	CIDR	Subnet mask	Usable hosts	Suggested subnet
Wireless Building A	120 + ⌈60⌉ + 1	181	8	/24	255.255.255.0	254	10.50.0.0/24
Computer Science	45 + ⌈22.5⌉ + 1	69	7	/25	255.255.255.128	126	10.50.1.0/25
Humanities	16 + ⌈8⌉ + 1	25	5	/27	255.255.255.224	30	10.50.1.128/27
Business	15 + ⌈7.5⌉ + 1	24	5	/27	255.255.255.224	30	10.50.1.160/27
IT Staff	6 + ⌈3⌉ + 1	10	4	/28	255.255.255.240	14	10.50.1.192/28
Usable hosts are calculated as 2^host bits − 2 (excluding the network and broadcast addresses). The gateway uses one of those usable addresses.
**Decision:** Accepted
**My technical reason:** I recalculated each network by hand and with a script.
Required addresses = hosts + 50% growth (rounded up) + 1 gateway. For Computer
Science that is 45 + 23 + 1 = 69, which needs 7 host bits (2^7 - 2 = 126 >= 69),
so /25. The other results also check out: Wireless A 181 -> /24, Humanities 25 ->
/27, Business 24 -> /27, IT Staff 10 -> /28. Each prefix is the smallest one that
holds the requirement, so no address space is wasted. Copilot correctly rounded
22.5 up to 23 instead of down. These prefixes match the ones in my
ip-addressing.md.

## Interaction 2
**My prompt:** Using those prefixes, allocate the five networks from 10.50.0.0/16 with VLSM,
largest first, with no overlaps. For each give the network address, subnet
mask, default gateway (first usable), usable host range, and broadcast address.
**Copilot's recommendation:** Using the /24, /25, /27, /27, and /28 allocations, largest-first:

Network	Network address	Subnet mask	Default gateway	Usable host range	Broadcast
Wireless Building A	10.50.0.0	255.255.255.0	10.50.0.1	10.50.0.1–10.50.0.254	10.50.0.255
Computer Science	10.50.1.0	255.255.255.128	10.50.1.1	10.50.1.1–10.50.1.126	10.50.1.127
Humanities	10.50.1.128	255.255.255.224	10.50.1.129	10.50.1.129–10.50.1.158	10.50.1.159
Business	10.50.1.160	255.255.255.224	10.50.1.161	10.50.1.161–10.50.1.190	10.50.1.191
IT Staff	10.50.1.192	255.255.255.240	10.50.1.193	10.50.1.193–10.50.1.206	10.50.1.207
The next available address is 10.50.1.208.
**Decision:** Accepted the method and calculations; modified the placement for
my final plan.
**My technical reason:** I verified each row. Every network address sits on its
block boundary (the /25 at .0, the /27s at .128 and .160, the /28 at .192), the
ranges do not overlap, each gateway is the first usable address, each broadcast
is the last address of its block, and no host address equals a network or
broadcast address. Copilot also placed Humanities before Business because 25
addresses is larger than 24, which is correct for largest-first VLSM. I did not
copy these addresses directly because this prompt covered only five networks.
My full plan allocates 17 networks together (departments, servers, DMZ, three
wireless and three management networks) from 10.50.0.0/16, so the placement of
most networks differs. Wireless A (10.50.0.0/24) and Computer Science
(10.50.1.0/25) did stay the same.

## Interaction 3
**My prompt:** In Cisco Packet Tracer I have a Layer 3 switch named DSW-A with router ID
10.50.5.11. It has two routed /30 uplinks: Gi1/0/1 (10.50.4.6/30, to CORE-SW1)
and Gi1/0/2 (10.50.4.18/30, to CORE-SW2). It has these user SVIs, which must
not form OSPF neighbors: VLAN 10 10.50.1.0/25, VLAN 20 10.50.2.192/27,
VLAN 70 10.50.3.64/27, VLAN 80 10.50.3.192/28, VLAN 90 10.50.3.96/27,
VLAN 100 10.50.3.128/27, VLAN 121 10.50.0.0/24, VLAN 201 10.50.3.160/27.
Write the OSPF area 0 configuration, explain each command, and flag anything
that may not work in Packet Tracer.
**Copilot's recommendation:** Use passive-interface default, then explicitly enable OSPF hellos on the two routed uplinks. This advertises the connected SVI networks without forming OSPF neighbors on them.
Text

router ospf 1
 router-id 10.50.5.11
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
 network 10.50.0.0 0.0.255.255 area 0

This matches the DSW-A OSPF block in the repository configuration.

router ospf 1 starts OSPF process 1; the process number is locally significant.
router-id 10.50.5.11 sets DSW-A’s OSPF router ID. If OSPF is already running, the change may require restarting the OSPF process or reloading the device to take effect.
passive-interface default suppresses OSPF neighbor-forming hellos on all interfaces by default. Passive interfaces can still have their connected networks advertised.
The two no passive-interface commands allow neighbor formation on the uplinks to CORE-SW1 and CORE-SW2.
network 10.50.0.0 0.0.255.255 area 0 enables OSPF area 0 on interfaces whose addresses fall in 10.50.0.0/16. It matches the uplinks, SVIs, and the router-ID loopback; it does not mean OSPF advertises one /16 network. The SVIs remain passive, so they won’t form neighbors.

Packet Tracer caveats: The repository notes its configurations have not been tested in Packet Tracer. Some Packet Tracer switch models may reject passive-interface default or may not support OSPF or routed ports. If the default-passive command is rejected, omit it and explicitly configure passive-interface for VLANs 10, 20, 70, 80, 90, 100, 121, and 201 (and Loopback0 if you want to ensure it is passive), while leaving the two uplinks non-passive. Also ensure ip routing is enabled and both routed uplinks are up; an SVI’s OSPF route is only present when the SVI is operational.
**Decision:** Accepted (pending test in Packet Tracer)

**My technical reason:** I checked the configuration against my addressing plan.
The router ID 10.50.5.11 is DSW-A's loopback. The wildcard 0.0.255.255 matches
every interface in 10.50.0.0/16, which includes both routed uplinks (10.50.4.6/30
and 10.50.4.18/30), all eight VLAN SVIs, and the loopback. OSPF advertises the
actual subnet of each interface, not one /16. With passive-interface default,
only Gi1/0/1 and Gi1/0/2 (the uplinks to CORE-SW1 and CORE-SW2) send hellos, so
DSW-A should form exactly two neighbors and the user VLANs stay passive.
Copilot referenced my committed configuration, so this confirmed an existing
design rather than independently producing one. I chose one broad network
statement over per-subnet statements because all campus addresses are in
10.50.0.0/16. The drawback is that it would enable OSPF on any future 10.50.x.x
interface, which the passive default limits. I will verify with
"show ip ospf neighbor" and update this entry if Packet Tracer rejects any command.

## Interaction 4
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
are correct, but I kept one /16 statement because all campus addressing is in

## Interaction 5
**My prompt:** Is this Cisco ACL correct for blocking the 10.50.3.96/27 sandbox from internal networks but allowing the Internet? Give 3 bullets max.

ip access-list extended SANDBOX_IN
 permit udp any eq bootpc any eq bootps
 permit udp 10.50.3.96 0.0.0.31 host 10.50.3.130 eq domain
 deny ip 10.50.3.96 0.0.0.31 10.50.0.0 0.0.255.255
 permit ip any any
**Copilot's recommendation:** Mostly correct if applied inbound on the VLAN 90 SVI and all internal networks to block are within 10.50.0.0/16. The DNS permit comes before the deny, so sandbox clients can reach 10.50.3.130 on UDP/53; the final permit allows other traffic, including Internet traffic.
Check the scope: the deny won’t block internal networks outside 10.50.0.0/16. Add denies for those ranges too if they exist. As written, it also allows direct DNS to Internet servers.
The DHCP permit is appropriate for client DHCP requests when this ACL is on the sandbox SVI. Confirm the ACL is actually applied inbound there; otherwise it won’t enforce the intended policy.
**Decision:** Accepted with no config changes
**My technical reason:** Copilot's answer is accurate, but it found nothing that needs fixing.
