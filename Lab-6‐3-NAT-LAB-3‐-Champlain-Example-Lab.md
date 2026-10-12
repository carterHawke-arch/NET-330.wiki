## Champlain Example
#### Combines both NAT types on the CC Border Router. Skiff and Foster PCs share one public IP (PAT) to reach the Burlington Telecom server, and the Pub Web Server gets its own permanent public IP (static NAT) so BT can reach it.

## Subnets
| Network | Name |
|---|---|
| 153.104.18.0/24 | BT Server Net |
| 219.93.144.0/24 | CC-BT Net (public) |
| 192.168.100.0/24 | CC Backbone |
| 192.168.1.0/24 | Skiff |
| 192.168.3.0/24 | Foster |
| 192.168.7.0/24 | IDC |

## Server Config
#### BT Server: 153.104.18.10 /24, gateway 153.104.18.1
#### Pub Web SRV: 192.168.7.10 /24, gateway 192.168.7.1
#### Internal SRV: 192.168.7.11 /24, gateway 192.168.7.1

## Setting NAT Interfaces
#### Fa0/0 faces the campus backbone (inside), Fa0/1 faces BT (outside).
```
interface fastethernet 0/0
ip nat inside
interface fastethernet 0/1
ip nat outside
```

## PAT for Skiff + Foster
#### One public IP in the pool, an access list with both networks, and `overload` so they all share it.
```
ip nat pool CHAMP 219.93.144.100 219.93.144.100 netmask 255.255.255.0
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.3.0 0.0.0.255
ip nat inside source list 1 pool CHAMP overload
```

## Static NAT for Pub Web Server
#### Maps the private server IP to its own public IP so outside users can reach it.
```
ip nat inside source static 192.168.7.10 219.93.144.200
```

## Verify
#### Ping the BT server from Skiff/Foster PCs, then browse to 219.93.144.200 from the BT server. `show ip nat translations` on the Border Router shows both the PAT and static entries.
<img width="634" height="184" alt="image" src="https://github.com/user-attachments/assets/228c77c6-3a31-4bc1-850c-592177712f8b" />
