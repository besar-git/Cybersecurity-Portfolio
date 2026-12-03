
In this file I exercised basic VLAN and Trunk configurations by writing the CLI commands I would use. Below is a collection of 10 exercises, I solved them and documented here what I learned. 

"
**1. Create and name VLANs**  
Switch SW1. Create VLAN 10 (Sales), 20 (HR), 30 (IT).  
Verify: `show vlan brief`

**2. Assign access ports**  
SW1: Fa0/1-8 to Sales, Fa0/9-16 to HR, Fa0/17-24 to IT. Use `interface range`.  
Verify: `show vlan brief`, `show running-config interface fa0/1`

**3. Remove a VLAN safely**  
VLAN 30 is retired. Ports Fa0/17-24 are in it. Move them back to VLAN 1, then delete VLAN 30.  
New: `no switchport access vlan` returns a port to VLAN 1. `no vlan 30` deletes it.  
Verify: `show vlan brief`

**4. Port descriptions**  
Give Fa0/1-8 the description "Sales Dept - Authorized Personnel Only". Remember it goes inside the interface.  
Verify: `show interfaces description`

**5. Trunk between two switches**  
SW1 and SW2 are connected on Gig0/1. Both have VLANs 10 and 20 with ports assigned. Make the link carry both VLANs.  
Verify: `show interfaces trunk` on both.

**6. Limit the trunk**  
Same link. Now only VLANs 10 and 20 may cross.  
New: `switchport trunk allowed vlan 10,20`. No spaces or brackets, and use `add` if you extend it later.  
Verify: `show interfaces trunk`

**7. Change the native VLAN**  
Same link. Set the native VLAN to 99 on both sides, and create VLAN 99 first.  
New: `switchport trunk native vlan 99`.  
Verify: `show interfaces trunk` on both. State what happens if only one side is changed.

**8. Park unused ports**  
Fa0/21-24 are unused. Create VLAN 999 (Parking), put them in it, and shut them down.  
Verify: `show interfaces status`, `show vlan brief`

**9. Voice VLAN**  
Fa0/5 has a phone with a PC behind it. PC in VLAN 10, phone in VLAN 100.  
New: `switchport voice vlan 100` (you did this before).  
Verify: `show interfaces fa0/5 switchport`

**10. Management SVI**  
VLAN 99 is the management VLAN. Give the switch the IP 192.168.99.2/24, bring the interface up, and set a default gateway of 192.168.99.1.  
New: `ip default-gateway 192.168.99.1` (global config).  
Verify: `show ip interface brief`. Note that the SVI stays down unless a port in VLAN 99 is up.
"


My solutions:

1
```
! enter privileged executive mode
enable
configure terminal

! creating the vlan by specifying an ID
vlan 10
! naming it via the name command
name Sales
! exit back to global config
exit

vlan 20
name HR
exit

vlan 30
name IT
exit

end
! save to NVRAM
write memory

show vlan brief

```

2
```
enable
configure terminal

! Enter in an interface range by using the range command
Interface range FastEthernet0/1-8
! Make it so each port will carry only its specified VLAN
switchport mode access
! Specify the VLAN
switchport access vlan 10
exit

Interface range FastEthernet0/9-16
switchport mode access
switchport access vlan 20
exit

Interface range FastEthernet0/17-24
switchport mode access
switchport access vlan 30
exit

end
write memory

show vlan brief
show running-config interface FastEthernet0/1
```

3
```
enable
configure terminal

Interface range FastEthernet0/17-24
! Return port assignment to vlan 1 before deletion of vlan 30
no switchport access vlan
exit

! delete vlan 30
no vlan 30

end
write memory

show vlan brief
! Expected: brief showing assignment of ports to VLANs 1, 10 and 20 without VLAN 30
```

4
```

enable
configure terminal

Interface range FastEthernet0/1-8
description Sales Dept - Authorized Personnel Only

end
write memory

show interfaces description

```

