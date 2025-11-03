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
* #### Step I: Configure the Champlain College Router
  * Assign a General Prefix for the internal Champlain network.
    * `ipv6 general-prefix champ-pre 2620:E4:C000::/64`
  * Assign an IP Address for fa0/1
    * `interface fa0/1`
    * `ipv6 address 2620:E4:C000::1/64`
    * `no shutdown`
  * Enable IPv6 local routing
    * `ipv6 unicast-routing`
* #### Step II: config Champlain Host using SLAAC
  * On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
    * <img width="637" height="88" alt="image" src="https://github.com/user-attachments/assets/f0bf6822-79d5-4095-8d05-e11d85e61bc6" />
  * From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed
    * <img width="462" height="218" alt="image" src="https://github.com/user-attachments/assets/2f543665-4cc9-4c4f-9784-a82e11bbc18e" />