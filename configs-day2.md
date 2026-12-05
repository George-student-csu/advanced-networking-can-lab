# Day 2 Device Configurations

Generated from the same addressing model as `ip-addressing.md`, and cross-checked by script (no duplicate IPs, every gateway inside its subnet). **They have not been run in Packet Tracer.** Paste one device at a time into its CLI tab, then run the verification commands in `day2-build-guide.md`. If Packet Tracer rejects a command, that is expected material for your `copilot-design-log.md`: note what failed and how you fixed it.

How to use: click a device, open the **CLI** tab, press Enter, paste the block, then wait for the prompt. Blocks start with `enable` and `configure terminal` and end with `write memory`. No passwords are included; do not add real ones to files in this repository.

Packet Tracer notes: (1) if a switch refuses a trunk because of encapsulation, add `switchport trunk encapsulation dot1q` before `switchport mode trunk`; (2) if `passive-interface default` is rejected, use `passive-interface vlan N` for each SVI instead.

## CORE-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname CORE-SW1
ip routing
interface loopback0
 description ROUTER_ID
 ip address 10.50.5.1 255.255.255.255
interface GigabitEthernet1/0/1
 description ROUTED_TO_CORE-SW2
 no switchport
 ip address 10.50.4.1 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/2
 description ROUTED_TO_DSW-A
 no switchport
 ip address 10.50.4.5 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/3
 description ROUTED_TO_DSW-B
 no switchport
 ip address 10.50.4.9 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/4
 description ROUTED_TO_DSW-C
 no switchport
 ip address 10.50.4.13 255.255.255.252
 no shutdown
! Gi1/0/5 is reserved for the CAMPUS-FW1 inside link (Day 3)
router ospf 1
 router-id 10.50.5.1
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
 no passive-interface GigabitEthernet1/0/3
 no passive-interface GigabitEthernet1/0/4
 network 10.50.0.0 0.0.255.255 area 0
end
write memory
```

## CORE-SW2

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname CORE-SW2
ip routing
interface loopback0
 description ROUTER_ID
 ip address 10.50.5.2 255.255.255.255
interface GigabitEthernet1/0/1
 description ROUTED_TO_CORE-SW1
 no switchport
 ip address 10.50.4.2 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/2
 description ROUTED_TO_DSW-A
 no switchport
 ip address 10.50.4.17 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/3
 description ROUTED_TO_DSW-B
 no switchport
 ip address 10.50.4.21 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/4
 description ROUTED_TO_DSW-C
 no switchport
 ip address 10.50.4.25 255.255.255.252
 no shutdown
router ospf 1
 router-id 10.50.5.2
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
 no passive-interface GigabitEthernet1/0/3
 no passive-interface GigabitEthernet1/0/4
 network 10.50.0.0 0.0.255.255 area 0
end
write memory
```

## DSW-A

```
enable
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
```

## DSW-B

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname DSW-B
ip routing
vlan 30
 name ENGINEERING
vlan 40
 name MATH_SCIENCE
vlan 122
 name WLAN_B
vlan 202
 name MGMT_B
vlan 999
 name NATIVE_UNUSED
interface loopback0
 description ROUTER_ID
 ip address 10.50.5.12 255.255.255.255
interface GigabitEthernet1/0/1
 description ROUTED_TO_CORE-SW1
 no switchport
 ip address 10.50.4.10 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/2
 description ROUTED_TO_CORE-SW2
 no switchport
 ip address 10.50.4.22 255.255.255.252
 no shutdown
interface vlan 30
 description ENGINEERING_GW
 ip address 10.50.2.129 255.255.255.192
 no shutdown
interface vlan 40
 description MATH_SCIENCE_GW
 ip address 10.50.2.225 255.255.255.224
 no shutdown
interface vlan 122
 description WLAN_B_GW
 ip address 10.50.1.129 255.255.255.128
 no shutdown
interface vlan 202
 description MGMT_B_GW
 ip address 10.50.3.225 255.255.255.240
 no shutdown
interface GigabitEthernet1/0/3
 description TRUNK_TO_BLDGB-F1-SW1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,202
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/4
 description TRUNK_TO_BLDGB-F1-SW2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 40,122,202
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/5
 description TRUNK_TO_BLDGB-F2-SW1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,122,202
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/6
 description TRUNK_TO_BLDGB-F2-SW2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 40,202
 switchport nonegotiate
 no shutdown
ip dhcp excluded-address 10.50.2.129 10.50.2.137
ip dhcp excluded-address 10.50.2.225 10.50.2.233
ip dhcp excluded-address 10.50.1.129 10.50.1.133
ip dhcp pool ENGINEERING
 network 10.50.2.128 255.255.255.192
 default-router 10.50.2.129
 dns-server 10.50.3.130
