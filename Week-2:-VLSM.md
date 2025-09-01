**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 2-1](#lab-2-1)
    * [1. Design Addressing](#1-design-addressing)
    * [2. Subnetting in Packet Tracer](#2-subnetting-in-packet-tracer)
      * [a. Configure Edge Switches](#a-configure-edge-switches)
        * [i. VLAN Databases](#i-vlan-databases)
        * [ii. Configure VLAN Port Assignments via terminal](#ii-configure-vlan-port-assignments-via-terminal)
      * [b. Configure End Devices](##b-configure-end-devices)
        * [i. Assign FacStaff PC's IP's from VLAN 100](#i-assign-facstaff-pcs-ips-from-vlan-100-make-sure-netmask-and-gateway-are-correct)
         * [ii. Assign Student PC's IP's from VLAN 110](#ii-assign-student-pcs-ips-from-vlan-110)
         * [iii. Assign Lab PC's appropriate IP's](#iii-assign-lab-pcs-appropriate-ips)
      * [c. Connect Devices to the correct VLAN Ports](#c-connect-devices-to-the-correct-vlan-ports-copper-straight-through)
      * [d. Ping Test 1](d-ping-test-1---same-network-devices-connected-via-switch)
      * [e. Configure Trunking](#e-configure-trunking)
        * [i. VLAN Databases for Core Switches](#i-vlan-databases-for-core-switches)
        * [ii. FE0/1 and FE0/2 as trunk ports on core switches](#ii-fe01-and-fe02-as-trunk-ports-on-core-switches)
        * [iii. FE0/1 as trunk port on edge switches](#iii-fe01-as-trunk-port-on-edge-switches)
        * [iv. connecting edge and core switches](#iv-connecting-edge-and-core-switches)
      * [f. Ping Test 2](#f-ping-test-2---devices-on-the-same-vlan-but-different-switches-can-ping)
      * [g. Routing](#g-routing)
        * [i. East-Core-Switch-01 - enable routing](#i-east-core-switch-01-will-be-the-router---enable-routing)
        * [ii. routing VLANS to router IPs](#ii-routing-vlans-to-router-ips)
      * [h. Ping Test 3](#h-ping-test-3---devices-can-ping-across-vlans-in-east)
      * [i. East-West Trunk](#i-east-west-trunk)
      * [j. Ping Test 4](#j-ping-test-4---all-devices)
    * [3. Packet Tracer File](#3-packet-tracer-file)
* Tech Journal Deliverables
  * [Navigating Modes on Cisco Switch](#commands-to-navigate-different-modes-on-a-cisco-switchrouter-enable-config-t-and-how-you-know-what-mode-you-are-in)
  * [Commands to Create VLANs on Switch](#commands-to-create-vlans-on-switch)
  * [Setting Access and Trunk Ports on Switch](#setting-access-and-trunk-ports-on-switch)
  * [Configure Interfaces in Ranges](#configure-interfaces-in-ranges)
* Conclusion
  * [Reflection](#reflection)
***
### Resources & Guides
* [Subnetting/VLSM table](https://github.com/rune-seregina/net-150-sp24/wiki/Net-150-Lecture-Notes#subnetting-table)
* Cisco Router command modes: 
  * https://www.netwrix.com/cisco-commands-cheat-sheet.html
* Subnetting Calculator
  * https://www.calculator.net/ip-subnet-calculator.html
  * used to double check subnetting table!
***
#### Lab 2-1
* #### 1. Design Addressing
  * 10.x.0.0/16 where x is the number of the day you were born. **My birthday is 4/17, so my network is 10.17.0.0/16**
  * Complete the following table
<br></br>

VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address | Last Usable Host Address
-- | -- | -- | -- | -- | -- | --
200 | StuWireless | 900 | 10.17.0.0 | /22 | 10.17.0.1/22  | 10.17.3.254/22
210 | FSWireless | 650 | 10.17.4.0 | /22 | 10.17.4.1/22 | 10.17.7.254/22
110 | Student | 450 | 10.17.8.0  | /23 | 10.17.8.1/23  | 10.17.9.254/23
1 | Management | 250 | 10.17.10.0 | /24 | 10.17.10.1/24 | 10.17.10.254/24
100 | FacStaff | 200 | 10.17.11.0  | /24 | 10.17.11.1/24 | 10.17.11.254/24
130 | StuLab1 | 35 | 10.17.12.0  | /26 | 10.17.12.1/26  | 10.17.12.62/26
140 | StuLab2 | 35 | 10.17.12.64  | /26  | 10.17.12.65/26  | 10.17.4.126/26

* #### 2. Subnetting in Packet Tracer
  * #### a. Configure Edge Switches
    * #### i. VLAN Databases
      * Click on Switch > Config VLAN Database
      * Add 100 (FacStaff) and 110 (Student) to all
      * Add 130 (StuLab1) to East-Edge-02 and 140 (StuLab2) to West0Edge-02
      * <img width="415" height="245" alt="image" src="https://github.com/user-attachments/assets/7abfa5c7-4a97-4b7a-90b1-b66c93f73b19" />
      * #### VLAN Databases - IOS CLI Commands
        * `conf t`
        * `vlan 100`
        * `name FacStaff`
        * `exit`
        * `vlan 110`
        * `name Student`
    * #### ii. Configure VLAN Port Assignments via terminal
      * All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
        * `enable`
        * `config t` to configure terminal
        * `interface range FastEthernet 0/4-12`
        * `switchport access vlan 100`
      * All edge switches assigned VLAN 110 (Student) on ports 13-20
        * `interface range FastEthernet 0/13-20`
        * `switchport access vlan 110`
      * East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
        * `interface range FastEthernet 0/21-24`
        * `switchport access vlan 130`
      * West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24
        * `interface range FastEthernet 0/21-24`
        * `switchport access vlan 140`
  * #### b. Configure End Devices
    * #### i. Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
      * FacStaff-01 = 10.17.11.2/24
      * FacStaff-02 = 10.17.11.3/24
      * FacStaff-03 = 10.17.11.4/24
      * FacStaff-04 = 10.17.11.5/24
      * FacStaff-05 = 10.17.11.6/24
      * FacStaff-06 = 10.17.11.7/24
        * Default Gateway: 10.17.11.1/24
    * #### ii. Assign Student PC's IP's from VLAN 110
      * Student-01 = 10.17.8.2/23
      * Student-02 = 10.17.8.3/23
      * Student-03 = 10.17.8.4/23
      * Student-04 = 10.17.8.5/23
      * Student-05 = 10.17.8.6/23
      * Student-06 = 10.17.8.7/23
        * Default Gateway: 10.17.11.8.1/23
    * #### iii. Assign Lab PC's appropriate IP's
      * Lab1-01 = 10.17.12.2/26
      * Lab1-02 = 10.17.12.3/26
        * Default Gateway: 10.17.12.1/26
      * Lab2-01 = 10.17.12.66/26
        * Default Gateway: 10.17.12.65/26
  * #### c. Connect Devices to the correct VLAN Ports (Copper Straight-Through)
    * East-Edge-01
      * VLAN 100: FE0/4-12
        * FacStaff-01 = FE0/4
        * FacStaff-02 = FE0/5
      * VLAN 110: FE0/13-20
        * Student-01 = FE0/13
        * Student-02 = FE0/14
<br></br>

      * <img width="257" height="393" alt="image" src="https://github.com/user-attachments/assets/ce88715c-ce85-4476-8b99-695f5dc0f429" />


    * East-Edge-02
      * VLAN 100: FE0/4-12
        * FacStaff-03 = FE0/4
        * FacStaff-04 = FE0/5
      * VLAN 110: FE0/13-20
        * Student-03 = FE0/13
        * Student-04 = FE0/14
      * VLAN 130: FE0/21-24
        * Lab1-01 = FE0/21
        * Lab1-02 = FE0/22
<br></br>

      * <img width="337" height="383" alt="image" src="https://github.com/user-attachments/assets/aa84095e-76a0-4c0e-940c-3ed44606a6bd" />


    * West-Edge-01
      * VLAN 100: FE0/4-12
        * FacStaff-05 = FE0/4
      * VLAN 110: FE0/13-20
        * Student-05 = FE0/13
<br>/br>

      * <img width="296" height="351" alt="image" src="https://github.com/user-attachments/assets/1c23a565-edd6-412b-b6e3-cf3c4ca4b905" />


    * West-Edge-02
      * VLAN 100: FE0/4-12
        * FacStaff-06 = FE0/4
      * VLAN 110: FE0/13-20
        * Student-06 = FE0/13
      * VLAN 130: FE0/21-24
        * Lab2-01 = FE0/21
<br></br>
      * <img width="360" height="336" alt="image" src="https://github.com/user-attachments/assets/a5731069-ec10-4c66-952e-94c32d3e127c" />


  * #### d. Ping Test 1 - same-network devices connected via switch
    * FacStaff01 <--> FacStaff02
      * <img width="453" height="222" alt="image" src="https://github.com/user-attachments/assets/97140734-42e2-43d7-9be6-055acfb13fd9" />
    * Student01 <--> Student-02
      * <img width="475" height="217" alt="image" src="https://github.com/user-attachments/assets/de0c5561-209a-42f4-8856-2a76b4c21215" />
    * Lab1-01 <--> Lab1-02
      * <img width="468" height="217" alt="image" src="https://github.com/user-attachments/assets/2bde10d4-e412-4980-a807-fe18f273d262" />
  * #### e. Configure Trunking
    * #### i. VLAN Databases for Core Switches
      * Click on Switch > Config VLAN Database
      * Add 100 (FacStaff), 110 (Student), 130 (StuLab1), and 140 (StuLab2)
    * #### ii. FE0/1 and FE0/2 as trunk ports on core switches
      * East-Core-Switch-01:
        * FE0/1 = East-Edge-01, VLANS 100, 110
        * FE0/2 = East-Edge-01, VLANS 100, 110, 130
      * West-Core-Switch-01:
        * FE0/1 = West-Edge-01, VLANS 100, 110
        * FE0/2 = West-Edge-02, VLANS 100, 110, 140
    * #### iii. FE0/1 as trunk port on edge switches
      * East-Edge-01: VLANS 100, 110
      * East-Edge-02: VLANS 100, 110, 130
      * West-Edge-01: VLANS 100, 110
      * West-Edge-02: VLANS 100, 110, 140
      * #### Trunk Ports - IOS CLI Commands
        * `conf t`
        * `interface fastEthernet 0/1`
        * `switchport mode trunk`
        * `switchport trunk allowed vlan 1,100,110,130,140` (pick the ones that apply)
    * #### iv. connecting edge and core switches
      * use cross-over cables
      * East-Core-Switch-01
        * <img width="344" height="221" alt="image" src="https://github.com/user-attachments/assets/97426dbb-8367-4569-9e16-564126757ce0" />
      * West-Core-Switch-02
        * <img width="361" height="243" alt="image" src="https://github.com/user-attachments/assets/810896f7-712b-4ad0-821c-70dbdb9de430" />
  * #### f. Ping Test 2 - devices on the same VLAN but different switches can ping
    * FacStaff-01 <--> FacStaff-03
      * <img width="463" height="214" alt="image" src="https://github.com/user-attachments/assets/ca3cd52b-3eaa-43e9-97a7-527c0802a589" />
    * FacStaff-05 <--> FacStaff-06
      * <img width="463" height="217" alt="image" src="https://github.com/user-attachments/assets/cc2a1fa3-fd88-41eb-9c9a-04275afc8303" />
    * Student-02 <--> Student-04
      * <img width="454" height="223" alt="image" src="https://github.com/user-attachments/assets/35eab9bd-fa6f-4a1d-b378-3642b36eb76a" />
    * Student-05 <--> Student-06
      * <img width="473" height="224" alt="image" src="https://github.com/user-attachments/assets/6f105ff6-3d8d-44fb-917e-a305bfad1244" />
  * #### g. Routing
    * #### i. East-Core-Switch-01 will be the router - enable routing
      * `enable`
      * `config t`
      * `ip routing`
    * #### ii. routing VLANS to router IPs
      * VLAN 100: 10.17.11.1/24
        * `interface vlan 100`
        * `ip address 10.17.11.1 255.255.255.0`
      * VLAN 110: 10.17.8.1/23
        * `interface vlan 110`
        * `ip address 10.17.8.1 255.255.254.0`
      * VLAN 130: 10.17.12.1/26
        * `interface vlan 130`
        * `ip address 10.17.12.1 255.255.255.192`
      * VLAN 140: 10.17.12.65/26
        * `interface vlan 140`
        * `ip address 10.17.12.65 255.255.255.192`
  * #### j. Ping Test 3 - devices can ping across VLANs in East
    * FacStaff-02 <--> Lab1-01
      * <img width="462" height="226" alt="image" src="https://github.com/user-attachments/assets/115bcb96-c3c0-496b-af43-2745ec56df5f" />
    * Student-01 <--> FacStaff-04
      * <img width="477" height="219" alt="image" src="https://github.com/user-attachments/assets/0f71f053-7259-4465-a3fe-76c89048a50b" />
    * Student-01 <--> Lab1-02
      * <img width="470" height="224" alt="image" src="https://github.com/user-attachments/assets/75b0d5b5-4968-4375-8704-31a37ef786df" />
  * #### i. East-West Trunk
    * Configure GE0/1 on both core switches to trunk for all VLANs
    * Copper Crossover to connect two switches
  * #### h. Ping Test 4 - all devices
    * FacStaff0-5 <--> Student-06
      * <img width="470" height="226" alt="image" src="https://github.com/user-attachments/assets/dd40bf54-27af-4593-b64f-36776d9ae02c" />
    * Student-05 <--> Lab2-01
      * <img width="478" height="220" alt="image" src="https://github.com/user-attachments/assets/d35efc90-f12c-4be5-a879-7624b46b8929" />
    * FacStaff-03 <--> Student-6
      * <img width="475" height="222" alt="image" src="https://github.com/user-attachments/assets/dadbc7c3-3a06-417a-bea0-fc3c1a781e9f" />
    * FacStaff-01 <--> Lab2-01
      * <img width="466" height="224" alt="image" src="https://github.com/user-attachments/assets/b8a57e84-2fad-4a5f-98c6-43813de5871a" />
    * Lab1-01 <--> FacStaff-05
      * <img width="468" height="226" alt="image" src="https://github.com/user-attachments/assets/8edb5451-8e12-41ab-8a22-b900d19999ad" />
    * Lab1-02 <--> Student-06
      * <img width="477" height="220" alt="image" src="https://github.com/user-attachments/assets/f9ab70a2-68b4-44d4-bc06-0d25c42523b1" />
    * Lab1-01 <--> Lab2-02
       * <img width="469" height="222" alt="image" src="https://github.com/user-attachments/assets/99ceb767-eb54-433f-9433-57a77e59516e" />
* #### 3. Packet Tracer File: 
  * https://drive.google.com/file/d/1rHRiRinSOQHUOZgtRck1HON31QVQHgRn/view?usp=sharing
***
**Tech Journal Deliverables** <br></br>
  * #### Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
    * IOS Command Heirarchy:
      * USER EXEC
        * Router>
        * Commands Like:
          * ping
          * show
          * enable
      * PRIVELEGED EXEC
        * Router#
        * Commands Like:
          * reload
          * configure
      * GLOBAL CONFIG
        * Router(config)#
        * Commands Like:
          * hostname
          * ip route
        * INTERFACE CONFIG
          * Router(config-if)#
          * Commands Like:
            * ip address
            * encapsulation
        * ROUTER CONFIG
          * Router(config-router)#
          * Commands Like:
            * network
            * version
    * Commands to switch modes
      * `enable` to go from user exec (>) to privileged exec (#)
      * `configure terminal` (`conf t` for short) to go from privileged exec (#) to global config (config)#)
      * `interface <interface-name>` to go to a specific interface config mode
  * #### Commands to create VLANS on switch
    * [VLAN Databases - IOS CLI Commands](#vlan-databases---ios-cli-commands)
  * #### Setting access and trunk ports on switch
    * [Trunk Ports - IOS CLI Commands](#trunk-ports---ios-cli-commands)
  * #### Configure interfaces in "ranges"
    * [Configure VLAN Port Assignments in Ranges](#ii-configure-vlan-port-assignments-via-terminal)
***
#### **Reflection**
This was a muuuch needed subnetting review but I had some good notes from NET-150 that made it a breeze. I added a couple columns to my table to make it easier on my brain, which helped. A lot of the Packet Tracer steps were intuitive and I didn't need to use outside sources, but some things like trunking VLANs I also relied on my old labs to help me do and took some brainstorming to imagine how it might work. I luckily had no troubleshooting in this lab as everything worked pretty smoothly when it came to ping tests.