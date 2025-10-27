**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 9-1: Build-a-Network Challenge 1](#lab-9-1-build-a-network-challenge-1)
    * [Configure Interfaces](#configure-interfaces)
    * [Set up OSPF routing](#set-up-ospf-routing)
    * [Ping successfully among BTV-User, BTV-DC, and MTL networks](#ping-successfully-among-btv-user-btv-dc-and-mtl-networks)
    * [Screenshots](#screenshots)
  * [Lab 9-2 Build-a-Network Challenge 2 (BGP)](#lab-9-2-build-a-network-challenge-2-bgp)
    * [Extra BTV Router Config](#extra-btv-router-config)
    * [BGP routing for ISPs, Partner, Customer and external Foster 202](#bgp-routing-for-isps-partner-customer-and-external-foster-202)
    * [Advertise Networks within that AS](#advertise-networks-within-that-as)
    * [Screenshots II](#screenshots-ii)
* Conclusion
  * [Packet Tracer File](#packet-tracer-file)
***
#### Resources & Guides
* N/A
***
#### Lab 9-1: Build-a-Network Challenge 1
* Only configure Foster 202 Co. Network - ISP's and Remote Sites are the next lab (Challenge 2)*
* #### Configure Interfaces 
  * MTL Router:
    * fa0/0 --> MTL switch (fa0/1): 172.16.20.1/24 (+ turn interface on)
  * BTV Dist Multi Multilayer Router
    * already has users vlan (5) and data center vlan (6) as seen by `show vlan brief`
    * `interface fa0/2`
    * `switchport access vlan 5`
    * `interface fa0/6`
    * `switchport access vlan 6`
    * `interface vlan 5`
    * `ip address 172.16.5.1 255.255.255.0`
    * `interface vlan 6`
    * `ip address 172.16.6.1 255.255.255.0`
    * interface vlan 10`
    * `ip address 172.16.10.2`
* #### Set up OSPF Routing
  * MTL Router
    * assign interface Se0/1/0 IP address 172.16.0.2/30 (and turn it on)
    * `router ospf 1`
    * `network 172.16.20.0 0.0.0.255 area 0`
    * `network 172.16.0.0 0.0.0.3 area 0`
  * BTV Dist Multi Multilayer Router
    * `ip routing`
    * make sure fa0/1 is on VLAN 10
    * `router ospf 1`
    * `network 172.16.5.0 0.0.0.255 area 0`
    * `network 172.16.6.0 0.0.0.255 area 0`
    * `network 172.16.10.0 0.0.0.255 area 0`
  * BTV Router
    * assign fa0/0 IP address: 172.16.10.1/24 (and turn it on)
    * assign se0/1/0 IP address: 172.16.0.1/30 (and turn it on)
    * `router ospf 1`
    * `network 172.16.0.0 0.0.0.3 area 0`
    * `network 172.16.10.0 0.0.0.255 area 0`
* #### Ping successfully among BTV-User, BTV-DC, and MTL networks
  * DC to MTL
    * <img width="502" height="335" alt="image" src="https://github.com/user-attachments/assets/dee8466b-d244-4c93-a7c6-21b2bb6f37b8" />
  * User to DC
    * <img width="485" height="199" alt="image" src="https://github.com/user-attachments/assets/008d5e21-a521-441c-8d4c-ed967529ed81" />
  * MTL to User
    * <img width="544" height="351" alt="image" src="https://github.com/user-attachments/assets/45039c53-ece0-41d9-baa5-ec8177132f51" />
* #### Screenshots
  * Screenshot of  "sh ip route" on BTV-Router
    * <img width="659" height="224" alt="image" src="https://github.com/user-attachments/assets/5986897b-0f52-463e-8f87-bb8042669636" />
  * Screenshot of "sh ip route" on MTL-Router
    * <img width="652" height="232" alt="image" src="https://github.com/user-attachments/assets/fbcfc1c8-2627-42f7-98b1-1c455e311413" />
  * Screenshot of User Laptop pinging Montreal Laptop
    * <img width="509" height="335" alt="image" src="https://github.com/user-attachments/assets/f25547fe-82e5-46e9-a9cf-dadd55833f00" />
#### Lab 9-2 Build-a-Network Challenge 2 (BGP)
* #### Extra BTV Router Config
  * Set default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (ISP) 
    * `ip route 0.0.0.0 0.0.0.0 192.168.2.1`
  * Use "default-information originate" in OSPF config to send default route to other routers in the area
    * `router ospf 1`
    * `default-information originate`
  * Use "redistribute ospf 1" in BGP config to advertise all of the Foster 202 Co routes
    * `router bgp 3033`
    * `redistribute ospf 1`
  * Change IP of fa0/1 to 192.168.2.2/30 (turn interface on)
* #### BGP routing for ISPs, Partner, Customer and external Foster 202
  * BTV Router
    * `router bgp 3033`
    * `neighbor 192.168.2.1 remote-as 1010`
  * Vermont ISP Router
    * fa0/1 = 192.168.2.1/30 (turn interface on)
    * fa0/0 = 192.168.1.1/30 (turn interface on)
    * `router bgp 1010`
    * `neighbor 192.168.2.2 remote-as 3033`
    * `neighbor 192.168.1.2 remote-as 2054`
  * Pacific ISP Router
    * fa0/0 = 192.168.1.2/30 (turn interface on)
    * fa0/1 = 192.168.3.1/30 (turn interface on)
    * se0/1/0 = 192.168.4.1/30 (turn interface on)
    * `router bgp 2054`
    * `neighbor 192.168.1.1 remote-as 1010`
    * `neighbor 192.168.3.2 remote-as 34908`
    * `neighbor 192.168.4.2 remote-as 5132`
  * Partner Co Router
    * fa0/0 = 192.168.3.2/30 (turn interface on)
    * fa0/1 = 10.15.6.1/24 (turn interface on)
    * `router bgp 34908`
    * `neighbor 192.168.3.1 remote-as 2054`
  * Customer Co Router
    * se0/1/0 = 192.168.4.2/30 (turn interface on)
    * fa0/1 = 10.200.24.1/24 (turn interface on)
    * `router bgp 5132`
    * `neighbor 192.168.4.1 remote-as 2054`
* #### Advertise Networks within that AS
  * Partner Co Advertises 10.15.6.0/24
    * `router bgp 34908`
    * `network 10.15.6.0 mask 255.255.255.0`
  * Customer Co Advertises 10.200.24.1
    * `router bgp 5132`
    * network 10.200.24.0 mask 255.255.255.0
* #### Screenshots II 
  * Screenshot of "sh ip route" on Pacific ISP
    * <img width="651" height="426" alt="image" src="https://github.com/user-attachments/assets/4f99fe55-5d48-4091-b08f-97556a1caf4b" />
  * Screenshot of "sh ip route" on Vermont ISP
    * <img width="665" height="395" alt="image" src="https://github.com/user-attachments/assets/a6686223-175f-42c7-ab34-961d9d9dec76" />
  * Screenshot of "sh ip route" on BTV-Router
    * <img width="676" height="378" alt="image" src="https://github.com/user-attachments/assets/ead807a7-0138-42ff-8b10-4c223dd5aab8" />
  * Screenshot of Customer PC pinging Data-Center Station
    * <img width="737" height="447" alt="image" src="https://github.com/user-attachments/assets/d38a7b07-0cea-4b7f-8c53-f2aa41ddcbdf" />

***
#### Packet Tracer File
* https://drive.google.com/file/d/1_HiagUIn47uOLc60OamV3659OV1uWrJf/view?usp=sharing
* <img width="1416" height="663" alt="image" src="https://github.com/user-attachments/assets/1ed90142-7b83-412d-ac32-b9ebffc90f00" />