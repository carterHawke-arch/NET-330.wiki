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
 no