# 10.9.0.0/16

## 1. Design Addressing

| VLAN | VLAN_NAME   | Hosts Needed | Network         | Netmask         | Router Address |
|------|-------------|--------------|------------------|------------------|-----------------|
| 200  | StuWireless | 1024         | 10.9.0.0/21      | 255.255.248.0    | 10.9.0.1        |
| 210  | FSWireless  | 650          | 10.9.8.0/22      | 255.255.252.0    | 10.9.8.1        |
| 110  | Student     | 450          | 10.9.12.0/23     | 255.255.254.0    | 10.9.12.1       |
| 1    | Management  | 250          | 10.9.14.0/24     | 255.255.255.0    | 10.9.14.1       |
| 100  | FacStaff    | 200          | 10.9.15.0/24     | 255.255.255.0    | 10.9.15.1       |
| 140  | StuLab2     | 65           | 10.9.16.0/25     | 255.255.255.128  | 10.9.16.1       |
| 130  | StuLab1     | 35           | 10.9.16.128/26   | 255.255.255.192  | 10.9.16.129     |
| 1    | server      | 1            | 10.9.16.192/30   | 255.255.255.252  | 10.9.16.193     |

### Cisco Modes

| Command | Goes To | Prompt |
|---|---|---|
| `enable` | Privileged EXEC | `Switch#` |
| `configure terminal` | Global Config | `Switch(config)#` |
| `interface fa0/1` | Interface Config | `Switch(config-if)#` |
| `vlan 100` | VLAN Config | `Switch(config-vlan)#` |
| `exit` | back one level | — |

**How to tell your mode:** check the prompt.
- `>` = User EXEC
- `#` = Privileged EXEC
- `(config)#` = Global Config
- `(config-if)#` = Interface Config
- `(config-vlan)#` = VLAN Config

### Access Port

- Switch(config)# interface fa0/5
- Switch(config-if)# switchport mode access
- Switch(config-if)# switchport access vlan 100


### Trunk Port

- Switch(config)# interface fa0/1
- Switch(config-if)# switchport mode trunk
- Switch(config-if)# switchport trunk allowed vlan 100,110,130,140


### Interface Range

- Switch(config)# interface range fa0/4-12
- Switch(config-if-range)# switchport access vlan 100