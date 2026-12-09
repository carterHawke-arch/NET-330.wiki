## Overview
#### Part 2 adds DHCP for Main, North, and South, routing through the ISP, Static NAT for a public web server, and PAT so every internal workstation can reach the Internet.

## New Devices
| Device | Location | VLAN | IP |
|---|---|---|---|
| DHCP-DC | DC-Edge Fa0/3 | 70 Production | 172.16.13.5 |
| WEB-DC | DC-Edge Fa0/4 | 70 Production | 172.16.13.20 |
| DHCP-North | North-Edge Fa0/2 | 210 N-Clinic | 172.16.30.5 |
| DHCP-South | South-Edge Fa0/2 | 110 S-Clinic | 172.16.20.5 |
| North-Clinic / North-Guest | North-Edge Fa0/3, Fa0/6 | 210 / 220 | DHCP |
| South-Clinic / South-Guest | South-Edge Fa0/3, Fa0/6 | 110 / 120 | DHCP |

## DHCP

## Main DHCP Pools (DHCP-SRV)
#### One server handles every Main VLAN. The default serverPool covers the Backbone VLAN, and there's a pool for each other VLAN. Each pool starts at .100 so it never collides with the static IPs.
| Pool | Gateway | Start IP | Mask |
|---|---|---|---|
| serverPool (Backbone) | 172.16.10.1 | 172.16.10.100 | 255.255.255.0 |
| Clinic | 172.16.0.1 | 172.16.0.100 | 255.255.252.0 |
| Guest | 172.16.4.1 | 172.16.4.100 | 255.255.252.0 |
| BldgControl | 172.16.8.1 | 172.16.8.100 | 255.255.254.0 |
| Production | 172.16.13.1 | 172.16.13.100 | 255.255.255.0 |
| Development | 172.16.14.1 | 172.16.14.100 | 255.255.255.0 |
| HealthRecords | 172.16.15.1 | 172.16.15.100 | 255.255.255.0 |
| Psych | 172.16.11.1 | 172.16.11.100 | 255.255.255.0 |
| Counseling | 172.16.12.1 | 172.16.12.100 | 255.255.255.0 |

<img width="719" height="333" alt="image" src="https://github.com/user-attachments/assets/9b8f5bb0-9bbc-4ce6-9c06-70e15fa15553" />

## North & South DHCP Pools
#### Each site's server lives on its Clinic VLAN. The default serverPool covers Clinic, and a second pool covers Guest.
| Server | Pool | Gateway | Start IP |
|---|---|---|---|
| DHCP-North | serverPool (N-Clinic) | 172.16.30.1 | 172.16.30.100 |
| DHCP-North | North-Guest | 172.16.31.1 | 172.16.31.100 |
| DHCP-South | serverPool (S-Clinic) | 172.16.20.1 | 172.16.20.100 |
| DHCP-South | South-Guest | 172.16.21.1 | 172.16.21.100 |

<img width="661" height="213" alt="image" src="https://github.com/user-attachments/assets/6726e2bc-e53a-4767-b54f-86c241419df3" />

<img width="660" height="213" alt="image" src="https://github.com/user-attachments/assets/1ec7520f-ae13-4a46-973f-7b4f95b92a01" />

## Helper Addresses
#### DHCP requests are broadcasts and don't cross VLANs on their own. The helper address on each VLAN interface forwards them to the DHCP server.
```
interface vlan 10
ip helper-address 172.16.13.5
```
#### Central-DSW: VLANs 10, 20, 30, 80, 90 → 172.16.13.5
#### East-DSW: VLAN 50 → 172.16.13.5
#### West-DSW: VLAN 60 → 172.16.13.5
#### North-MLS: VLAN 220 → 172.16.30.5
#### South-MLS: VLAN 120 → 172.16.20.5

## DHCP Results
#### Every workstation except Production Data Center gets an IP from the correct pool.

<img width="547" height="278" alt="image" src="https://github.com/user-attachments/assets/115b91d1-3b9a-4092-964f-7af26c573908" />

<img width="548" height="276" alt="image" src="https://github.com/user-attachments/assets/3ad829f9-1521-4711-8a7f-036285305325" />

<img width="549" height="279" alt="image" src="https://github.com/user-attachments/assets/70a24159-2956-46c7-ab8d-e7e373a35cad" />

## Routing Through the ISP
#### Each border has a default route pointing to the ISP's address on their shared public network.
| Border | Public IP | Default Route |
|---|---|---|
| Main-Border | 152.16.10.1 | 0.0.0.0 0.0.0.0 152.16.10.254 |
| North-MLS | 89.25.202.1 | 0.0.0.0 0.0.0.0 89.25.202.254 |
| South-MLS | 212.232.16.1 | 0.0.0.0 0.0.0.0 212.232.16.254 |
#### Main-Border also shares its default route into OSPF with `default-information originate`, so every Main router knows the way out.

<img width="489" height="88" alt="image" src="https://github.com/user-attachments/assets/a0cff05f-e349-4491-a2d2-acdee8b77231" />

## Static NAT
#### Web-SRV has a private IP, so outside users reach it through a permanent public mapping on Main-Border.
```
ip nat inside source static 172.16.13.20 152.16.10.20
```

## PAT

## Main-Border
#### All internal networks (172.16.0.0/16) share the border's public IP. Gig0/0 is inside, Gig0/1 is outside.
```
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

## North-MLS & South-MLS
#### Multilayer switches can't use physical ports for NAT, so the public IP moved to the VLAN 1 interface (outside), and the Clinic/Guest/BldgControl VLAN interfaces are inside. Packet Tracer's 3560 doesn't support the interface overload form, so a one-address pool with the switch's own public IP is used instead.
```
interface vlan 1
ip address 89.25.202.1 255.255.255.0
ip nat outside
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool NORTH 89.25.202.1 89.25.202.1 netmask 255.255.255.0
ip nat inside source list 1 pool NORTH overload
```
#### South uses the same setup with 212.232.16.1 and pool SOUTH.

## NAT Results
#### Main-Border's NAT table shows PAT translations (private IPs going out as 152.16.10.1 with different ports) plus the static Web-SRV mapping.

<img width="542" height="95" alt="image" src="https://github.com/user-attachments/assets/57d660d3-3d2b-45ea-a7b2-da3a461a2ab8" />

#### North-Guest loads the Web-SRV page at 152.16.10.20 across the ISP. This proves DHCP, PAT, ISP routing, and Static NAT all work together.

<img width="569" height="255" alt="image" src="https://github.com/user-attachments/assets/c6e55d02-71ca-4e1c-92f0-835feffbf1f8" />