Why does a unix workstation need to be plugged into a tcpip network?

network cant share data, came up with local host to see how wasteful people were with addresses, 127.0.0.1 16.7m-1 addresses for localhost

| class | range |
|---|---|
| class A: 255.0.0.0 | 1st octet 0-128 |
| class B: 255.255.0.0 | 1st octet 128-191 |
| class C: 255.255.255.0 | 1st octet 191-223 |

if a server crashes or shuts down it can use broadcast address to send message over network
network address defines the whole network

### packet tracer

Equipment:

    1841 router will be an 1841 router!
    2960 switches can be small Netgear switches for simplicity
    Laptop/server can be Foster Workstations booted to Kali Linux Thumbdrives 

## Connections

1. Use ethernet cables to connect gear

        use Ethernet ports on the 1841 (and not the Serial ports)

2. Console into the 1841 using a USB console cable and Putty:

        Plug serial console cable (light blue) into USB port on Workstation
        Open Device Manager to see what COM port it is using:
        Connect cable to console port (also light blue) on router
        Power on switch (plug it in if not already running)
        Open Putty on Workstation
        Under Connection - Go to Serial and enter the following
            Serial Line to Connect: COM port from Step 2
            Bits per sec    :  9600 
            Data bits       :     8 
            Parity          :  none 
            Stop bits       :     1 
            Flow control    :  none
        Under Session - Select Serial and change the COM port to the # from Step 2:
        Click Open - Hit Enter and you should have access!


3. Subnet for Foster is 192.168.3.0/24 
in router console


Subnet for Skiff is 192.168.1.0/24

4. Configure appropriate IP's on the router FastEthernet Interfaces using kali 
ip a to find ethernet interface
ip addr add 192...../24 dev eth0
ip addr del default
sudo systemctl restart NetworkManager


5  Configure appropriate IP's on the Laptop and server (Use Bootable Kali - see below)*

6. Ping server from laptop
ping 192.168.1.2

Take notes for your tech journal - we will be consoling into Cisco gear often!

Submit: screenshot of successful ping

 [successful_ping](https://drive.google.com/file/d/1DdP6VfS25biRMKmjveCUSgL9Q2Brl_x0/view?usp=sharing)

Practice Saving Router config

1. From exec mode (not config mode)

2. copy running-config startup-config

3. Power Off Router- use power button 

4. Power back on - Check router config to make sure Interface IP's are still there

Booting Classroom NUCS to Kali Linux

    Plug the USB Thumbdrive into the powered off workstation
    Hit the F10 key during the NUC Splash Screen
    From the Boot Menu – Select UEFI Vendor Product Code 2
    Select “Live System (amd64)” (first option) from the menu
    That will take you into a Live Kali Linux desktop
    If needed:
        Username: kali
        Password: kali


Save Config Practice

 1. Enter Privileged EXEC Mode
- Type `enable` at `Router>` prompt
- Prompt changes to `Router#`

 2. Save Config
- Command: `copy running-config startup-config`
- Press Enter to accept default filename
- Wait for `[OK]`

 3. Power Off
- Use physical power button
- Safe since config is already saved

 4. Power Back On & Verify
- Wait for boot to finish
- `enable` → `show ip interface brief`
- Confirm interface IPs are still present
