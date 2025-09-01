**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 2-1](#lab-2-1)

* Conclusion
  * [Reflection](#reflection)
***
### Resources & Guides
* [Subnetting/VLSM table](https://github.com/rune-seregina/net-150-sp24/wiki/Net-150-Lecture-Notes#subnetting-table)
* Cisco Router command modes: https://www.netwrix.com/cisco-commands-cheat-sheet.html
***
#### Lab 2-1
* 1. Design Addressing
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

* 2. Subnetting in Packet Tracer
  * a. Configure Edge Switches
    * i. VLAN Databases
      * Click on Switch > Config VLAN Database
      * Add 100 (FacStaff) and 110 (Student) to all
      * Add 130 (StuLab1) to East-Edge-02 and 140 (StuLab2) to West0Edge-02
      * <img width="415" height="245" alt="image" src="https://github.com/user-attachments/assets/7abfa5c7-4a97-4b7a-90b1-b66c93f73b19" />
    * ii. Configure VLAN Port Assignments (via terminal)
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
  * b. Configure End Device
    * i. Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
      * FacStaff-01 = 10.17.11.2/24
      * FacStaff-02 = 10.17.11.3/24
      * FacStaff-03 = 10.17.11.4/24
      * FacStaff-04 = 10.17.11.5/24
      * FacStaff-05 = 10.17.11.6/24
      * FacStaff-06 = 10.17.11.7/24
        * Default Gateway: 10.17.11.1/24
    * ii. Assign Student PC's IP's from VLAN 110
      * Student-01 = 10.17.8.2/23
      * Student-02 = 10.17.8.3/23
      * Student-03 = 10.17.8.4/23
      * Student-04 = 10.17.8.5/23
      * Student-05 = 10.17.8.6/23
      * Student-06 = 10.17.8.7/23
        * Default Gateway: 10.17.11.8.1/23
    * iii. Assign Lab PC's appropriate IP's
      * Lab1-01 = 10.17.12.2/26
      * Lab1-02 = 10.17.12.3/26
        * Default Gateway: 10.17.12.1/26
      * Lab2-01 = 10.17.12.66/26
        * Default Gateway: 10.17.12.65/26
  * c. Connect Devices to the correct VLAN Ports (Copper Straight-Through)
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


  * d. Ping Tests - same-network devices connected via switch
    * FacStaff01 <--> FacStaff02
      * <img width="453" height="222" alt="image" src="https://github.com/user-attachments/assets/97140734-42e2-43d7-9be6-055acfb13fd9" />
    * Student01 <--> Student-02
      * <img width="475" height="217" alt="image" src="https://github.com/user-attachments/assets/de0c5561-209a-42f4-8856-2a76b4c21215" />
    * Lab1-01 <--> Lab1-02
      * <img width="468" height="217" alt="image" src="https://github.com/user-attachments/assets/2bde10d4-e412-4980-a807-fe18f273d262" />


***
#### **Reflection**
I had a lot of fun getting both un-rusty in Packet Tracer basics and making a simple hardware network for the first time!