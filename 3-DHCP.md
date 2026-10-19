## DHCP 
#### Setting up the server
- address 10.9.14.2
- gateway 10.9.14.1
- Services -> DHCP -> on

#### Assign an ip address from your Mgmt VLAN Subnet to East Core Switch 
```
configure terminal
interface vlan 1
 ip address 10.9.14.1 255.255.255.0
 no shutdown
exit
write memory
```
- How to create pools
<img width="507" height="542" alt="image" src="https://github.com/user-attachments/assets/79714b4c-d21e-46b8-bca0-0abb8334d05e" />

- Working with serverPool
- Assigning ip helper addresses
```
enable
configure terminal

interface vlan 100
 ip helper-address 10.9.14.2

interface vlan 110
 ip helper-address 10.9.14.2

interface vlan 130
 ip helper-address 10.9.14.2

interface vlan 140
 ip helper-address 10.9.14.2

exit
end
write memory
```