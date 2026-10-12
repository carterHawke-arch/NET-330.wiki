# PAT (NAT Overload)

#### Lets a whole private network share one public IP. Every PC on 192.168.0.0/24 goes out as 30.0.0.120

## R1 Setup
```
hostname R1
interface fastethernet 0/0
ip address 192.168.0.1 255.255.255.0
no shutdown
interface serial 0/0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

## R2 Setup
```
hostname R2
interface fastethernet 0/0
ip address 20.0.0.1 255.0.0.0
no shutdown
interface serial 0/0/0
ip address 30.0.0.2 255.0.0.0
clock rate 64000
no shutdown
```

## Setting NAT Interfaces
#### Tell R1 which side is private (inside) and which is public (outside)
```
interface fastethernet 0/0
ip nat inside
interface serial 0/0/0
ip nat outside
```

## Create the Pool
#### The public IP (or IPs) that inside hosts can use. Here it's just one: 30.0.0.120
```
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

## Create the Access List
#### Defines which inside IPs are allowed to be translated. The wildcard 0.0.0.255 means the whole 192.168.0.x network
```
access-list 1 permit 192.168.0.0 0.0.0.255
```

## Tie It Together
#### Anything matching access-list 1 gets translated to the "test" pool. `overload` is what makes it PAT, lots of hosts share one IP
```
ip nat inside source list 1 pool test overload
```

## Verify
#### `show ip nat translations` (from R1#) shows every connection using 30.0.0.120 with a different port

<img width="661" height="236" alt="image" src="https://github.com/user-attachments/assets/9bc0b331-92fa-4f72-9485-c4aed213d6c6" />