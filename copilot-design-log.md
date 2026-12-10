# Copilot Design Log

GitHub Copilot was used as a review aid for the subnet math, ACL, DHCP, and NAT work in this project. Each entry shows my prompt, a summary of Copilot's answer, my decision (accepted, modified, or rejected), and my technical reason. I checked every answer against my final addressing plan (`ip-addressing.md`) and the tested configuration (`configs/`, `verification.md`) before deciding.

| # | Topic | Decision |
|---|---|---|
| 1 | Subnet math for 10.50.2.192/27 | Accepted |
| 2 | Wildcard mask for 10.50.3.96/27 | Accepted |
| 3 | DHCP exclusions | Accepted |
| 4 | Static NAT versus PAT | Accepted, with an addition |
| 5 | ACL entry order | Principle accepted, example modified |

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



