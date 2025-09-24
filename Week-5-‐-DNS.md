**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)
  * [Reading - 2.1.1-2.1.4](#reading---211-214)
    * [2.1.1](#2-1-1)
    * [2.1.2](#2-1-2)
    * [2.1.3](#2-1-3)
    * [2.1.4](#2-1-4)

* Technical Content
  * [Lab 5-1](#lab-5-1)
    * [1. Design](#i-design)
      * [a. Plan your design/subnet scheme](#1-plan-you-ip-addresssubnet-scheme)
        * [Deliverable 1: Subnet Table](#deliverable-1-subnet-table)
      * [b. Design the network in Packet Tracer](#2-design-the-network-in-packet-tracer)
        * [Deliverable 2: Screenshot of Packet Tracer Workspace](#deliverable-2-screenshot-of-packet-tracer-workspace)
    * [2. Build](#ii-build)
      * [a. Configure Hospital Router](#1-configure-hospital-router)
      * [b. Configure North-Core-Switch and South-Core-Switch](#2-configure-north-core-switch-and-south-core-switch)
      * [c. Configure North-Wing-Edge-Switch and South-Wing-Edge-Switch](#3-configure-north-wing-edge-switch-and-south-wing-edge-switch)
      * [d. Configure Data-Center-Core-switch](#4-configure-data-center-core-switch)
      * [e. 5. Configure DHCP Server](#5-configure-dhcp-server)
        * [Deliverable 3: Screenshot of a PC with proper DHCP address (config page in PT)](#deliverable-3-screenshot-of-a-pc-with-proper-dhcp-address-config-page-in-pt)
        * [Deliverable 4: Screenshot of PC's on different subnets pinging one another](#deliverable-4-screenshot-of-pcs-on-different-subnets-pinging-one-another)
        * [Deliverable 5: North PC pinging South PC](#deliverable-5-north-pc-pinging-south-pc)
      * [f. Configure DNS](#7-configure-dns)
        * [Deliverable 6: Screenshot of successful DNS resolution](#deliverable-6-screenshot-of-successful-dns-resolution)
      * [g. Bonus Activities](#8-bonus-activities)
        * [Final Packet Tracer File](#final-packet-tracer-file)
* Conclusion
  * [Reflection](#reflection)
***
#### Resources & Guides
* x
#### Reading - 2.1.1-2.1.4
* #### 2.1.1
  * DNS importance
    * DNS replaces old hosts file system (not scalable)
    * Maps human-readable domain names to IP addresses
    * implemented as a distributed, hierarchical database and an application-layer protocol
  * Structure
    * centralization (non layers) would mean failure points, bottlenecks, and scaling issues
    * DNS Heirarchy
      * Root servers
        * provide referrals to TLD servers when local DNS cannot resolve a query
      * TLDs
        * responsible for domains like .com, .edu, .gov, country domains (.jp, .es)
        * managed by organizations such as ICANN, Network Solutions, and Educause
      * Authoritative name servers
        * each organization with a internet host must have one
        * provide mappings for services like mail and web servers
        * can be managed internally or outsourced to ISPs
  * Query Process
    * client queries local DNS server
    * server checks cache and queries root server if nothing cached
    * root server points to appropriate TLD server
    * authoritative server provides final answer
* #### 2.1.2
  * Recursive Queries
    * local DNS server takes responsibility for resolving the query
    * root --> TLD --> authoritative server, then return answer to the host
    * used when a host requests an IP and the local DNS does the work on the clients behalf
    * typically only served for hosts on the same domain to reduce load
  * Iterative Queries
    * server queried can return the answer or a referral to another server
    * root --> tld --> authoritative server
    * client (local DNS server) iteratively follows chain in separate requests
  * Example
    * `client.auburn.edu` asks `dns.auburn.edu`, where is `www.mit.edu`?
    * if not cached, `dns.auburn.edu` performs recursive resolution
    * root replies with referral to .edu TLD
    * TLD refers to `mit.edu` authoritative name server, `ns.mit.edu`
    * `ns.mit.edu` provides original record
  * Authoritative name servers
    * contain original sets of recourse records (RRs) for their domain
    * secondary servers hold synchronized copies for reliability
    * 3 servers are recommended for redundancy
* #### 2.1.3
  * Local DNS server
    * default name server of a certain organization
    * acts as a proxy for client hosts, forwarding queries to the DNS heirarchy
    * uses DNS resolver process to map names to IPs
  * Resolvers
    * programs that query name servers and return results to clients
    * can run on clients, servers, DNS servers
    * cache mapping
  * Recursive vs. Caching servers
    * often synonymous
    * recursive server - resolves names fully for clients
    * caching server - stores answers to speed up repeated queries
    * Example - routers act as recursive/catching DNS servers, sometimes referred to as a DNS relay
  * Caching
    * prevents repeating full resolving process 
    * TTLs define how long mappings stay cached
    * reduces load on root and tld servers
  * Security/Access Control
    * "recursive access control" limits which hosts can use recusion
    * sensitive DNS zones should only be able to be queried by local users
    * redundancy ensures reliability
  * Protocol & Ports
    * DNS primarily uses UDP port 53 for lookups
    * TCP port 53 is used for large responses (more than 512 bytes) or zone transfers
    * firewalls/VPN rules must allow DNS traffic for remote resolution
  * Config
    * recursive servers need access to root server addresses
* #### 2.1.4
  * RRs (resource records) - building blocks of DNS responses
    * formats:
      * `(name, [pref.], value, type, [TTL])` simplified
      * `name [TTL] [Class] Type [pref.] value` used by BIND servers
    * Common RR types
      * A = hostname → IP address
      * NS = domain → authoritative name server
      * CNAME = alias → canonical name
      * MX = domain → mail server (with preference ranking)
  * Inserting RRs
    * domain must be registered with a registrar
    * registrar inserts NS and A records into the TLD server
    * authoritative server holds A, MX, and other domain-specific records
    * Example:
      * registrar inserts NS + A into .edu, authoritative DNS (dns.auburn.edu) manages detailed zone records
    * orgs. also outsource DNS to ISPs and hosting companies
  * MX and CNAME
    * DNS supports aliasing via CNAME record
    * MX records must point to canonical (A) records, not CNAMEs
    * best practice is MX --> A record --> IP address
  * nslookup
    * diagnostic tool for querying DNS directly
    * nslookup www.cnn.com → gets A record
    * can find authoritative and non-authoritative answers
    * used to test connectivity and DNS resolution
    * supports queries for A, MX, and NS records
***
#### Lab 5-1
* #### I. Design
  * #### 1. Plan you IP Address/Subnet scheme:
  * You will use 10.X.0.0/8 where X is your workstation number. **I'm using my laptop, I will use `10.9.0.0/8` just because 9 is my favorite number**
  * Create a table for your IP subnets that includes
    * Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway (Router) and DHCP pool ranges
    * You need to include the following subnets:
    * Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)
    * "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)
    * "Visitor" VLAN used by patients and guests (300 IP's)
    * "Office" VLAN used for administrative staff (300 IP's)
    * "Counseling" VLAN used by mental health practice (150 IPs)
  * #### Deliverable 1: Subnet Table
VLAN ID | VLAN_NAME | Hosts Needed | Network Address| Netmask | Router Address | Host Range | DHCP Pool Range
-- | -- | -- | -- | -- | -- | -- | --
100 | Office | 300 | 10.9.0.0 | /23, 255.255.254.0 | 10.9.0.1/23 | 10.9.0.2/23 - 10.9.1.254/23 | 10.9.0.5 - 10.9.1.49
120 | Clinic | 300 | 10.9.2.0 | /23, 255.255.254.0 | 10.9.2.1/23 | 10.9.2.2/23 - 10.9.3.254/23 | 10.9.2.5 - 10.9.3.49
140 | Visitor | 300 | 10.9.4.0 | /23, 255.255.254.0 | 10.9.4.1/23 | 10.9.4.2/23 - 10.9.5.254/23 | 10.9.4.5 - 10.9.5.49
200 | Counseling | 150 | 10.9.6.0 | /24, 255.255.255.0 | 10.9.6.1/24 | 10.9.6.2/24 - 10.9.6.254/23 | TBD
1 | Default | 150 | 10.9.7.0 | /24, 255.255.255.0 | 10.9.7.1/24 | 10.9.7.2/24 - 10.9.7.254/24 | 10.9.7.5 - 10.9.7.154
  * #### 2. Design the network in Packet Tracer:
    * Create Border/Distribution, Core, and Edge boundaries
      * NOTE: we will be using 1 Distribution area in this lab for simplicity - and the single Distribution Switch/Router is also the Border Router
      * Edge: North Wing switch, South Wing switch, and Counseling Center switch (South Wing):
        * use 2960's
      * Core: North-Core, South-Core, and Data-Center-Core switches
        * use 2960's
      * Add 2 servers to the core - one will be for DNS and one for DHCP
    * Border/Distribution: Hospital Router (Use 3560 Multilayer Switch)
  * #### Deliverable 2: Screenshot of Packet Tracer Workspace
    * <img width="1157" height="533" alt="image" src="https://github.com/user-attachments/assets/1eff317c-1c04-4e77-902f-5856fe82ae72" />
* #### II. Build
  * #### 1. Configure Hospital Router
    * Enable Routing
      * `enable`
      * `config t`
      * `ip routing`
    * Hostname
      * `hostname Hospital-Router`
    * Add VLANs to Router
      * `vlan 100`
      * `name office`
      * `vlan 120`
      * `name clinic`
      * `vlan 140`
      * `name visitor`
      * `vlan 200`
      * `name counseling`
    * Add IP addresses to VLAN interfaces
      * `interface vlan 1`
      * `ip address 10.9.7.1 255.255.255.0`
      * `no shutdown`
      * `interface vlan 100`
      * `ip address 10.9.0.1 255.255.254.0`
      * `interface vlan 120`
      * `ip address 10.9.2.1 255.255.254.0`
      * `interface vlan 140`
      * `ip address 10.9.4.1 255.255.254.0`
      * `interface vlan 200`
      * `ip address 10.9.6.1 255.255.255.0`
    * Configure trunk ports to connect to core switches
      * `interface FastEthernet0/1` (North-Core-Switch)
      * `switchport trunk encapsulation dot1q`
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 100,120,140`
      * `interface FastEthernet0/2` (South-Core-Switch)
      * `switchport trunk encapsulation dot1q`
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 100,120,140`
      * `interface FastEthernet0/3` (Data-Center-Core-Switch)
      * `switchport trunk encapsulation dot1q`
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 1`
    * `copy run start` to save
  * #### 2. Configure North-Core-Switch and South-Core-Switch
    * Hostname
      * `hostname North/South-Core-Switch`
    * Add VLANS
      * `vlan 100`
      * `name office`
      * `vlan 120`
      * `name clinic`
      * `vlan 140`
      * `name visitor`
    * Configure trunk ports to connect router and edge switch
      * `interface FastEthernet0/1` (Hospital-Router)
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 100,120,140`
      * `interface FastEthernet0/2` (North-Wing-Switch/South-Wing-Switch)
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 100,120,140`
    * `copy run start` to save
  * #### 3. Configure North-Wing-Edge-Switch and South-Wing-Edge-Switch
    * Hostname
      * `hostname North/South-Wing-Edge-Switch`
    * Add VLANS
      * `vlan 100`
      * `name office`
      * `vlan 120`
      * `name clinic`
      * `vlan 140`
      * `name visitor`
    * Assign 6 ports to Office
      * `interface range FastEthernet0/5-10`
      * `switchport access vlan 100`
    * Assign 6 ports to Clinic
      * `interface range FastEthernet0/11-16`
      * `switchport access vlan 120`
    * Assign 4 ports to Visitor
      * `interface range FastEthernet0/17-20`
      * `switchport access vlan 140`
    * Configure trunk port to connect core switch
      * `interface FastEthernet0/1`
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 100,120,140`
    * `copy run start` to save
  * #### 4. Configure Data-Center-Core-switch
    * Hostname
      * `hostname Data-Center-Core-Switch`
    * Only uses VLAN 1 (so minimal config required)
    * Connect Data-Center-Core to Router (Trunk not required on either side)
      * I made a trunk port on the router anyway so here's the trunk port :)
      * `interface FastEthernet0/1`
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 1`
  * <img width="851" height="555" alt="image" src="https://github.com/user-attachments/assets/7b7c501a-e2ff-4a89-93ea-7dd682daff47" />
  * #### 5. Configure DHCP Server
    * Assign DHCP server proper address
      * <img width="441" height="45" alt="image" src="https://github.com/user-attachments/assets/8514f47c-df2c-4ded-b24c-5d31629b189a" />
      * <img width="177" height="26" alt="image" src="https://github.com/user-attachments/assets/68c07e26-8ff7-4dcf-b3f7-9718dc3acd2a" />
    * Create DHCP pools for the client VLANs
      * Services > DHCP > Turn Service "On"
      * serverPool (vlan 1), server pool 10.9.7.5-10.9.7.154
        * <img width="952" height="89" alt="image" src="https://github.com/user-attachments/assets/4e5f33c8-96df-4fc6-ae1c-56f41bc72b78" />
      * Office (vlan 100), server pool 10.9.0.10-10.9.1.49
        * <img width="856" height="100" alt="image" src="https://github.com/user-attachments/assets/8f526e0d-5873-4931-a300-5d29f366bb05" />
      * Clinic (vlan 120), server pool 10.9.2.5-10.9.3.49
        * <img width="855" height="94" alt="image" src="https://github.com/user-attachments/assets/d42debec-ce78-484e-aa44-041933f28439" />
      * Visitor (vlan 140), server pool 10.9.4.5-10.9.5.49
        * <img width="855" height="88" alt="image" src="https://github.com/user-attachments/assets/72ccab0a-971c-4391-9f90-6f1954730a8e" />
    * Connect server to Data Center Core switch
    * To get DHCP working - don't forget "Helper"
      * Hospital Router: 
        * `interface vlan 1` 
        * `ip helper-address 10.9.7.2`
        * `interface vlan 100` 
        * `ip helper-address 10.9.7.2`
        * `interface vlan 120` 
        * `ip helper-address 10.9.7.2`
        * `interface vlan 140` 
        * `ip helper-address 10.9.7.2`
  * #### Deliverable 3: Screenshot of a PC with proper DHCP address (config page in PT)
      * <img width="617" height="123" alt="image" src="https://github.com/user-attachments/assets/5a341b5b-aab4-4f8b-9c1d-df48502c758e" />
  * #### Deliverable 4: Screenshot of PC's on different subnets pinging one another
    * <img width="639" height="156" alt="image" src="https://github.com/user-attachments/assets/f3905b3f-4896-45c1-821d-e9b77c41a60a" />
  * #### Deliverable 5: North PC pinging South PC
    * <img width="1069" height="171" alt="image" src="https://github.com/user-attachments/assets/91ecd0db-073e-47c8-913a-7e2d67fa1ca1" />
  * #### 7. Configure DNS
    * Assign appropriate IP address to the DNS server
      * <img width="390" height="95" alt="image" src="https://github.com/user-attachments/assets/c7db8f9f-7c16-4b48-a54b-dac0701af545" />
    * Connect to Data-Center-Core
    * Enable DNS services
    * Create A Records for your two servers:
      * ns.station-number-word.com (e.g. ns.twelve.com)
      * dhcp.station-number-word.com (e.g. dhcp.twelve.com)
        * <img width="627" height="102" alt="image" src="https://github.com/user-attachments/assets/6c488d63-b0df-4a25-ace2-7f05b921fa5f" />
    * Update DHCP server to assign DNS server to clients
      * <img width="94" height="204" alt="image" src="https://github.com/user-attachments/assets/4e70657b-1abf-498c-ac1c-908aba81f63c" />
      * <img width="205" height="146" alt="image" src="https://github.com/user-attachments/assets/d6d989a5-d254-4031-b36d-9d72b9cedeec" />
    * Verify that clients can resolve server IP's
  * #### Deliverable 6: Screenshot of successful DNS resolution
    * <img width="226" height="280" alt="image" src="https://github.com/user-attachments/assets/7cda5aed-0c86-4a9d-a6e8-1269b76900d5" />
  * #### 8. Bonus Activities:
    * Configuring Counseling Center Edge Switch and clients
      * add VLAN 200 to fa0/3 on Hospital Router
      * added VLAN 200 to South-Core-Switch, added to trunk ports fa0/1 and fa0/3
      * added VLAN 200 to Counseling-edge-switch, configured trunk port fa0/1 and access ports fa0/5-10 to use vlan 200
      * configured DHCP pool for counseling
        * <img width="645" height="91" alt="image" src="https://github.com/user-attachments/assets/cf6b57b7-0337-4d0a-adbf-7d023dcd0a05" />
        * `ip helper-address` on hospital-router for vlan 200
     * dhcp was able to assign an IP to counseling!
      * <img width="486" height="353" alt="image" src="https://github.com/user-attachments/assets/88040f6f-1992-4690-8c96-d9ab8f0c6323" />
    * Add additional servers to data center (web...) and configure DNS records
      * Add a new server
      * Assign IP
        * <img width="429" height="298" alt="image" src="https://github.com/user-attachments/assets/73038954-d4cb-43a3-a035-9960f6615c6b" />
      * Turn on HTTP and HTTPS
        * <img width="694" height="81" alt="image" src="https://github.com/user-attachments/assets/998e76d1-497c-46bf-805e-3dbddabfb90b" />
      * Add server to DNS
        * <img width="648" height="55" alt="image" src="https://github.com/user-attachments/assets/1fc87fde-bd79-4a98-85fe-607b9836ea28" />
      * I can access web.nine.com from a PC
         * <img width="845" height="275" alt="image" src="https://github.com/user-attachments/assets/744fb66e-4801-43c1-b134-4e673dc22e55" />
    * #### Final Packet Tracer File
      * <img width="930" height="651" alt="image" src="https://github.com/user-attachments/assets/6ebcef7f-d9a6-4579-90b9-5edd729fda28" />
      * https://drive.google.com/file/d/1fhyeCQVOYSaCojMbYJk2EelJVO1QK8yn/view?usp=sharing