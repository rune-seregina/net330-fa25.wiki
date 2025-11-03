**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 12-1 IPv6 PT Lab](#lab-12-1-ipv6-pt-lab)
    * [Guidelines](#guidelines)
    * [Configure the Champlain College Router](#configure-the-champlain-college-router)
    * [Config Champlain Host using SLAAC](#config-champlain-host-using-slaac)
    * [Configure the Middlebury Router](#configure-the-middlebury-router)
    * [Config Middlebury Host using SLAAC](#config-middlebury-host-using-slaac)
    * [Configure VTEL Router](#configure-vtel-router)
    * [Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses](#configure-middlebury-and-champlain-router-isp-interfaces-to-get-ipv6-addresses)
    * [Configure IPv6 RIP so that the Routes are Broadcast](#configure-ipv6-rip-so-that-the-routes-are-broadcast)
    * [Submit](#submit)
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
  * CC and MC Routers
    * `interface fa0/0`
    * `ipv6 rip process1 enable`
    * `interface fa0/1`
    * `ipv6 rip process1 enable`
  * VTEL Router
    * `interface fa0/0`
    * `ipv6 rip process1 enable`
* #### Submit:
  * Screenshots of output from "show ipv6 route" command on all 3 routers
    * <img width="607" height="336" alt="image" src="https://github.com/user-attachments/assets/007ee559-d495-4047-93c3-132eba18819f" />
    * <img width="626" height="306" alt="image" src="https://github.com/user-attachments/assets/1ec28eac-26a4-4ccf-968f-5b499607c681" />
    * <img width="612" height="336" alt="image" src="https://github.com/user-attachments/assets/8d45e43a-97a0-44c7-96bb-b8c2c75ae603" />
  * Screenshot of successful ping using ipv6 address between Champlain and Middlebury hosts
    * <img width="617" height="57" alt="image" src="https://github.com/user-attachments/assets/15151651-56ef-4dad-ac51-0bed0c62915f" />
