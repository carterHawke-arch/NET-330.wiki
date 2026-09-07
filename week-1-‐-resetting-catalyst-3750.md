how to change password for catalyst 3750?
how to reset?

[cisco reference](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)
1. download putty https://putty.org/index.html
2. connect usba cable to computer and serial to console port on switch
3. Change COM1 to COM3 or whatever it shows up as in devices with telnet
4. unplug switch and hold down mode button for ~15 seconds and the led SYST will be flashing

in console
1. ``` flash_init ``` Initializing Flash...
2. ``` load_helper ``` not needed for 3750, Loads helper files and extended commands from flash memory so that you can view directory contents or manipulate configuration files
3. ``` dir flash: ``` shows directory of all the files saved inside the network switch's internal memory
4. ``` rename flash:config.text flash:config.old ``` file exists
5a. delete existing config
5b. ``` delete flash:config.old ```
6. ``` rename flash:config.text flash:config.old ``` hides the old config from the switch
7. ``` boot ``` factory boot, default config
8. ``` n ``` no
9. ``` en ``` english
10. ``` rename flash:config.old flash:config.text ``` enter
11. ``` copy flash:config.text system:running-config ``` enter
12. ``` configure terminal ``` badpassword

```!--- To overwrite existing secret password

Sw1(config)#enable secret <new_secret_password>



!--- To overwrite existing enable password

Sw1(config)#enable password <new_enable_password>


!--- To overwrite existing vty password

Sw1(config)#line vty 0 15
Sw1(config-line)#password <new_vty_password>

Sw1(config-line)#login


!--- To overwrite existing console password

Sw1(config-line)#line con 0
Sw1(config-line)#password <new_console_password> 
```

13. exit config-line with ``` exit ```
14. ``` write memory ```

**console commands**

| purpose | command |
|---|---|
| Save config | `copy running-config startup-config` (or `write memory`) |
| Set enable secret | `enable secret <password>` |
| Set hostname | `hostname SW1` |
| Enter privileged mode | `enable` |
| enter settings | `configure terminal` |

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