ip dhcp pool MATH_SCIENCE
 network 10.50.2.224 255.255.255.224
 default-router 10.50.2.225
 dns-server 10.50.3.130
ip dhcp pool WLAN_B
 network 10.50.1.128 255.255.255.128
 default-router 10.50.1.129
 dns-server 10.50.3.130
router ospf 1
 router-id 10.50.5.12
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
 network 10.50.0.0 0.0.255.255 area 0
end
write memory
```

## DSW-C

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname DSW-C
ip routing
vlan 50
 name HUMANITIES
vlan 60
 name ARTS_COMM
vlan 123
 name WLAN_C
vlan 203
 name MGMT_C
vlan 999
 name NATIVE_UNUSED
interface loopback0
 description ROUTER_ID
 ip address 10.50.5.13 255.255.255.255
interface GigabitEthernet1/0/1
 description ROUTED_TO_CORE-SW1
 no switchport
 ip address 10.50.4.14 255.255.255.252
 no shutdown
interface GigabitEthernet1/0/2
 description ROUTED_TO_CORE-SW2
 no switchport
 ip address 10.50.4.26 255.255.255.252
 no shutdown
interface vlan 50
 description HUMANITIES_GW
 ip address 10.50.3.1 255.255.255.224
 no shutdown
interface vlan 60
 description ARTS_COMM_GW
 ip address 10.50.3.33 255.255.255.224
 no shutdown
interface vlan 123
 description WLAN_C_GW
 ip address 10.50.2.1 255.255.255.128
 no shutdown
interface vlan 203
 description MGMT_C_GW
 ip address 10.50.3.241 255.255.255.240
 no shutdown
interface GigabitEthernet1/0/3
 description TRUNK_TO_BLDGC-F1-SW1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 50,60,123,203
 switchport nonegotiate
 no shutdown
interface GigabitEthernet1/0/4
 description TRUNK_TO_BLDGC-F2-SW1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 50,60,123,203
 switchport nonegotiate
 no shutdown
ip dhcp excluded-address 10.50.3.1 10.50.3.8
ip dhcp excluded-address 10.50.3.33 10.50.3.39
ip dhcp excluded-address 10.50.2.1 10.50.2.5
ip dhcp pool HUMANITIES
 network 10.50.3.0 255.255.255.224
 default-router 10.50.3.1
 dns-server 10.50.3.130
ip dhcp pool ARTS_COMM
 network 10.50.3.32 255.255.255.224
 default-router 10.50.3.33
 dns-server 10.50.3.130
ip dhcp pool WLAN_C
 network 10.50.2.0 255.255.255.128
 default-router 10.50.2.1
 dns-server 10.50.3.130
router ospf 1
 router-id 10.50.5.13
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
 network 10.50.0.0 0.0.255.255 area 0
end
write memory
```

## BLDGA-F1-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGA-F1-SW1
vlan 10
 name COMPSCI
vlan 121
 name WLAN_A
vlan 201
 name MGMT_A
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 20
 description LAB_A_PCS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface fa0/23
 description AP-A-F1-01
 switchport mode access
 switchport access vlan 121
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-A
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,121,201
 switchport nonegotiate
 no shutdown
interface vlan 201
 description MGMT
 ip address 10.50.3.162 255.255.255.224
 no shutdown
ip default-gateway 10.50.3.161
end
write memory
```

## BLDGA-F1-SW2

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGA-F1-SW2
vlan 10
 name COMPSCI
vlan 20
 name BUSINESS
vlan 121
 name WLAN_A
vlan 201
 name MGMT_A
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 10
 description LAB_B_PCS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fa0/11 - 15
 description CS_LECTURE_PCS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fa0/16 - 20
 description BUS_LECTURE_PCS
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface fa0/23
 description AP-OUTDOOR-01
 switchport mode access
 switchport access vlan 121
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-A
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,121,201
 switchport nonegotiate
 no shutdown
interface vlan 201
 description MGMT
 ip address 10.50.3.163 255.255.255.224
 no shutdown
ip default-gateway 10.50.3.161
end
write memory
```

## BLDGA-F2-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGA-F2-SW1
vlan 10
 name COMPSCI
vlan 20
 name BUSINESS
vlan 121
 name WLAN_A
vlan 201
 name MGMT_A
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 10
 description CS_OFFICES
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fa0/11 - 20
 description BUS_OFFICES
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface fa0/23
 description AP-A-F2-01
 switchport mode access
 switchport access vlan 121
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-A
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,121,201
 switchport nonegotiate
 no shutdown
interface vlan 201
 description MGMT
 ip address 10.50.3.164 255.255.255.224
 no shutdown
