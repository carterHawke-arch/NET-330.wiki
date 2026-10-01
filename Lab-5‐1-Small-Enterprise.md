# Small Enterprise 

#### Subnet Design
| VLAN | Name | Network Address | Subnet Mask | Host Range | Default Gateway | DHCP Pool Range |
|------|------|-----------------|-------------|------------|-----------------|-----------------|
| 1 | Default | 10.20.1.0/24 | 255.255.255.0 | 10.20.1.1 – 10.20.1.254 | 10.20.1.1 | DHCP: 10.20.1.10, DNS: 10.20.1.11) |
| 10 | Clinic | 10.20.10.0/23 | 255.255.254.0 | 10.20.10.1 – 10.20.11.254 | 10.20.10.1 | 10.20.10.11 – 10.20.11.254 |
| 20 | Visitor | 10.20.20.0/23 | 255.255.254.0 | 10.20.20.1 – 10.20.21.254 | 10.20.20.1 | 10.20.20.11 – 10.20.21.254 |
| 30 | Office | 10.20.30.0/23 | 255.255.254.0 | 10.20.30.1 – 10.20.31.254 | 10.20.30.1 | 10.20.30.11 – 10.20.31.254 |
| 40 | Counseling | 10.20.40.0/24 | 255.255.255.0 | 10.20.40.1 – 10.20.40.254 | 10.20.40.1 | 10.20.40.11 – 10.20.40.254 |

### Devices

| Layer | Hostname | Model |
|---|---|---|
| Border / Distribution | `hospital` | 3650-24PS multilayer switch |
| Core | `north`, `south`, `datacenter` | 2960-24TT |
| Core (servers) | `dhcp`, `dns` | Server-PT |
| Edge | `north-e`, `south-e`, `counseling` | 2960-24TT |

> The 3650 ships without a power supply in Packet Tracer. Open **Physical** and drag an **AC-POWER-SUPPLY** into the empty bay before using it.

### Cabling

| From | Port | To | Port |
|---|---|---|---|
| `hospital` | Gi1/0/1 | `north` | Gi0/1 |
| `hospital` | Gi1/0/2 | `south` | Gi0/1 |
| `hospital` | Gi1/0/3 | `datacenter` | Gi0/1 |
| `north` | Gi0/2 | `north-e` | Gi0/1 |
| `south` | Gi0/2 | `south-e` | Gi0/1 |
| `south` | Fa0/24 | `counseling` | Gi0/1 |
| `datacenter` | Fa0/1 | `dhcp` | Fa0 |
| `datacenter` | Fa0/2 | `dns` | Fa0 |

Hold Ctrl while clicking a cable type to keep it selected for multiple connections. 

---

## Configuration

### 1. Border Router (`hospital`)

```
enable
conf terminal
hostname hospital
ip routing

vlan 10
 name clinic
vlan 20
 name visitor
vlan 30
 name office
vlan 40
 name counseling
exit

interface vlan 1
 ip address 10.20.1.1 255.255.255.0
 no shutdown
interface vlan 10
 ip address 10.20.10.1 255.255.254.0
 ip helper-address 10.20.1.10
 no shutdown
interface vlan 20
 ip address 10.20.20.1 255.255.254.0
 ip helper-address 10.20.1.10
 no shutdown
interface vlan 30
 ip address 10.20.30.1 255.255.254.0
 ip helper-address 10.20.1.10
 no shutdown
interface vlan 40
 ip address 10.20.40.1 255.255.255.0
 ip helper-address 10.20.1.10
 no shutdown

interface gi1/0/1
 switchport mode trunk
interface gi1/0/2
 switchport mode trunk
interface gi1/0/3
 switchport mode access
 switchport access vlan 1
end
wr
```

Notes
- `ip routing` enables routing between vlans on the multilayer switch.
- VLAN 1 is shut down by default on the router, so `no shutdown` is required.

### 2. Core Switches (`north`, `south`)

`north`:

```
enable
conf terminal
hostname north
vlan 10
 name clinic
vlan 20
 name visitor
vlan 30
 name office
vlan 40
 name counseling
exit
interface range gi0/1 - 2
 switchport mode trunk
end
wr
```

`south` uses the same config with `hostname south`, plus an extra trunk to `counseling`:

```
interface fa0/24
 switchport mode trunk
```

### 3. Edge Switches (`north-e`, `south-e`)

| Ports | VLAN |
|---|---|
| Fa0/1 – 6 | 10 (clinic) |
| Fa0/7 – 10 | 20 (visitor) |
| Fa0/11 – 16 | 30 (office) |
| Gi0/1 | Trunk to core |

```
enable
conf terminal
hostname north-e
vlan 10
 name clinic
vlan 20
 name visitor
vlan 30
 name office
exit
interface range fa0/1 - 6
 switchport mode access
 switchport access vlan 10
interface range fa0/7 - 10
 switchport mode access
 switchport access vlan 20
interface range fa0/11 - 16
 switchport mode access
 switchport access vlan 30
interface gi0/1
 switchport mode trunk
end
wr
```

Repeat on `south-e` with `hostname south-e`.

### 4. Counseling Edge Switch (`counseling`)

```
enable
conf terminal
hostname counseling
vlan 40
 name counseling
exit
interface range fa0/1 - 6
 switchport mode access
 switchport access vlan 40
interface gi0/1
 switchport mode trunk
end
wr
```

### 5. Data Center Core (`datacenter`)

Only VLAN 1, so no VLANs or trunks are needed.

```
enable
conf terminal
hostname datacenter
end
wr
```

### 6. DHCP Server (`dhcp`)

**Desktop > IP Configuration (Static):**

| Setting | Value |
|---|---|
| IP Address | 10.20.1.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.20.1.1 |
| DNS Server | 10.20.1.11 |

**Services > DHCP:** turn the service **On**, then add a pool for each VLAN:

| Pool Name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|---|
| clinic | 10.20.10.1 | 10.20.1.11 | 10.20.10.11 | 255.255.254.0 | 400 |
| visitor | 10.20.20.1 | 10.20.1.11 | 10.20.20.11 | 255.255.254.0 | 400 |
| office | 10.20.30.1 | 10.20.1.11 | 10.20.30.11 | 255.255.254.0 | 400 |
| counseling | 10.20.40.1 | 10.20.1.11 | 10.20.40.11 | 255.255.255.0 | 200 |

> The default `serverPool` cannot be deleted. Leave it or edit it to match VLAN 1.

### 7. Clients

On each PC: **Desktop > IP Configuration > DHCP**. The PC should receive an address from the pool matching its VLAN.

### 8. DNS Server (`dns`)

**Desktop > IP Configuration (Static):**

| Setting | Value |
|---|---|
| IP Address | 10.20.1.11 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.20.1.1 |

**Services > DNS:** turn the service **On** and add A records:

| Name | Type | Address |
|---|---|---|
| `ns.carter.com` | A Record | 10.20.1.11 |
| `dhcp.carter.com` | A Record | 10.20.1.10 |
