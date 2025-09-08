**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 3-2](#lab-3-2)
  * [Lab 3-3](#lab3-3)
  * [Lab 3-1](#lab3-1)

* Reading Notes
  * [10.10](#10.10)

* Conclusion
  * [Reflection](#reflection)

***
### Resources & Guides
* x
***
#### Lab 3-2
* Adding a server
  * Using the "End Devices" objects, drag a Generic Server (3rd from left) to the left of the East Core Switch
  * Give this server an IP address from management subnet
    * 10.17.10.2/24
    * Gateway: 10.17.10.1
* Configuring East Switch for server
  * FE0/3 is configured to be on mgmt vlan 1
    * `interface FastEthernet0/3`
    * `switchport access vlan 1`
* Configuring IP address for VLAN 1
    * `interface vlan 1`
    * `ip address 10.17.10.1 255.255.255.0`
    * `no shutdown` (for vlan 1 specifically since its default)
* Connect Server and East Switch
  * FE0/0 Server0 <--> FE0/3 East Core Switch
  * <img width="446" height="148" alt="image" src="https://github.com/user-attachments/assets/4babe083-89a5-43c2-9e87-01ce2b944edc" />
* Ping Test
  * Server <--> Router
    * <img width="478" height="220" alt="image" src="https://github.com/user-attachments/assets/0f7556e3-5c64-41bd-ab8c-d7776e94fde0" />
  * Server <--> FacStaff-01
    * <img width="479" height="228" alt="image" src="https://github.com/user-attachments/assets/4ea11453-cc7f-4fca-bcf8-9c00026ebfc1" /> 
***
#### Lab 3-3
* Rename Server to Management-01
* #### Enable & Set Up DHCP:
  * Services --> DHCP --> On
  * DHCP POOLS:
    * Based on [this table](https://github.com/rune-seregina/net330-fa25/wiki/Week-2:-VLSM#1-design-addressing)
    * Use Default "serverPool" pool for Management subnet
      * <img width="850" height="92" alt="image" src="https://github.com/user-attachments/assets/ea6e6f4b-5895-4bc8-ad41-25d17fe06251" />
    * Add FacStaff VLAN
      * <img width="845" height="92" alt="image" src="https://github.com/user-attachments/assets/1f42fa07-83f6-465e-86e8-180d4ed6d858" />
    * Add Student VLAN
      * <img width="846" height="92" alt="image" src="https://github.com/user-attachments/assets/de49edae-8af5-45cb-8b67-9890a55083a8" />
    * Add Lab01 VLAN and Lab02 VLAN
      * <img width="843" height="126" alt="image" src="https://github.com/user-attachments/assets/17278984-edad-4f36-a188-52646de8fa35" />
* #### Testing DHCP
  * Add a workstation directly to East-Core-Switch on VLAN1 on FE0/4
  * Workstation should be able to get an IP address from the DHCP server (look at IP Configuration) -you can also try ipconfig /renew from the command line
    * <img width="415" height="113" alt="image" src="https://github.com/user-attachments/assets/77eb8876-3ebc-4c81-b81c-28d9b95c7247" />
    * this matches my Management VLAN config!
* #### DHCP Relay
  * Router needs to know to forward broadcasts to DHCP server
  * done with the "ip helper-address" vlan interface configuration
  * On East-Core-Switch
    * `config t`
    * `interface vlan 100` (facstaff, repeat for 110, 130, 140, 1)
    * `ip helper-address 10.17.10.2`
* #### Configure Clients to use DHCP
  * change **all** PCs and laptops to use DHCP instead of static gateway
  * Ping Tests:
    * FacStaff-01 <--> FacStaff-06
      * <img width="460" height="223" alt="image" src="https://github.com/user-attachments/assets/bd5febe8-02d5-42c5-8c46-be8d537e9916" />
    * FacStaff-03 <--> Student-05
      * <img width="462" height="225" alt="image" src="https://github.com/user-attachments/assets/0a668a2a-e725-4c71-a656-53f9832db253" />
    * FacStaff-05 <--> Lab1-01
      * <img width="469" height="220" alt="image" src="https://github.com/user-attachments/assets/92a5f633-93d2-463b-b2b4-83d6fbbd4753" />
    * FacStaff-04 <--> Lab2-01
      * <img width="467" height="229" alt="image" src="https://github.com/user-attachments/assets/dc4ea814-1e6b-4f25-894b-053de467f8cf" />
    * Student01 <--> Student-04
      * <img width="464" height="221" alt="image" src="https://github.com/user-attachments/assets/31510963-8d48-4c4c-b6c3-1eee2f63594a" />
    * Student-02 <--> Lab1-02
      * <img width="450" height="228" alt="image" src="https://github.com/user-attachments/assets/f4f034d2-39e0-49a0-8ead-de7de9f48183" />
    * Student-03 <--> Lab2-01
      * <img width="464" height="222" alt="image" src="https://github.com/user-attachments/assets/c9eb9ea9-4c04-4036-82e0-e639b17a64b4" />
    * Lab1-01 <--> Lab1-02
      * <img width="463" height="225" alt="image" src="https://github.com/user-attachments/assets/bead2bb1-2e71-4a7b-a089-1e6cb73dbd15" />
    * Lab1-01 <--> Lab2-01
      * <img width="473" height="226" alt="image" src="https://github.com/user-attachments/assets/d3073ef7-9a6e-46be-8009-24777ea4ae7c" />
***
#### Lab 3-1
* x
***
#### 10.10
* DHCP Purpose:
  * automates IP address assignment
  * avoids manual config by admins
  * provides:
    * IP address (temp leases)
    * subnet mask
    * default gateway
    * DNS info
    * lease duration
* How it Works
  * DHCP uses UDP ports
    * client --> server : port 67
    * server --> client : port 68
  * DORA
    * Discover (client broadcasts DHCPDISCOVER, src port 68 --> dst port 67)
    * Offer (server responds DHCPOFFER with a proposed IP)
    * Request (client broadcasts DHCPREQUEST to accept one offer)
    * Acknowledge (server replies with DHCPACK confirming lease)
* Across Subnets
  * DHCP server doesn't need to be in every subnet
  * Relay agent (BOOTP relay, RFC1542) forwards requests to DHCP server
  * Router must be configured with the DHCP server address
  * Server replies back thru Gateway IP, relay forwards to client's MAC
* Key Fields
  * YIADDR (your IP Address): IP offered to client
  * CHADDR (Client Hardware Address): MAC address, acts as unique ID
  * Transaction ID: random number chosen by client, used to match requests/replies
  * ciaddr: Client IP field (0.0.0.0 until lease confirmed)
* Other DHCP Messages
  * DHCPRELEASE: client gives IP back to server
  * DHCPNAK: server rejects client's request
  * DHCPDECLINE: client refuses offered IP
***
#### **Reflection**
x