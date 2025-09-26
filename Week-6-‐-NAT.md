**Table of contents**
* Intro
  * x

* Technical Content
  * [Lab 6-1: Static NAT Configuration](#lab-6-1-static-nat-configuration)
    * [Router 1 Interface Config](#router-1-interface-config)
    * [Router 0 Interface Config](#router-0-interface-config)
    * [IP Routing](#ip-routing)
    * [Static NAT on Router 1](#static-nat-on-router-1)
    * [Static Rule on Router 1](#static-rule-on-router-1)
    * [Deliverables](#deliverables)
  * [Lab 6-2: PAT Configuration](#lab-6-2-nat-configuration)
    * [Router 1 Interfaces](#router-1-interfaces)
    * [Router 2 Interfaces](#router-2-interfaces)
    * [Gateway of Last Resort](#gateway-of-last-resort)
    * [PAT](#pat)
    * [Testing](#testing)
  * [Lab 6-3: Champlain Example](#lab-6-3-champlain-example-lab)
    * [Configure IP addressing/gateways on all PC's and Servers using the IP Subnet Table provided](#configure-ip-addressinggateways-on-all-pcs-and-servers-using-the-ip-subnet-table-provided)
    * [Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.(45 POINTS)](#configure-pat-on-cc-border-router-so-that-foster-and-skiff-pcs-can-ping-the-bt-server45-points)
    * [Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server(15 POINTS)](#configure-static-nat-on-border-router-so-that-bt-server-can-access-the-ireland-pub-web-server15-points)
***
x
***
#### Lab 6-1: Static NAT Configuration
* <img width="472" height="266" alt="image" src="https://github.com/user-attachments/assets/4a4bbd7d-d36e-49b1-b9be-7948ed7853e1" />
* #### Router 1 Interface Config
  * `enable`
  * `configure terminal`
  * `hostname R1`
  * `interface fastethernet 0/0` (default gateway for server network)
  * `ip address 10.0.0.1 255.0.0.0`
  * `no shutdown`
  * `exit`
  * `interface serial 0/0/0`
  * `ip address 20.0.0.2 255.0.0.0` (connection network between routers)
  * `no shutdown`
  * `exit`
* #### Router 0 Interface Config
  * `enable`
  * `configure terminal`
  * `hostname R0`
  * `interface fastethernet 0/0` (default gateway for PC network)
  * `ip address 30.0.0.1 255.0.0.0`
  * `no shutdown`
  * `exit`
  * `interface serial 0/0/0`
  * `ip address 20.0.0.1 255.0.0.0` (connection network between routers)
  * `no shutdown`
  * `exit`
* #### IP routing
  * R1: `ip route 30.0.0.0 255.0.0.0 20.0.0.1`
    * static route from 30.0.0.0 network to Router 0
    * [ip route commands](https://www.cisco.com/c/en/us/td/docs/routers/nfvis/switch_command/b-nfvis-switch-command-reference/ip_route_commands.pdf) configure static routes on a router. syntax:
      * Router(config)# ip route <destination_network> <subnet_mask> {<next_hop_ip_address>
  * `ip route 50.0.0.0 255.0.0.0 20.0.0.2`
* #### Static NAT on Router 1
  * [NAT on Cisco Routers](https://www.practicalnetworking.net/stand-alone/cisco-nat-configurations-ios-router/)
    * outside and inside designate which interfaces face the internet and which face internal servers
    * in this case, inside is our PC network and outside is our web server
  * `interface fastEthernet 0/0`
  * `ip nat inside`
  * `exit`
  * `interface serial 0/0/0`
  * `ip nat outside`
  * `exit`
* #### Static Rule on Router 1
  * "This will create a permanent, bidirectional mapping between the Inside Local IP and the Inside Global IP"
  * Syntax: ip nat inside source static
  * `ip nat inside source static 10.0.0.2 50.0.0.1`
* #### Deliverables
  * <img width="462" height="214" alt="image" src="https://github.com/user-attachments/assets/ad0879ce-f937-4104-acd1-475760253708" />
  * <img width="623" height="320" alt="image" src="https://github.com/user-attachments/assets/1d31fc1a-723b-4ebb-9f5b-a8ff3e4516b4" />
***
#### Lab 6-2 PAT Configuration
* #### Router 1 Interfaces
  * `hostname Router1`
  * `interface fa0/0`
  * `ip address 192.168.0.1 255.255.255.0` (internal network router)
  * `no shutdown`
  * `interface serial0/0/0`
  * `ip address 30.0.0.1 255.0.0.0` (router network)
  * `no shutdown`
  * `exit`
  * `exit
  * `show ip interface brief`
    * <img width="649" height="68" alt="image" src="https://github.com/user-attachments/assets/98304bec-36ef-4aec-aff5-e56707b1438b" />
* #### Router 2 Interfaces
  * `hostname Router2`
  * `interface fa0/0`
  * `ip address 20.0.0.1 255.0.0.0` (external network router)
  * `no shutdown`
  * `interface serial0/0/0`
  * `ip address 30.0.0.2 255.0.0.0` (router network)
  * `no shutdown`
  * `exit`
  * `exit
  * `show ip interface brief`
    * <img width="646" height="66" alt="image" src="https://github.com/user-attachments/assets/5c8dbae0-b3ed-4f09-b2f7-c2e8439f1289" />
* #### Gateway of Last Resort
  * Router 1: Set the Default Route (or Gateway of Last Resort) to Router 2
    * `ip route 0.0.0.0 0.0.0.0 30.0.0.2`
* #### PAT
  * Router 1
    * Define inside and outside
      * `interface fa0/0`
      * `ip nat inside`
      * `exit`
      * `interface serial 0/0/0`
      * `ip nat outside`
    * Create Address Pool "test" for Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120).
      * `ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`
        * Syntax: `ip nat pool <pool-name> <start-ip> <end-ip> netmask <netmask>`
    * Create an access-list that defines which internal IP's can use the Public IP pool test
      * `access-list 1 permit 192.168.0.0 0.0.0.255`
        * Syntax: `access-list <access-list-number> permit <source-network> <wildcard-mask>`
        * wildcard mask is associated with source network and determines which bits in the IP address must match
    * Assign the pool + access rule to an interface. Says that access-list 1 (192.168 addresses) can be translated to the PAT IP from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.
      * `ip nat inside source list 1 pool test overload`
      * Syntax: `ip nat inside source list {access-list-number | access-list-name} pool pool-name [overload]`
* #### Testing
  * Open web browser and browser to 20.0.0.2 from PCs
  * On Router 1:
    * `show ip nat translations` or `sh ip nat trans`
      * <img width="626" height="141" alt="image" src="https://github.com/user-attachments/assets/5f3be2bf-b96e-4d62-9677-e48913ab3763" />
***
#### Lab 6-3 Champlain Example Lab
* Goals:
  * #### Configure IP addressing/gateways on all PC's and Servers using the IP Subnet Table provided
    * <img width="965" height="691" alt="image" src="https://github.com/user-attachments/assets/bdd8a742-2f5c-41ba-b694-7ebf81625779" />
    * Burlington Telecom Server: 153.104.18.2/24
    * Foster PC1: 192.168.3.2
    * Foster PC2: 192.168.3.3
    * Internal SRV 192.168.7.2
    * Pub Web SRV: 192.168.7.3
    * Skiff PC1: 192.168.1.2
    * Skiff PC2: 192.168.1.3
  * #### Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.(45 POINTS)
    * Remember: Foster and Skiff are using private IP addresses (192.168....) - so they can use a shared public IP to access Internet services (such as the Burlington Telecom Server)
    * CC Router inside/outside NAT
      * `interface fa0/0` (internal backbone network)
      * `ip nat inside`
      * `interface fa0/0` (cc-bt external network)
      * `ip nat outside`
      * `ip route 0.0.0.0 0.0.0.0 219.93.144.0`
    * CC Router Access list
      * `access-list 1 permit 192.168.1.0 0.0.0.255` (Foster network)
      * `access-list 1 permit 192.168.3.0 0.0.0.255` (Skiff network)
    * CC Router PAT
      * `ip nat pool champ_pool 216.93.144.120 216.93.144.120 netmask 255.0.0.0`
      * `ip nat inside source list 1 pool champ_pool overload`
    * Must demonstrate that NAT is working by showing ip nat translation table.  You will need to ping the server from CC pc's to generate entries in the table
      * <img width="628" height="188" alt="image" src="https://github.com/user-attachments/assets/5a1295c1-5183-49f3-8c05-bf1c2915125f" />
      * <img width="734" height="45" alt="image" src="https://github.com/user-attachments/assets/500afd82-7286-4a7a-9716-0bbf7bab1899" />
      * <img width="724" height="44" alt="image" src="https://github.com/user-attachments/assets/a0e2cc86-862f-4c61-bd77-8c750f3b3ebb" />
  * #### Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server(15 POINTS)
    * Pub Web Server is assigned a 192.168.7.0/24 address - but needs to be reached on a 219.93.144.0 address by BT server
    * CC Router Map Internal Pub Web Server Address to public address
      * `ip nat inside source static 192.168.7.1 219.93.144.3`
    * <img width="857" height="372" alt="image" src="https://github.com/user-attachments/assets/d1330ef5-e069-4b6f-9e30-c6311ea77593" />