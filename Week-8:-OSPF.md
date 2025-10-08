**Table of contents**
* Technical Content
  * [Lab 8-1B: OSPF PT Activity](#lab-6-1-static-nat-configuration)
***
#### Lab 8-1B: Static NAT Configuration
Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway
-- | -- | -- | -- | --
Border-to-Data Center | 10.17.1.0 | 255.255.255.248 | 10.17.1.1 | Border
East-Router2 to Data Center | 10.17.1.20 | 255.255.255.252 | 10.17.1.21 | East-Router
DataCenter-to WestRouter4 | 10.17.1.32 | 255.255.255.252 | 10.17.1.33 | Data Center-Router
East | 10.17.20.0 | 255.255.255.0 | 10.17.20.1 | East-Router
West | 10.17.40.0 | 255.255.255.0 | 10.17.40.1 | West-Router
* #### Edge Config
  * West-PC
    * IP Address: 10.17.40.100/24
    * Default Gateway: 10.17.40.1
  * East-PC
    * IP Address: 10.17.20.100/24
    * Default Gateway: 10.17.20.1
* #### Other config
  * turn on gig0/0 and gig0/1 for west-router, datacenter-router, and east-router
  * turn on gig0/2 for datacenter-router and gig0/0 on border-router
  * west-router
    * gig0/1: 10.17.40.1/24 (West-Router --> West-Switch)
    * gig0/0: 10.17.1.34/30 (West-Router --> DataCenter-Router)
  * east-router
    * gig0/1
