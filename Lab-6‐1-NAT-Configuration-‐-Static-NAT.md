## Static NAT
#### Maps a private IP to a public IP permanently. Here the server at 10.0.0.2 shows up as 50.0.0.1.

## R1 Setup
```
hostname R1
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

## R0 Setup
```
hostname R0
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
no shutdown
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

## Setting NAT Interfaces
#### Tell R1 which side is private (inside) and which is public (outside).
```
interface fastethernet 0/0
ip nat inside
interface serial 0/0/0
ip nat outside
```

## Static NAT Command
#### ip nat inside source static <private> <public>
```
ip nat inside source static 10.0.0.2 50.0.0.1
```

## Verify
#### `show ip nat translations` lists the mapping. A PC can now ping and browse to 50.0.0.1.

<img width="673" height="339" alt="image" src="https://github.com/user-attachments/assets/3ca99245-ece9-4e74-b720-075e156e9bf8" />
