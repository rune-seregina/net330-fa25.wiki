**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 3-2](#lab-3-2)
  * [Lab 3-3](#lab-3-3)
    * [Enable & Set Up DHCP](#enable--set-up-dhcp)
    * [Testing DHCP](#testing-dhcp)
    * [DHCP Relay](#dhcp-relay)
    * [Configure Clients to use DHCP](#configure-clients-to-use-dhcp)
  * [Lab 3-1](#lab-3-1)
    * [Equipment](#equipment)
    * [Setup](#setup)
    * [Configuring IPs](#configuring-ips)
    * [Configure DHCP Server on Skiff Server](#configure-dhcp-server-on-skiff-server)
    * [Update Router with "ip helper-address"](#update-router-with-ip-helper-address)
    * [Get DHCP for Foster laptop](#get-dhcp-for-foster-laptop)
    * [Deliverable 1: screenshot of "ip addr" command on Foster laptop showing the DHCP assignment](#deliverable-1-screenshot-of-ip-addr-command-on-foster-laptop-showing-the-dhcp-assignment)
    * [Deliverable 2: screenshot of the contents of "/var/lib/dhcp/dhcpd.leases" on skiff server showing DHCP lease](#deliverable-2-screenshot-of-the-contents-of-varlibdhcpdhcpdleases-on-skiff-server-showing-dhcp-lease)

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
* #### Equipment:
  * 1841 router will be an 1841 router
  * 2960 switches can be small Netgear switches for simplicity
  * Laptop/server can be Foster Workstations booted to Kali Linux Thumbdrives 
  * <img width="653" height="260" alt="image" src="https://github.com/user-attachments/assets/bb97a73b-11c4-4b29-8a7b-a5233054fae9" />
* #### Setup:
  * Connect Ethernet Cables to gear
    * FE0/0 on router will be for Skiff Server
    * FE0/1 on switch will be for Foster Laptop
    * Before connecting end devices, console into the router using USB and PuTTY
      * use the .exe found [here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
      * find what COM port its using
        * <img width="236" height="57" alt="image" src="https://github.com/user-attachments/assets/269119b3-1cf3-4066-9770-cfe742dfd5de" />
    * Connect cable to console port (also light blue) on router
    * Power on switch (plug it in if not already running)
    * Open Putty on Workstation
    * Under Connection - Go to Serial and enter the following
      * `Serial Line to Connect: COM 3`
      * `Bits per sec    :  9600`
      * `Data bits       :     8` 
      * `Parity          :  none`
      * `Stop bits       :     1` 
      * `Flow control    :  none`
    * Click Open - Hit Enter and you should have access!
      * <img width="558" height="546" alt="image" src="https://github.com/user-attachments/assets/e53f099f-e91d-4818-bd63-2451fa0a77e3" />
* #### Configuring IPs
  * Subnet for Foster is 192.168.3.0/24 = Fast Ethernet 0/1
  * Subnet for Skiff is 192.168.1.0/24 = FastEthernet 0/0
  * Skiff Server
    * Leave Kali on the Ireland Network/have internet access through Champlain
    * run `sudo apt update`   (NOTE: if it fails with a time discrepancy - use the date command to make sure the time is correct.  Mine had the right time but in UTC so it was five hours behind: `sudo date --set="2024-09-09 14:23:00" `
    * install dhcp server with manual key
      * `wget -q -O - https://archive.kali.org/archive-key.asc | sudo apt-key add -`
      * `sudo apt install isc-dhcp-server
    * now we can disconnect from network and to our skiff switch
      * assign a manual IP address
        * `nmtui`
        * `192.168.1.100/24`
        * `ip addr` to check
* #### Configure DHCP Server on Skiff Server
  * edit `/etc/default/isc-dhcp-server` (vi or nano)
  * update this line to match:  `INTERFACESv4="eth0"`
  * edit `/etc/dhcp/dhcpd.conf` (vi or nano)
    * `subnet 192.168.1.0 netmask 255.255.255.0 {`
    * `range 192.168.1.200 192.168.1.205;`
    * `option routers 192.168.1.1;`
    * `}`
    * `subnet 192.168.3.0 netmask 255.255.255.0 {`
    * `range 192.168.3.200 192.168.3.205;`
    * `option routers 192.168.3.1;`
    * `}`
  * `sudo systemctl start isc-dhcp-server` to start dhcp server
    * should show "active"
  * add a route to the foster network via the router address
    * `sudo ip route add 192.168.3.0/24 via 192.168.1.1`
* #### Update Router with "ip helper-address"
  * <img width="636" height="93" alt="image" src="https://github.com/user-attachments/assets/aa3feceb-d604-4a09-96b5-816f9c699910" />
* #### Get DHCP for Foster laptop
  * `dhclient -r eth0`
  * `dhclient eth0`
* #### Deliverable 1: screenshot of "ip addr" command on Foster laptop showing the DHCP assignment
  * <img width="754" height="568" alt="image" src="https://github.com/user-attachments/assets/dd32512d-8c1a-4874-b57a-0eb05d9ae956" />
* #### Deliverable 2: screenshot of the contents of "/var/lib/dhcp/dhcpd.leases" on skiff server showing DHCP lease
  * <img width="769" height="445" alt="image" src="https://github.com/user-attachments/assets/21708911-c91e-4066-ab02-cf6fb6e07b54" />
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