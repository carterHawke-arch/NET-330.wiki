# Lab 4-1: Small Enterprise Class Lab
NET-330

## Deliverable:
<img width="687" height="630" alt="image" src="https://github.com/user-attachments/assets/4396c03b-31b9-415f-8ebb-e5d1b091acd0" />

## 1. IP Addressing Plan

| Site | VLAN Name | VLAN # | Network | Gateway (SVI on MLS) |
|---|---|---|---|---|
| West | Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West | Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central | Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central | Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East | Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East | Admin | 310 | 192.168.31.0/24 | 192.168.31.1 |


## 2. west-mls Configuration

```
enable
configure terminal
hostname west-mls

ip routing

vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit

interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
exit

# Trunk to northwest-sw
interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

# Trunk to southwest-sw
interface fastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

# link to central-mls
interface gigabitEthernet0/1
 no switchport
 ip address 192.168.50.1 255.255.255.252
 no shutdown
exit

! link to east-mls
interface gigabitEthernet0/2
 no switchport
 ip address 192.168.50.9 255.255.255.252
 no shutdown
exit

router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.11.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.3 area 0
 network 192.168.50.8 0.0.0.3 area 0
exit

end
copy running-config startup-config
```

---

## 3. central-mls Configuration

```
enable
configure terminal
hostname central-mls

ip routing

vlan 200
 name Central-Clinic
vlan 210
 name Central-Admin
exit

interface vlan 200
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit

interface vlan 210
 ip address 192.168.21.1 255.255.255.0
 no shutdown
exit

# Trunk to northcentral-sw
interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

# Trunk to southcentral-sw
interface fastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

# link to west-mls
interface gigabitEthernet0/1
 no switchport
 ip address 192.168.50.2 255.255.255.252
 no shutdown
exit

# link to east-mls
interface gigabitEthernet0/2
 no switchport
 ip address 192.168.50.5 255.255.255.252
 no shutdown
exit

router ospf 1
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.21.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.3 area 0
 network 192.168.50.4 0.0.0.3 area 0
exit

end
copy running-config startup-config
```

---

## 4. east-mls Configuration

```
enable
configure terminal
hostname east-mls

ip routing

vlan 300
 name East-Clinic
vlan 310
 name East-Admin
exit

interface vlan 300
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit

interface vlan 310
 ip address 192.168.31.1 255.255.255.0
 no shutdown
exit

# Trunk to northeast-sw
interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

# Trunk to southeast-sw
interface fastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

# link to central-mls
interface gigabitEthernet0/1
 no switchport
 ip address 192.168.50.6 255.255.255.252
 no shutdown
exit

! link to west-mls
interface gigabitEthernet0/2
 no switchport
 ip address 192.168.50.10 255.255.255.252
 no shutdown
exit

router ospf 1
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.31.0 0.0.0.255 area 0
 network 192.168.50.4 0.0.0.3 area 0
 network 192.168.50.8 0.0.0.3 area 0
exit

end
copy running-config startup-config
```

---

## 5. Edge Switch Configs 

### northwest-sw (trunk + Clinic access port)
```
enable
configure terminal
hostname northwest-sw

vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit

interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface fastEthernet0/2
 switchport mode access
 switchport access vlan 100
 no shutdown
exit

end
copy running-config startup-config
```

### southwest-sw (trunk + Admin access port)
```
enable
configure terminal
hostname southwest-sw

vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit

interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface fastEthernet0/2
 switchport mode access
 switchport access vlan 110
 no shutdown
exit

end
copy running-config startup-config
```

### northcentral-sw
```
enable
configure terminal
hostname northcentral-sw

vlan 200
 name Central-Clinic
vlan 210
 name Central-Admin
exit

interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface fastEthernet0/2
 switchport mode access
 switchport access vlan 200
 no shutdown
exit

end
copy running-config startup-config
```

### southcentral-sw
```
enable
configure terminal
hostname southcentral-sw

vlan 200
 name Central-Clinic
vlan 210
 name Central-Admin
exit

interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface fastEthernet0/2
 switchport mode access
 switchport access vlan 210
 no shutdown
exit

end
copy running-config startup-config
```

### northeast-sw
```
enable
configure terminal
hostname northeast-sw

vlan 300
 name East-Clinic
vlan 310
 name East-Admin
exit

interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface fastEthernet0/2
 switchport mode access
 switchport access vlan 300
 no shutdown
exit

end
copy running-config startup-config
```

### southeast-sw
```
enable
configure terminal
hostname southeast-sw

vlan 300
 name East-Clinic
vlan 310
 name East-Admin
exit

interface fastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface fastEthernet0/2
 switchport mode access
 switchport access vlan 310
 no shutdown
exit

end
copy running-config startup-config
```

---

## 6. PC IP Settings

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| West-Clinic-PC | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| West-Admin-PC | 192.168.11.10 | 255.255.255.0 | 192.168.11.1 |
| Central-Clinic-PC | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Central-Admin-PC | 192.168.21.10 | 255.255.255.0 | 192.168.21.1 |
| East-Clinic-PC | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| East-Admin-PC | 192.168.31.10 | 255.255.255.0 | 192.168.31.1 |


---

## 7. Build Order Checklist

1. Place 3x 3560-24PS MLS switches, 6x 2960 edge switches, 6x PCs.
2. Connect each MLS to the two edge switches (copper straight-through) each edge switch to the PC.
3. Connect the three MLS switches to each other
4. cli in each MLS, write its full config block above.
5. cli in each edge switch, write its config block above.
6. Set static IPs on each PC.
7. On every switch: `copy run start` to save — configs are lost on reboot otherwise.
8. Test: from west-clinic-pc's command prompt, `ping 192.168.31.10` (east-admin-pc).

---

## 8. Common Troubleshooting

- **Trunk won't come up / VLANs not passing**: encapsulation must be set with `switchport trunk encapsulation dot1q` before `switchport mode trunk` on switches that support multiple encapsulation types (like the 3560-24PS). 2960/2950 edge switches are dot1q-only and skip this line entirely — the command doesn't exist on them.
- **PC can't reach its gateway**: check `show vlan brief` on the edge switch.. the access port must show the right VLAN and the port must not be `shutdown`.
- **Gi0/1 / Gi0/2 show "unassigned" for IP**: missing `no switchport` before `ip address` on that interface
- **Ping fails between sites but works within a site**: confirm `show ip ospf neighbor` shows `FULL` (not `2WAY` or empty) on every MLS, then confirm 
- **Config disappears after closing Packet Tracer**: forgot `copy run start` on device.
