# Lab 8-1: OSPF

#### OSPF is a dynamic routing protocol. Routers find each other, share the networks they're directly connected to, and build their routing tables on their own, so there are no static routes to type manually.

## Addresses
| Network | Address | Mask | Gateway Router |
|---|---|---|---|
| Border-to-Data Center | 10.10.1.0/29 | 255.255.255.248 | Border (.1) |
| East-to-Data Center | 10.10.1.20/30 | 255.255.255.252 | East (.21) |
| Data Center-to-West | 10.10.1.32/30 | 255.255.255.252 | Data Center (.33) |
| East LAN | 10.10.20.0/24 | 255.255.255.0 | East (.1) |
| West LAN | 10.10.40.0/24 | 255.255.255.0 | West (.1) |

## OSPF Config
#### Step 1: `router ospf 1` starts OSPF. The 1 is just a local process number.
#### Step 2: Add a `network` line for every directly connected network on that router.
#### The format is `network <network address> <wildcard mask> area 0`.
#### The wildcard mask is the subnet mask but flipped: /24 = 0.0.0.255, /30 = 0.0.0.3, /29 = 0.0.0.7.

## Border Router
```
hostname carter-border1
interface gigabitEthernet 0/0
ip address 10.10.1.1 255.255.255.248
no shutdown
router ospf 1
network 10.10.1.0 0.0.0.7 area 0
```

## Data Center Router
```
hostname carter-data1
interface gigabitEthernet 0/2
ip address 10.10.1.2 255.255.255.248
no shutdown
interface gigabitEthernet 0/0
ip address 10.10.1.22 255.255.255.252
no shutdown
interface gigabitEthernet 0/1
ip address 10.10.1.33 255.255.255.252
no shutdown
router ospf 1
network 10.10.1.0 0.0.0.7 area 0
network 10.10.1.20 0.0.0.3 area 0
network 10.10.1.32 0.0.0.3 area 0
```

## East Router
```
hostname carter-east2
interface gigabitEthernet 0/0
ip address 10.10.1.21 255.255.255.252
no shutdown
interface gigabitEthernet 0/1
ip address 10.10.20.1 255.255.255.0
no shutdown
router ospf 1
network 10.10.1.20 0.0.0.3 area 0
network 10.10.20.0 0.0.0.255 area 0
```

## West Router
```
hostname carter-west4
interface gigabitEthernet 0/0
ip address 10.10.1.34 255.255.255.252
no shutdown
interface gigabitEthernet 0/1
ip address 10.10.40.1 255.255.255.0
no shutdown
router ospf 1
network 10.10.1.32 0.0.0.3 area 0
network 10.10.40.0 0.0.0.255 area 0
```

## PCs
| PC | IP | Mask | Gateway |
|---|---|---|---|
| East PC | 10.10.20.10 | 255.255.255.0 | 10.10.20.1 |
| West PC | 10.10.40.10 | 255.255.255.0 | 10.10.40.1 |

## Verify
#### `show ip ospf neighbor` lists the neighboring routers, and they should be in FULL state.
#### `show ip route` shows the networks learned through OSPF, marked with an O.
#### Both interfaces on a link have to be in the same subnet, or OSPF won't form a neighbor.