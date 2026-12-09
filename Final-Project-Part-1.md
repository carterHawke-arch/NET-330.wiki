## Subnet/VLAN Table
| Site | VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|
| Main | 10 | Clinic | 172.16.0.0/22 | 255.255.252.0 | 172.16.0.1 (Central-DSW) |
| Main | 20 | Guest | 172.16.4.0/22 | 255.255.252.0 | 172.16.4.1 (Central-DSW) |
| Main | 30 | BldgControl | 172.16.8.0/23 | 255.255.254.0 | 172.16.8.1 (Central-DSW) |
| Main | 40 | Backbone | 172.16.10.0/24 | 255.255.255.0 | n/a (router links) |
| Main | 50 | Psych | 172.16.11.0/24 | 255.255.255.0 | 172.16.11.1 (East-DSW) |
| Main | 60 | Counseling | 172.16.12.0/24 | 255.255.255.0 | 172.16.12.1 (West-DSW) |
| Main | 70 | Production | 172.16.13.0/24 | 255.255.255.0 | 172.16.13.1 (Central-DSW) |
| Main | 80 | Development | 172.16.14.0/24 | 255.255.255.0 | 172.16.14.1 (Central-DSW) |
| Main | 90 | HealthRecords | 172.16.15.0/24 | 255.255.255.0 | 172.16.15.1 (Central-DSW) |
| South | 110 | S-Clinic | 172.16.20.0/24 | 255.255.255.0 | 172.16.20.1 (South-MLS) |
| South | 120 | S-Guest | 172.16.21.0/24 | 255.255.255.0 | 172.16.21.1 (South-MLS) |
| South | 130 | S-BldgControl | 172.16.22.0/24 | 255.255.255.0 | 172.16.22.1 (South-MLS) |
| North | 210 | N-Clinic | 172.16.30.0/24 | 255.255.255.0 | 172.16.30.1 (North-MLS) |
| North | 220 | N-Guest | 172.16.31.0/24 | 255.255.255.0 | 172.16.31.1 (North-MLS) |
| North | 230 | N-BldgControl | 172.16.32.0/24 | 255.255.255.0 | 172.16.32.1 (North-MLS) |

#### Backbone VLAN 40: Central-DSW 172.16.10.1, East-DSW 172.16.10.2, West-DSW 172.16.10.3, Main Border 172.16.10.254
#### Public links: Main Border 152.16.10.1, South-MLS 212.232.16.1, North-MLS 89.25.202.1 (ISP is .254 on each)

## Workstations
| Device | IP | Mask | Gateway |
|---|---|---|---|
| Counseling-West | 172.16.12.10 | 255.255.255.0 | 172.16.12.1 |
| Clinic West | 172.16.0.11 | 255.255.252.0 | 172.16.0.1 |
| Clinic Central | 172.16.0.10 | 255.255.252.0 | 172.16.0.1 |
| Production Data Center | 172.16.13.10 | 255.255.255.0 | 172.16.13.1 |
| Psych East | 172.16.11.10 | 255.255.255.0 | 172.16.11.1 |

## What's Working

## OSPF Neighbors (with MD5 Authentication)
#### Central-DSW sees East-DSW, West-DSW, and Main Border as OSPF neighbors in FULL state. All backbone links use MD5 authentication.

<img width="533" height="96" alt="image" src="https://github.com/user-attachments/assets/a83f71e3-5d9c-4d27-bad5-89b5de20bd45" />

## Routing Tables
#### Each distribution switch learns the other buildings' VLANs through OSPF (marked with O).

<img width="570" height="288" alt="image" src="https://github.com/user-attachments/assets/6e7c1327-0c50-4a4d-b070-1e83d16b897b" />

<img width="564" height="289" alt="image" src="https://github.com/user-attachments/assets/225f656b-e052-4bc1-9067-129e25b0e199" />

<img width="567" height="292" alt="image" src="https://github.com/user-attachments/assets/249e00af-7273-4fcc-9dba-182ffa42c472" />

## Pings Between VLANs
#### Psych East can reach Counseling-West, Production Data Center, and Clinic Central.

<img width="438" height="569" alt="image" src="https://github.com/user-attachments/assets/76a49f63-cba4-4cba-b1e6-548fc11c3b82" />

#### Clinic West can reach Psych East, so the trunked Clinic VLAN routes across buildings.

<img width="437" height="318" alt="image" src="https://github.com/user-attachments/assets/2b8cf463-c353-4c2a-bae2-92cc387d164b" />


## What's Not Working / Not Done Yet
#### North-MLS and South-MLS are built with VLANs, gateways, and default routes to the ISP, but they aren't running OSPF or connected to Main yet