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
