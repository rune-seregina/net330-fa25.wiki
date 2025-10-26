**Table of contents**
* Technical Content
  * [Lab 8-1B: OSPF PT Activity](#lab-8-1b-ospf-pt-activity)
    * [Edge Config](#edge-config)
    * [Router Config](#router-config)
    * [OSPF](#ospf)
    * [Screenshot Submissions](#screenshot-submissions)
    * [OSPF Authentication Config](#ospf-authentication-config)
    * [Packet Tracer File](#packet-tracer-file)
***
#### Lab 8-1B: OSPF PT Activity
Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway
-- | -- | -- | -- | --
Border-to-Data Center | 10.17.1.0 | 255.255.255.252 | 10.17.1.1 | Border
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
* #### Router config
  * turn on gig0/0 and gig0/1 for west-router, datacenter-router, and east-router
  * turn on gig0/2 for datacenter-router and gig0/0 on border-router
  * west-router
    * gig0/1: 10.17.40.1/24 (West-Router --> West-Switch)
    * gig0/0: 10.17.1.34/30 (West-Router --> DataCenter-Router)
  * east-router
    * gig0/1: 10.17.20.1/24 (East-Router --> East-Switch)
    * gig0/0: 10.17.1.22/30 (East-Router --> DataCenter-Router)
  * datacenter-router
    * gig0/1: 10.17.1.33/30 (datacenter-router --> west-router)
    * gig0/0: 10.17.1.21/30 (datacenter-router --> east-router)
    * gig0/2: 10.17.1.2/30 (datacenter-router --> border-router)
  * border-router
    * gig0/9: 10.17.1.1/30 (border-router --> datacenter-router)
  * <img width="874" height="643" alt="image" src="https://github.com/user-attachments/assets/a39e63f6-4736-41e9-afdb-c05fd397b751" />
* #### OSPF
  * On every router: 
    * `router ospf 1`
  * advertise on area 0 to all connected networks
    * west-router: 
      * `network 10.17.40.0 0.0.0.255 area 0`
      * `network 10.17.1.32 0.0.0.3 area 0`
    * east-router: 
      * `network 10.17.20.0 0.0.0.255 area 0`
      * `network 10.17.1.20 0.0.0.3 area 0`
    * datacenter-router: 
      * `network 10.17.1.32 0.0.0.3 area 0`
      * `network 10.17.1.20 0.0.0.3 area 0`
      * `network 10.17.1.0 0.0.0.3 area 0`
    * border-router
      * `network 10.17.1.0 0.0.0.3 area 0`
* #### Screenshot submissions
  * Successful ping of East and West PC
    * <img width="377" height="23" alt="image" src="https://github.com/user-attachments/assets/b5e68a51-7043-4c46-ab14-a1972ed83661" />
    * <img width="466" height="220" alt="image" src="https://github.com/user-attachments/assets/229bc835-78dc-4a3c-a10c-5816a5632272" />
  * Output of "sh ip route" on Data Center Router (this should show that all of the networks are in the table, with East and West acquired through OSPF)
    * <img width="656" height="335" alt="image" src="https://github.com/user-attachments/assets/da7d533f-682f-464a-8e37-345f17d938db" />
  * Output of "sh ip route" on East Router
    * <img width="655" height="316" alt="image" src="https://github.com/user-attachments/assets/bccbdcc3-2529-4461-8fca-cca74bb43ebb" />
  * Output of "sh ip route" on West Router
    * <img width="664" height="320" alt="image" src="https://github.com/user-attachments/assets/e93cd857-557d-433c-8ea7-e4a4132c07e9" />
* #### OSPF Authentication config
  * Rune-West-Router4
    * `interface gig0/0` (to Rune-DataCenter-Router3)
    * `ip ospf message-digest-key 1 md5 password1` (replace password1 with an actual value)
    * `ip ospf authentication message-digest`
  * Rune-East-Router2
    * `interface gig0/0` (to Rune-DataCenter-Router3)
    * `ip ospf message-digest-key 1 md5 password2`
    * `ip ospf authentication message-digest`
  * Rune-Border-Router1
    * `interface gig0/0` (to Rune-DataCenter-Router3)
    * `ip ospf message-digest-key 1 md5 password3`
    * `ip ospf authentication message-digest`
  * Rune-DataCenter-Router3
    * `interface gig0/0` (to Rune-East-Router2)
    * `ip ospf message-digest-key 1 md5 password2`
    * `ip ospf authentication message-digest`
    * `interface gig0/1` (to Rune-West-Router4)
    * `ip ospf message-digest-key 1 md5 password1` 
    * `ip ospf authentication message-digest`
    * `interface gig0/2` (to Rune-Border-Router1)
    * `ip ospf message-digest-key 1 md5 password3`
    * `ip ospf authentication message-digest`
* #### Packet Tracer File
  * https://drive.google.com/file/d/1Bat2u-gRr9KoQ8xngj_63veZGDfFLEKN/view?usp=sharing (pre-OSPF auth)
  * https://drive.google.com/file/d/11yzxkJxIAIivluJOV-KsjVsPW_fVC2_N/view?usp=sharing (after OSPF auth)