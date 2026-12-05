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
**My prompt:** 
**Copilot's recommendation:**
**Decision:** Accepted / Modified / Rejected
**My technical reason:** (why, in your own words)

## Interaction 4
**My prompt:** 
**Copilot's recommendation:**
**Decision:** Accepted / Modified / Rejected
**My technical reason:** (why, in your own words)

## Interaction 5
**My prompt:** 
**Copilot's recommendation:**
**Decision:** Accepted / Modified / Rejected
**My technical reason:** (why, in your own words)
