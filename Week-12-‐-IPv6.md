**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 12-1 IPv6 PT Lab](#lab-12-1-ipv6-pt-lab)
***
#### Resources & Guides
* x
**
#### Lab 12-1 IPv6 PT Lab
* #### Guidelines
  * 2620:E4:C000::/64 assigned prefix to Champlain College
  * 2001:1890:139D::/64 assigned prefix to Middlebury College
  * 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.
* #### Step I: Configure the Champlain College Router
  * Assign a General Prefix for the internal Champlain network.
    * `ipv6 general-prefix champ-pre 2620:E4:C000::/64`