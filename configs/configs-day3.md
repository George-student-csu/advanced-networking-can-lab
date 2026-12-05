# Day 3 Configurations: Internet Edge, Firewall, DMZ, and ACLs

Generated from the same addressing model as the earlier files and cross-checked by script (no duplicate IPs; every wildcard mask matches its subnet). **They have not been run in Packet Tracer.** Paste each block into the CLI of the device named in the heading. Blocks marked "add to the Day 2 config" go in after the Day 2 configuration is already working.

Packet Tracer risks to expect and log: (1) the ASA 5506-X port names or some ASA commands may differ, so run `show interface ip brief` and adjust the interface names; (2) the `monitor session` (SPAN) commands may be rejected, so delete those two lines and see the guide's fallback; (3) ACL `log` is deliberately not used. No passwords are included.

## CORE-SW1 (add to the Day 2 config)

```
enable
configure terminal
interface GigabitEthernet1/0/5
 description ROUTED_TO_CAMPUS-FW1_INSIDE
 no switchport
 ip address 10.50.4.29 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 10.50.4.30
router ospf 1
 default-information originate
! IDS/IPS representation: mirror the firewall link to the sensor port
monitor session 1 source interface GigabitEthernet1/0/5 both
monitor session 1 destination interface GigabitEthernet1/0/6
end
write memory
```

## CAMPUS-FW1 (ASA 5506-X)

```
enable
configure terminal
hostname CAMPUS-FW1
interface GigabitEthernet1/1
 nameif inside
 security-level 100
 ip address 10.50.4.30 255.255.255.252
 no shutdown
interface GigabitEthernet1/2
 nameif outside
 security-level 0
 ip address 10.50.4.33 255.255.255.252
 no shutdown
interface GigabitEthernet1/3
 nameif dmz
 security-level 50
 ip address 10.50.3.209 255.255.255.240
 no shutdown
route outside 0.0.0.0 0.0.0.0 10.50.4.34
route inside 10.50.0.0 255.255.0.0 10.50.4.29
! Internet may reach only the web server (already translated by EDGE-RTR1)
access-list OUTSIDE_IN extended permit tcp any host 10.50.3.210 eq www
access-list OUTSIDE_IN extended permit tcp any host 10.50.3.210 eq 443
access-list OUTSIDE_IN extended permit icmp any any echo-reply
access-group OUTSIDE_IN in interface outside
! DMZ may never start connections into the campus
access-list DMZ_IN extended deny ip 10.50.3.208 255.255.255.240 10.50.0.0 255.255.0.0
access-list DMZ_IN extended permit ip 10.50.3.208 255.255.255.240 any
access-group DMZ_IN in interface dmz
policy-map global_policy
 class inspection_default
  inspect icmp
end
write memory
```

## EDGE-RTR1 (2911)

```
enable
configure terminal
hostname EDGE-RTR1
no ip domain-lookup
interface GigabitEthernet0/0
 description INSIDE_TO_CAMPUS-FW1
 ip address 10.50.4.34 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/1
 description OUTSIDE_TO_ISP-RTR
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 10.50.0.0 255.255.0.0 10.50.4.33
access-list 1 permit 10.50.0.0 0.0.255.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
ip nat inside source static 10.50.3.210 203.0.113.8
end
write memory
```

## ISP-RTR (2911)

```
enable
configure terminal
hostname ISP-RTR
no ip domain-lookup
interface GigabitEthernet0/0
 description TO_EDGE-RTR1
 ip address 203.0.113.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 description TO_EXTERNAL_HOST
 ip address 198.51.100.1 255.255.255.0
 no shutdown
! Public address of the web server, reached through EDGE-RTR1
ip route 203.0.113.8 255.255.255.255 203.0.113.2
end
write memory
```

## DMZ-SW1 (2960)

```
enable
configure terminal
hostname DMZ-SW1
no ip domain-lookup
vlan 110
 name DMZ
interface range fa0/1 - 2
 description DMZ_SERVERS
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface gi0/1
 description TO_CAMPUS-FW1_DMZ
 switchport mode access
 switchport access vlan 110
end
write memory
```

## DSW-A (add to the Day 2 config)