5-6 combined, trunk setup first then limit to specified VLANs only:
```
On SW-1:

enable
configure terminal

Interface GigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 10,20

end
write memory

show interfaces trunk


On SW-2:

enable
configure terminal

Interface GigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 10,20

end
write memory

show interfaces trunk
```

7

On SW1:
```
enable
configure terminal

! creation and naming of the VLAN
vlan 99
name Trunk_Native_99
exit

! setting as new native VLAN for the Trunk
Interface GigabitEthernet0/1
switchport trunk native vlan 99
exit

end
write memory

show interfaces trunk
```

On SW2:
```
enable
configure terminal

vlan 99
name Trunk_Native_99
exit

Interface GigabitEthernet0/1
switchport trunk native vlan 99
exit

end
write memory

show interfaces trunk
```


In case of a mismatch (e.g., Native VLAN set to VLAN 99 on SW1 and VLAN 1 on SW2), a traffic leak would occur between the two VLANs, and STP/RSTP would eventually block both mismatched VLANs on the trunk ports.

8

```
enable
configure terminal

vlan 999
name Parking

Interface range FastEthernet0/21-24
switchport mode access
switchport access vlan 999
shutdown
exit

end
write memory

! check if interfaces have been shut down:
show interfaces status
! general VLANs brief
show vlan brief
```

9
```
enable
configure terminal

vlan 100
name voice_VLAN
exit

! Since VLAN 10 is already assigned to the range 1-8 I only assign to fa0/5 the voice VLAN

Interface FastEthernet0/5
switchport mode access
switchport voice vlan 100
exit

end
write memory

show interfaces fa0/5 switchport
```

10
```
enable
configure terminal

vlan 99
ip address 192.168.99.2 255.255.255.0
no shutdown
exit
exit

ip default-gateway 192.168.99.1

write memory

show ip interface brief
```

Here I've been corrected, I omitted the step of creating the interface (which requires Interface VLAN 99) and accidentally went in priviledged exec mode instead of global configuration, I re-wrote the correct configuration with these fixes:

```
enable
configure terminal

vlan 99
exit

Interface vlan 99
ip address 192.168.99.2 255.255.255.0
no shutdown

exit

ip default-gateway 192.168.99.1
end
write memory

show ip interface brief
```







Below is an earlier version of similar exercises. I made the version above focusing on more foundamental configurations since some of the concepts below, especially the last three, will require me further training and research for a better understanding:






"
First batch, 3 exercises
"
### 1: The Multi-Switch Link

**Scenario:** You have two switches, **SW-A** and **SW-B**, connected via `Gig0/1`.

- **SW-A:** Ports `Fa0/1` to `Fa0/10` are for **HR (VLAN 10)**. Ports `Fa0/11` to `Fa0/20` are for **Finance (VLAN 20)**.
- **SW-B:** Ports `Fa0/1` to `Fa0/10` are for **HR (VLAN 10)**. Ports `Fa0/11` to `Fa0/20` are for **Finance (VLAN 20)**.

**Task:** Write the CLI to create the VLANs, assign the access ports, and configure the link between SW-A and SW-B on both switches.

### 2: The Router-on-a-Stick (ROAS) Uplink

**Scenario:** A single switch (**SW-C**) has **Guests (VLAN 30)** on ports `Fa0/1` to `Fa0/12`, and **Management (VLAN 40)** on ports `Fa0/13` to `Fa0/24`. Port `Gig0/1` connects to a **Router** which will route traffic between VLAN 30 and 40.

**Task:** Write the CLI to configure the VLANs, assign the access ports, and configure the uplink to the router.

### 3: The Voice VLAN

**Scenario:** Port `Fa0/5` on a switch connects to an **IP Phone**. A **PC** is plugged into the back of that IP Phone. The PC needs to be in **VLAN 10 (Data)**. The IP Phone needs to be in **VLAN 100 (Voice)**.

