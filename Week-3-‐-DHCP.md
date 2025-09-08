**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 3-2](#lab-3-2)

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
#### x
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