```
enable
configure terminal
ip access-list extended SANDBOX_IN
 permit udp any eq bootpc any eq bootps
 permit ip 10.50.3.96 0.0.0.31 10.50.3.96 0.0.0.31
 permit udp 10.50.3.96 0.0.0.31 host 10.50.3.130 eq domain
 deny ip 10.50.3.96 0.0.0.31 10.50.3.64 0.0.0.31
 deny ip 10.50.3.96 0.0.0.31 10.50.3.128 0.0.0.31
 deny ip 10.50.3.96 0.0.0.31 10.50.3.192 0.0.0.15
 deny ip 10.50.3.96 0.0.0.31 10.50.3.160 0.0.0.31
 deny ip 10.50.3.96 0.0.0.31 10.50.3.224 0.0.0.15
 deny ip 10.50.3.96 0.0.0.31 10.50.3.240 0.0.0.15
 deny ip 10.50.3.96 0.0.0.31 10.50.0.0 0.0.255.255
 permit ip any any
interface vlan 90
 ip access-group SANDBOX_IN in
ip access-list extended WLAN_IN
 permit udp any eq bootpc any eq bootps
 deny ip 10.50.0.0 0.0.0.255 10.50.3.64 0.0.0.31
 deny ip 10.50.0.0 0.0.0.255 10.50.3.192 0.0.0.15
 deny ip 10.50.0.0 0.0.0.255 10.50.3.160 0.0.0.31
 deny ip 10.50.0.0 0.0.0.255 10.50.3.224 0.0.0.15
 deny ip 10.50.0.0 0.0.0.255 10.50.3.240 0.0.0.15
 permit ip any any
interface vlan 121
 ip access-group WLAN_IN in
ip access-list extended MGMT_PROTECT
 permit ip 10.50.3.192 0.0.0.15 any
 deny ip any any
interface vlan 201
 ip access-group MGMT_PROTECT out
end
write memory
```

## DSW-B (add to the Day 2 config)

```
enable
configure terminal
ip access-list extended WLAN_IN
 permit udp any eq bootpc any eq bootps
 deny ip 10.50.1.128 0.0.0.127 10.50.3.64 0.0.0.31
 deny ip 10.50.1.128 0.0.0.127 10.50.3.192 0.0.0.15
 deny ip 10.50.1.128 0.0.0.127 10.50.3.160 0.0.0.31
 deny ip 10.50.1.128 0.0.0.127 10.50.3.224 0.0.0.15
 deny ip 10.50.1.128 0.0.0.127 10.50.3.240 0.0.0.15
 permit ip any any
interface vlan 122
 ip access-group WLAN_IN in
ip access-list extended MGMT_PROTECT
 permit ip 10.50.3.192 0.0.0.15 any
 deny ip any any
interface vlan 202
 ip access-group MGMT_PROTECT out
end
write memory
```

## DSW-C (add to the Day 2 config)

```
enable
configure terminal
ip access-list extended WLAN_IN
 permit udp any eq bootpc any eq bootps
 deny ip 10.50.2.0 0.0.0.127 10.50.3.64 0.0.0.31
 deny ip 10.50.2.0 0.0.0.127 10.50.3.192 0.0.0.15
 deny ip 10.50.2.0 0.0.0.127 10.50.3.160 0.0.0.31
 deny ip 10.50.2.0 0.0.0.127 10.50.3.224 0.0.0.15
 deny ip 10.50.2.0 0.0.0.127 10.50.3.240 0.0.0.15
 permit ip any any
interface vlan 123
 ip access-group WLAN_IN in
ip access-list extended MGMT_PROTECT
 permit ip 10.50.3.192 0.0.0.15 any
 deny ip any any
interface vlan 203
 ip access-group MGMT_PROTECT out
end
write memory
```

## Static settings for end devices (set in each device's Desktop > IP Configuration)

| Device | IP address | Mask | Gateway | DNS |
|---|---|---|---|---|
| DNS-SRV1 | 10.50.3.130 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| APP-SRV1 | 10.50.3.131 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| APP-SRV2 | 10.50.3.132 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| FILE-SRV1 | 10.50.3.133 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| BACKUP-SRV1 | 10.50.3.134 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| PRINT-SRV1 | 10.50.3.135 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| NAS1 | 10.50.3.136 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| KMS-ADMIN1 | 10.50.3.137 | 255.255.255.224 | 10.50.3.129 | 10.50.3.130 |
| WEB-DMZ1 | 10.50.3.210 | 255.255.255.240 | 10.50.3.209 | 10.50.3.130 |
| PROXY-DMZ1 | 10.50.3.211 | 255.255.255.240 | 10.50.3.209 | 10.50.3.130 |
| EXT-HOST1 | 198.51.100.10 | 255.255.255.0 | 198.51.100.1 | none |

## DNS records for DNS-SRV1 (Services > DNS, turn the service ON, then Add each record)

| Name | Address |
|---|---|
| dns-srv1.northstar.test | 10.50.3.130 |
| app-srv1.northstar.test | 10.50.3.131 |
| app-srv2.northstar.test | 10.50.3.132 |
| file-srv1.northstar.test | 10.50.3.133 |
| backup-srv1.northstar.test | 10.50.3.134 |
| print-srv1.northstar.test | 10.50.3.135 |
| nas1.northstar.test | 10.50.3.136 |
| kms-admin1.northstar.test | 10.50.3.137 |
| web-dmz1.northstar.test | 10.50.3.210 |
| proxy-dmz1.northstar.test | 10.50.3.211 |

## Wireless settings (Access Point-PT, Config tab > Port 1)

| Setting | Value |
|---|---|
| SSID | NORTHSTAR-CAMPUS (identical on every AP) |
| Authentication | WPA2-PSK (or the strongest option your Packet Tracer offers) |
| Encryption | AES |
| Passphrase | Choose a lab-only passphrase. Use the same one on every AP and client. **Do not write it in this repository.** |
