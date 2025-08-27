**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 2-1](#lab-1-3)

* Conclusion
  * [Reflection](#reflection)
***
### Resources & Guides
x
***
#### Lab 2-1
* 1. Design Addressing
  * 10.x.0.0/16 where x is the number of the day you were born. **My birthday is 4/17, so my network is 10.17.0.0/16**
  * Complete the following table
<br></br>

VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address | Last Usable Host Address
-- | -- | -- | -- | -- | -- | --
1 | Management | 250 | 10.17.0.0 | /24 | 10.17.0.1/24 | 10.17.0.254/24
100 | FacStaff | 200 | 10.17.1.0  | /24 | 10.17.1.1/24 | 10.17.1.254/24
110 | Student | 450 | 10.17.2.0  | /23 | 10.17.2.1/23  | 10.17.3.254/23
130 | StuLab1 | 35 | 10.17.4.0  | /26 | 10.17.4.1/26  | 10.17.4.62/26
140 | StuLab2 | 35 | 10.17.4.64  | /26  | 10.17.4.65  | 10.17.4.126
200 | StuWireless | 900 | 10.17.4.128  |   |   |
210 | FSWireless | 650 |   |   |   |

***
#### **Reflection**
I had a lot of fun getting both un-rusty in Packet Tracer basics and making a simple hardware network for the first time!