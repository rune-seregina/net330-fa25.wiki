**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 12-1 IPv6 PT Lab](#lab-12-1-ipv6-pt-lab)
***
#### Resources & Guides
* x
***
#### Lab 12-1 IPv6 PT Lab
* #### Guidelines
  * 2620:E4:C000::/64 assigned prefix to Champlain College
  * 2001:1890:139D::/64 assigned prefix to Middlebury College
  * 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.
* #### Configure the Champlain College Router
  * Assign a General Prefix for the internal Champlain network.
    * `ipv6 general-prefix champ-pre 2620:E4:C000::/64`
  * Assign an IP Address for fa0/1
    * `interface fa0/1`
    * `ipv6 address 2620:E4:C000::1/64`
    * `no shutdown`
  * Enable IPv6 local routing
    * `ipv6 unicast-routing`
* #### Config Champlain Host using SLAAC
  * On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
    * <img width="637" height="88" alt="image" src="https://github.com/user-attachments/assets/f0bf6822-79d5-4095-8d05-e11d85e61bc6" />
  * From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed
    * <img width="462" height="218" alt="image" src="https://github.com/user-attachments/assets/2f543665-4cc9-4c4f-9784-a82e11bbc18e" />
* #### Configure the Middlebury Router
  * Assign a General Prefix for the internal Champlain network.
    * `ipv6 general-prefix mid-pre 2001:1890:139D::/64`
  * Assign an IP Address for fa0/1
    * `interface fa0/1`
    * `ipv6 address 2001:1890:139D::1/64`
    * `no shutdown`
  * Enable IPv6 local routing
    * `ipv6 unicast-routing`
* #### Config Middlebury Host using SLAAC
  * On Middlebury Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configuration
    * <img width="645" height="84" alt="image" src="https://github.com/user-attachments/assets/03241709-95ec-4616-97f7-12b78d6f45ea" />
  * From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed
    * <img width="475" height="220" alt="image" src="https://github.com/user-attachments/assets/7f5dc54b-0e00-4139-b04d-3e0a8231a61a" />
* #### Configure VTEL Router
  * Enable ipv6 unicast-routing
    * `ipv6 unicast-routing`
  * Assign an IP address to F0/0 using the "eui" shortcut
    * `interface fa0/0`
    * `ipv6 address 1800:2200:185::/64 eui-64`
    * `no shutdown`
    * <img width="387" height="69" alt="image" src="https://github.com/user-attachments/assets/1932154c-98b7-4852-a1aa-42cc03fc22f6" />
* #### Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses
  * Autoconfig both:
    * `interface fa0/0`
    * `ipv6 address autoconfig`
* #### Configure IPv6 RIP so that the Routes are Broadcast