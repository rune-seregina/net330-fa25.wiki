**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 13-1 IPSec PT 1](#lab-12-1-ipv6-pt-lab)
***
#### Resources & Guides
* x
***
#### Lab 13-1 IPSec PT 1
* #### Assign IP addresses and Routes
  * Champlain Server: 172.16.84.100
  * Champlain Router:
    * fa0/1: 172.16.84.1/24
    * fa0/0: 216.93.144.2/24
    * DEFAULT ROUTE
      * `ip route 0.0.0.0 0.0.0.0 216.93.144.1`
  * VTEL ISP
    * fa0/0: 216.93.144.1/24
    * fa0/1: 140.230.18.1/24
  * Middlebury Router
    * fa0/0: 140.230.18.2/24
    * fa0/1: 192.168.25.1/24
    * DEFAULT ROUTE
      * `ip route 0.0.0.0 0.0.0.0 140.230.18.1`
  * Middlebury Server: 192.168.25.50
