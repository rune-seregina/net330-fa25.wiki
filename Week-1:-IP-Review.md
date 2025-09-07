**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 1-3](#lab-1-3)
  * [Lab 1-1](#lab-1-1)

* Reading Notes
  * [10.1](#10.1)
  * [10.2](#10.2)
  * [10.2](#10.3)
  * [10.6](#10.2)
  * [10.9.1-5](#10.9.1.-5)

* Conclusion
  * [Reflection](#reflection)
***
### Resources & Guides
* Reset a Cisco Router Password:
  * From Week 1 Module:
```
- Have Putty or some other terminal program running on port connected to the router console cable
- As router starts to boot send a break signal (Ctrl-Break on Putty)
- This should put the router in ROMMON mode. 
- Type confreg 0x2142  This sets a bit in the router to bypass the startup configuration
- Type reset to reboot the router. 
- Respond no to all startup questions
- Type enable  to get into privileged mode
- Get the startup configuration into memory: copy startup-config running-config
- Enter configuration mode by typing: configure terminal
- Set a password by typing enable secret aSecretPassword
- Put the configuration register back to boot from startup: config-register 0x2102
- Save your password: copy running-config starup-config
- You can now reboot or restart your router.
```
* Reset Startup to Default
  * From Week 1 Module:
```
- From putty press ctrl-break while router stats booting
- at rommon prompt type confreg 0x2142
- at rommon prompt type reset to restart the router
- When the router offers to go through setup type no
- at Router> prompt type enable to enter the privileged enable mode.
- at Router# prompt type copy running-config startup-config
- at Router# prompt type config t
- at the config prompt type config-register 0x2102
- type exit to leave config mode
- type write memory to create a configuration
- type reload to reload
```
* Cisco Router Config: https://www.cisco.com/c/en/us/td/docs/routers/access/800M/software/800MSCG/routconf.html
***
#### Lab 1-3
* <img width="942" height="1020" alt="{4DDD62E0-546D-4A74-95AC-D6B6BFC2881D}" src="https://github.com/user-attachments/assets/d8a761cc-aa12-424c-ae9e-90cd9082b6bc" />
* <img width="1149" height="870" alt="{27205BCB-197A-4608-9F43-B391BDB71532}" src="https://github.com/user-attachments/assets/1c740a88-e985-4e0f-ba48-e37fce292a64" />
***
#### Lab 1-1
* Router Config IRL!:
  * Router> enable
  * Router# configure terminal
  * Router(config)# interface FastEthernet0/0 
  * Router(config-if)# ip address 192.168.3.1 255.255.255.0
<br></br>
  * Router> enable
  * Router# configure terminal
  * Router(config)# interface FastEthernet0/1
  * Router(config-if)# ip address 192.168.1.1 255.255.255.0
* <img width="683" height="699" alt="image" src="https://github.com/user-attachments/assets/0bed9df6-dede-413d-94b6-f483040034b8" />
<br></br>
* Booting Kali
  * Shut down PC
  * Plug in Bootable Kali
  * Hit F10
  * Hit bottom option (USB)
  * Hit first option
  * Plug in Ethernet to PC and FE0/1
  * Use nmtui to change the IP address
    * 192.168.1.2/24
    * Gateway: 192.168.1.1
  * Do the same and update the IP addresses for the "server"
* <img width="591" height="406" alt="image" src="https://github.com/user-attachments/assets/2164792a-8262-4b3c-ad84-0172e1e5805b" />
<br></br>
* Deliverable 1: screenshot of successful ping from server (3.2) to workstation (1.2)
  * <img width="692" height="284" alt="image" src="https://github.com/user-attachments/assets/3e502fbe-11c8-4e75-aa91-b2f834a528ee" />
***
#### 10.1
* Network Layer Overview
* Router + switch = network + link layer
  * how would one table contain every host on the internet?
  * divide & conquer via interior and exterior gateway
* Network layer provides both connectionless and connection-oriented service.
#### 10.2
* Connection Oriented Networks
  * Virtual circuits provide pathways from source to destination 
    * ensure packets are received in order
    * packets carry a VCI (VC identifier) instead of an IP
    * each router & switch contains info for every connection
    * VCIs identify connections on each link with forwarding tables
#### 10.3
* Connectionless Datagram Forwarding
  * routers do not maintain state info about end-to-end connection
  * packets forwarded based on dest. host IP address
  * packets from the same source-dest. pair can take different paths/aririve out of order
  * forwarding tables map dest. IP address ranges to router interfaces
  * small networks can configure routes manually (static routing)
#### 10.6
  * IPv4 version number: 0100
  * header length 4 bits, number of 32-bit words in the header
  * without options, header length is 20 bytes
  * Type of Service, 8 bits, used to prioritize traffic
  * total length, 16 bits (header+data)
  * id & flags are used for fragmentation control
  * fragment offset indicates fragment position for reassembly 
  * TTL indicates max hops allowed
  * header checksum for error detection in header
  * options field includes source/dest address, route, route record, security concerns
#### 10.9.1.-5
* IP Address Basics:
  * written as a 4 byte decimal (131.204.1.1) but processed in binary (10000011 11001100 00000001 00000001)
  * Each interface/NIC has one MAC address and one IP address
  * hosts = 1 interface, routers = at least 2 interfaces, servers may have multiple interfaces
* Subnet/host parts
  * subnet (network) part is the higher-order bits as directed by the subnet mask
  * host id is the lower-order bits
  * gateways usually use host ID = 1
  * net ID and broadcast ID are reserved
* IP Address Classes
  * Class A: 1 byte network ID (18.0.0.0)
  * Class B: 2 byte network ID (131.204.0.0)
  * Class C: 3-byte network ID
  * Class D: Multicast (244.0.0.0 - 239.255.255.255.255)
  * Special Addresses:
    * 127.0.0.0/8 - loopback
    * 0.0.0.0 - default route / any IP
    * Private IPs
      * Class A: 10.0.0.0 - 10.255.255.255
      * Class B: 172.16.0.0 - 172.31.255.255
      * Class C: 192.168.0.0 - 192.168.255.255
 * NAT
  * solves IPv4 shortage by allowing many private IPs to share one public IP and translates between private and public addresses
* CIDR (Classless Inter-Domain Routing)
  * solves inefficiency of Class A/B/C
  * reduces routing table size
***
#### **Reflection**
I had a lot of fun getting both un-rusty in Packet Tracer basics and making a simple hardware network for the first time!