ip default-gateway 10.50.3.161
end
write memory
```

## BLDGA-F2-SW2

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGA-F2-SW2
vlan 70
 name ADMIN
vlan 80
 name IT_STAFF
vlan 90
 name IT_SANDBOX
vlan 201
 name MGMT_A
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 10
 description ADMIN_OFFICES
 switchport mode access
 switchport access vlan 70
 spanning-tree portfast
interface range fa0/11 - 16
 description IT_OFFICES
 switchport mode access
 switchport access vlan 80
 spanning-tree portfast
interface range fa0/17 - 19
 description IT_SANDBOX_PCS
 switchport mode access
 switchport access vlan 90
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-A
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 70,80,90,201
 switchport nonegotiate
 no shutdown
interface vlan 201
 description MGMT
 ip address 10.50.3.165 255.255.255.224
 no shutdown
ip default-gateway 10.50.3.161
end
write memory
```

## SRV-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname SRV-SW1
vlan 100
 name SERVERS
vlan 201
 name MGMT_A
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 12
 description SERVER_ROOM_DEVICES
 switchport mode access
 switchport access vlan 100
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-A
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 100,201
 switchport nonegotiate
 no shutdown
interface vlan 201
 description MGMT
 ip address 10.50.3.166 255.255.255.224
 no shutdown
ip default-gateway 10.50.3.161
end
write memory
```

## BLDGB-F1-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGB-F1-SW1
vlan 30
 name ENGINEERING
vlan 202
 name MGMT_B
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 20
 description LAB_C_AND_ENG_LECTURE
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-B
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,202
 switchport nonegotiate
 no shutdown
interface vlan 202
 description MGMT
 ip address 10.50.3.226 255.255.255.240
 no shutdown
ip default-gateway 10.50.3.225
end
write memory
```

## BLDGB-F1-SW2

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGB-F1-SW2
vlan 40
 name MATH_SCIENCE
vlan 122
 name WLAN_B
vlan 202
 name MGMT_B
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 4
 description MS_LECTURE_PCS
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
interface fa0/23
 description AP-B-F1-01
 switchport mode access
 switchport access vlan 122
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-B
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 40,122,202
 switchport nonegotiate
 no shutdown
interface vlan 202
 description MGMT
 ip address 10.50.3.227 255.255.255.240
 no shutdown
ip default-gateway 10.50.3.225
end
write memory
```

## BLDGB-F2-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGB-F2-SW1
vlan 30
 name ENGINEERING
vlan 122
 name WLAN_B
vlan 202
 name MGMT_B
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 14
 description ENG_OFFICES
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface fa0/23
 description AP-B-F2-01
 switchport mode access
 switchport access vlan 122
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-B
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,122,202
 switchport nonegotiate
 no shutdown
interface vlan 202
 description MGMT
 ip address 10.50.3.228 255.255.255.240
 no shutdown
ip default-gateway 10.50.3.225
end
write memory
```

## BLDGB-F2-SW2

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGB-F2-SW2
vlan 40
 name MATH_SCIENCE
vlan 202
 name MGMT_B
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 14
 description MS_OFFICES
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-B
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 40,202
 switchport nonegotiate
 no shutdown
interface vlan 202
 description MGMT
 ip address 10.50.3.229 255.255.255.240
 no shutdown
ip default-gateway 10.50.3.225
end
write memory
```

## BLDGC-F1-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGC-F1-SW1
vlan 50
 name HUMANITIES
vlan 60
 name ARTS_COMM
vlan 123
 name WLAN_C
vlan 203
 name MGMT_C
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 4
 description HUM_LECTURE_PCS
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
interface range fa0/5 - 8
 description ARTS_LECTURE_PCS
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
interface fa0/23
 description AP-C-F1-01
 switchport mode access
 switchport access vlan 123
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-C
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 50,60,123,203
 switchport nonegotiate
 no shutdown
interface vlan 203
 description MGMT
 ip address 10.50.3.242 255.255.255.240
 no shutdown
ip default-gateway 10.50.3.241
end
write memory
```

## BLDGC-F2-SW1

```
enable
configure terminal
no ip domain-lookup
spanning-tree mode rapid-pvst
hostname BLDGC-F2-SW1
vlan 50
 name HUMANITIES
vlan 60
 name ARTS_COMM
vlan 123
 name WLAN_C
vlan 203
 name MGMT_C
vlan 999
 name NATIVE_UNUSED
interface range fa0/1 - 12
 description HUM_OFFICES
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
interface range fa0/13 - 22
 description ARTS_OFFICES
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
interface fa0/23
 description AP-C-F2-01
 switchport mode access
 switchport access vlan 123
 spanning-tree portfast
interface gigabitEthernet0/1
 description TRUNK_TO_DSW-C
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 50,60,123,203
 switchport nonegotiate
 no shutdown
interface vlan 203
 description MGMT
 ip address 10.50.3.243 255.255.255.240
 no shutdown
ip default-gateway 10.50.3.241
end
write memory
```
