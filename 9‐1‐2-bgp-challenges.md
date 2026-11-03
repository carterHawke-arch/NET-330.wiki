# Challenge 1 – Foster 202 Configuration

## mtl-carter
```
enable
conf t
hostname mtl-carter
interface FastEthernet0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
interface Serial0/1/0
 ip address 172.16.0.2 255.255.255.252
 clock rate 64000
 no shutdown
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.255 area 0
end
copy run start
```

## btv-carter
```
enable
conf t
hostname btv-carter
interface Serial0/1/0
 ip address 172.16.0.1 255.255.255.252
 no shutdown
interface FastEthernet0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.10.0 0.0.0.255 area 0
end
copy run start
```

## BTV-Dist Multi-Layer Switch (3560)
```
enable
conf t
ip routing
vlan 5
vlan 6
vlan 10
exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 5
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 6
interface vlan 5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
interface vlan 6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
router ospf 1
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
end
copy run start
```

# Challenge 2 – BGP to ISPs, Partner and Customer

## BGP basics
- `router bgp <AS>` – turns on BGP for this router's AS
- `neighbor <IP> remote-as <AS>` – who to talk to (must be set on both sides)
- `network <net> mask <mask>` – which networks this router shares

## 1. Vermont ISP (AS 1010)
```
enable
conf t
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
router bgp 1010
 neighbor 192.168.1.2 remote-as 2054
 neighbor 192.168.2.2 remote-as 3033
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
end
copy run start
```
- Talks to Pacific ISP and btv-carter
- Shares its two links
- Passes routes between Foster 202 and everyone else

## 2. btv-carter (AS 3033) – added to Challenge 1
```
enable
conf t
interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
 default-information originate
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
end
copy run start
```
- Default route sends unknown traffic to Vermont ISP
- `default-information originate` shares that default route with mtl-carter and the switch
- Talks to Vermont ISP
- `redistribute ospf 1` shares all Foster 202 networks through BGP

## 3. Pacific ISP (AS 2054)
```
enable
conf t
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown
interface Serial0/1/0
 ip address 192.168.4.1 255.255.255.252
 clock rate 64000
 no shutdown
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
end
copy run start
```
- The hub – talks to Vermont, Partner and Customer
- Shares its two links
- Clock rate because it's the DCE end of the serial link

## 4. Partner Co (AS 34908)
```
enable
conf t
interface FastEthernet0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
end
copy run start
```
- Talks to Pacific ISP
- Shares its LAN so others can reach the Partner PC

## 5. Customer Co (AS 5132)
```
enable
conf t
interface Serial0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
interface FastEthernet0/0
 ip address 10.200.24.1 255.255.255.0
 no shutdown
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
end
copy run start
```
- Talks to Pacific ISP
- Shares its LAN so others can reach the Customer PC