**Task:** Write the CLI to configure port `Fa0/5` to handle both the data and voice VLANs simultaneously. (Hint: Look up the `switchport voice vlan` command if you don't know it, or just try to logically deduce it).
"





My solutions:

1

*open SW-A terminal* 
```
enable
configure terminal
interface gigabitethernet0/1
switchport mode trunk
exit
vlan 10
name HR
exit
interface range fastethernet0/1-10
switchport mode access
switchport access vlan 10
exit
vlan 20
name Finance
exit
Interface range FastEthernet0/11-20
switchport mode access
switchport access vlan 20
exit
end
write memory
```

*open SW-B terminal*
```
enable
configure terminal
interface gigabitethernet0/1
switchport mode trunk
exit
vlan 10
name HR
exit
Interface range fastethernet0/1-10
switchport mode access
switchport access vlan 10
exit
vlan 20
name Finance
interface range fastethernet0/11-20
switchport mode access
switchport access vlan 20
exit
end
write memory
```


2
```
enable
configure terminal
Interface GigabitEthernet0/1 
switchport mode trunk 
exit 
vlan 30 
name Guests 
exit
Interface range FastEthernet0/1-12
switchport mode access
switchport access vlan 30 
exit 
vlan 40 
name Management 
exit 
Interface range FastEthernet0/13-24 
switchport mode access 
switchport access vlan 40
exit 
description Gig0/1 is uplink to router, for vlan 30 and 40
end 
write memory
```

In this case I've been corrected and understood the description has to always be inside
the interface of reference, thus I corrected it to: 

```
enable
configure terminal

Interface GigabitEthernet0/1
description Uplink to router, for vlan 30 and 40
switchport mode trunk
exit 

vlan 30 
name Guests 
exit

Interface range FastEthernet0/1-12
switchport mode access
switchport access vlan 30 
exit 

vlan 40 
name Management 
exit 
Interface range FastEthernet0/13-24 
switchport mode access 
switchport access vlan 40
exit 

end 
write memory
```


3

To use the new command, I tried adding it under switchport access vlan x so even in the event of a mistake I would at least have assigned the first vlan correctly. 

```
enable
configure terminal

vlan 10
name Data
exit

vlan 100
name Voice
exit

Interface FastEthernet0/5
switchport mode access
switchport access vlan 10
switchport voice vlan 100
exit

end
write memory
```


Second batch, 4 exercises
"
### 4: The 'VLAN Hopping' Defense (Trunk Pruning & Native VLAN)

**Scenario:** Switches **SW-X** and **SW-Y** are connected via `Gig0/24`. By default, trunks allow ALL VLANs and use Native VLAN 1.

- You only want **VLAN 10, 20, and 99** to cross this trunk.
- You must change the Native VLAN to **99** on _both_ sides. **Task:** Write the CLI to secure the trunk link on both switches. _(Hint for new commands: `switchport trunk allowed vlan [list]` and `switchport trunk native vlan [id]`)_

### 5: The 'Blackhole' Port (Securing Unused Ports)

**Scenario:** On switch **SW-SEC**, ports `Fa0/45` to `Fa0/48` are completely unused. Leaving them in VLAN 1 is a security risk. **Task:** Write the CLI to create a 'Blackhole' VLAN (VLAN 111). Assign the unused ports to it and completely disable them. _(Hint: Use the `shutdown` command inside the interface range to disable the ports physically/logically)._

### 6: The 'Massive Range' Trap (Interface Range & Descriptions)

**Scenario:** You are deploying switch **SW-SALES**. Ports `Fa0/1` to `Fa0/44` need to be in **VLAN 50 (Sales)**. Every single one of these ports needs the description: _"Sales Dept - Authorized Personnel Only"_. **Task:** Write the CLI to create the VLAN, assign the massive range of access ports, and apply the description to all of them in a single command block. _(Hint: Watch your syntax for the range command: `interface range fastethernet0/1 - 44` requires spaces around the hyphen)._

### 7: The 'Ghost in the Machine' (Switch Virtual Interface / SVI)

**Scenario:** You created **VLAN 99 (Management)**. Now you need to remotely SSH into the _switch itself_. The switch needs an IP address in that VLAN: `192.168.99.2` with a `/24` mask. **Task:** Write the CLI to create the Switch Virtual Interface (SVI) for VLAN 99, assign the IP, and activate it. _(Hint: This isn't a physical port. You create it employing `interface vlan [id]`)_
"



My solutions:

4
*open SW-X terminal*
```
enable 
configure terminal 
Interface GigabitEthernet0/24 
switchport mode trunk 
switchport trunk allowed vlan [10, 20, 99]
switchport trunk native vlan 99
exit 
end 
write memory
```
*open SW-Y terminal* 
```
enable
configure terminal 
Interface GigabitEthernet0/24 
switchport mode trunk 
switchport trunk allowed vlan 10,20,99
switchport trunk native vlan 99
exit 
end 
write memory
```



In this case due to a misunderstanding about the new commands I made a syntax error, omitted the creation of the vlans in the beginning too. I corrected by removing spaces/brackets and by adding the vlans:


*open SW-X terminal* 
```
enable
configure terminal
vlan 10
exit
vlan 20
exit
vlan 99
exit
Interface GigabitEthernet0/24
switchport mode trunk
switchport trunk allowed vlan 10,20,99
switchport trunk native vlan 99
exit
end
write memory
```

*open SW-Y terminal* 
```
enable
configure terminal
vlan 10
exit
vlan 20
exit
vlan 99
exit
Interface GigabitEthernet0/24
switchport mode trunk
switchport trunk allowed vlan 10,20,99
switchport trunk native vlan 99
exit
end
write memory
```


5
```
enable
configure terminal

vlan 111
name Blackhole
exit

Interface range FastEthernet0/45-48
switchport mode access
switchport access vlan 111

shutdown

exit

end
write memory
```

6
```
enable
configure terminal

vlan 50
name sales
exit

Interface range FastEthernet0/1 - 44
description Sales Dept - Authorized Personnel Only
switchport mode access
switchport access vlan 50
exit

end
write memory
```


7
```
enable
configure terminal

vlan 99
name Management
exit

interface vlan 99
ip address 192.168.99.2 255.255.255.0
exit

end
write memory
```

This first attempt lacked no shutdown which is required for the virtual interface to stay up.
I corrected the configuration by adding it after creating the virtual interface:

```
enable
configure terminal

vlan 99
name Management
exit

interface vlan 99
ip address 192.168.99.2 255.255.255.0
no shutdown
exit

end
write memory
```





Third batch, 3 exercises:

### 8: The 'Isolated Tenant' (Private VLANs - PVLANs)

**Scenario:** You have a switch (**SW-HOST**) with multiple customers in **VLAN 10**. By default, all devices in the same VLAN can communicate with each other. To prevent devices from talking to one another, you must implement Private VLANs.

- **Primary VLAN:** 10 (The main parent VLAN that handles traffic to and from the router).
- **Isolated VLAN:** 101 (Devices in this VLAN cannot communicate with each other, only with the router).

**Task:** Write the CLI to create the Primary VLAN, associate the Isolated VLAN with it, and configure port `Fa0/1` as an isolated host port.

**New Commands & What They Do:**

- `private-vlan primary`: Marks this VLAN as the main parent VLAN.
- `private-vlan association [id]`: Links a secondary VLAN to the primary VLAN so they can work together.
- `private-vlan isolated`: Marks a secondary VLAN where devices are blocked from talking to each other.
- `switchport mode private-vlan host`: Configures the physical port to operate within a Private VLAN setup.
- `switchport private-vlan host-association [primary] [secondary]`: Assigns the port to a specific primary and secondary VLAN pair.

### 9: The 'Database Sync' (VTP - VLAN Trunking Protocol)

**Scenario:** You're managing two switches. To ensure consistent VLAN configuration across the network, you will use VTP to automatically share VLAN changes from a central switch.

- **SW-Server:** Configured as VTP Server, Domain Name = 'CORP', Password = 'cisco123'.
- **SW-Client:** Configured as VTP Client, Domain Name = 'CORP', Password = 'cisco123'.

**Task:** Write the CLI to configure VTP on both switches. Then, create VLAN 50 on the Server and verify it appears on the Client.

**New Commands & What They Do:**

- `vtp mode server/client`: Sets the switch's role. A server can create and modify VLANs; a client only receives those updates.
- `vtp domain [name]`: Sets the network group name. Switches only share data if this name matches exactly.
- `vtp password [pass]`: Sets a shared password. Switches will ignore each other if the passwords don't match.

### 10: The 'Legacy Cleanup' (Removing a VLAN)

**Scenario:** **VLAN 20** is no longer needed on **SW-Clean**.

- Ports `Fa0/11-20` are currently assigned to VLAN 20.
- You must move these ports to the default VLAN before you can permanently delete VLAN 20 from the switch.

**Task:** Write the CLI to reassign ports `Fa0/11-20` to the default VLAN (VLAN 1) and then permanently remove VLAN 20 from the switch's database.

**New Commands & What They Do:**

- `no switchport access vlan [id]`: Removes a specific VLAN from a port, returning the port to the default VLAN (VLAN 1).
- `no vlan [id]`: Permanently deletes the VLAN from the switch's configuration.



8
For this exercise, I had to research how private vlans work. I now understand a private vlan refers to an isolated vlan and its primary vlan. Since the first one's hosts can't communicate directly at L2 but can go on the internet, it needs the primary to be able to get replies (given that the primary can send to all hosts of the isolated one) due to technical requirements and to spare sub-interfaces on the router.


```

enable
configure terminal

vlan 10
private-vlan primary
private-vlan host-association 101
exit

vlan 101
private-vlan isolated
exit

Interface FastEthernet0/1
switchport mode private-vlan host
switchport private-vlan association 10 101

exit

end
write memory


```

In this attempt I made the mistake of trying to associate the vlan before creating it and a small syntax error. I inverted the order and wrote the correct line at the end:


```
enable
configure terminal

vlan 101
private-vlan isolated
exit

vlan 10
private-vlan primary
private-vlan association 101
exit

Interface FastEthernet0/1
switchport mode private-vlan host
switchport private-vlan host-association 10 101

exit

end
write memory
```



9
```
*open SW-Server terminal*

enable
configure terminal

vtp mode server
vtp domain CORP
vtp password cisco123

end
write memory

*open SW-Client terminal*

enable
configure terminal

vtp mode client
vtp domain CORP
vtp password cisco123

end
write memory

*open SW-Server terminal*

enable
configure terminal

vlan 50

end
write memory

*open SW-Client terminal*

enable
show vlan brief
```

In this exercise I haven't been told whether a trunk was configured or not. I researched and now know that in a real setting I would start with: show interfaces trunk to first check. If we assume there weren't any and that we have to configure one (using Gig0/1 on both switches for example) the sequence would be:

```
*open SW-Server terminal*

enable
show interfaces trunk
! check if already configured or not in this switch
! we will assume it's not present in this example and create the trunk
configure terminal

Interface GigabitEthernet0/1
switchport mode trunk
exit

vtp mode server
vtp domain CORP
vtp password cisco123

end
write memory

*open SW-Client terminal*

enable
show interfaces trunk
! we will create the trunk on this switch too assuming there wasn't a preconfigured one here too

configure terminal

Interface GigabitEthernet0/1
switchport mode trunk
exit

vtp mode client
vtp domain CORP
vtp password cisco123

end
write memory

*open SW-Server terminal*

enable
configure terminal

vlan 50

end
write memory

*open SW-Client terminal*

enable
show vlan brief
```



10
Setting up vlan 20:
```
enable
configure terminal

vlan 20
exit

Interface range FastEthernet0/11 - 20
switchport mode access
switchport access vlan 20
exit

end
write memory
```


Removing vlan 20:
```
enable
configure terminal

Interface range FastEthernet0/11 - 20
no switchport access vlan 20
exit

no vlan 20

end
write memory
```
"



Lessons learned:

Through these exercises I practiced configuring and removing basic VLANs, voice VLANs, setup a trunk between two switches and specify which VLANs are allowed and which one is to be used as native VLAN, virtual interface setups. Along a brief introduciton to private VLANs and VTP setup.
