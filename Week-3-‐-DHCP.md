**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * x

* Reading Notes
  * [10.10](#10.10)

* Conclusion
  * [Reflection](#reflection)

***
### Resources & Guides
* x
***
#### x
* x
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