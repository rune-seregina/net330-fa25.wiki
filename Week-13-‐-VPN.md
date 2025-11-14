**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 13-1 IPSec PT 1](#lab-12-1-ipv6-pt-lab)
    * [Assign IP addresses and Routes](#assign-ip-addresses-and-routes)
    * [Configure Champlain Router](#configure-champlain-router)
    * [Configure Middlebury Router](#configure-middlebury-router)
    * [SUBMIT: Screenshots showing the full output of "show crypto ipsec sa" from both the Champlain and Middlebury Router showing that packets were encrypted/decrypted](#submit-screenshots-showing-the-full-output-of-show-crypto-ipsec-sa-from-both-the-champlain-and-middlebury-router-showing-that-packets-were-encrypteddecrypted)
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
* #### Configure Champlain Router
  * Create Access List
    * `access-list number permit ip src_net  src_mask_wildcard  dst_net  dst_mask_wildcard`
    * `access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255`
    * source network - champlain internal
    * dest network - middlebury internal
  * Configure IKE Phase 1 ISAKMP Policy
    * `crypto isakmp policy 10`
    * `encryption aes 256`
    * `authentication pre-share`
    * `group 5`
    * `exit`
    * `crypto isakmp key NET330 address 140.230.18.2`
  * Create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings:
    * `crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac`
  * Create the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. We will use sequence number 10 and identify it as an ipsec-isakmp map.
    * `crypto map VPN-MAP 10 ipsec-isakmp`
    * `description VPN connection to Middlebury`
    * `set peer 140.230.18.2`
    * `set transform-set VPN-SET`
    * `match address 101`
  * Configure the "crypto map" on the outgoing interface
    * `interface FastEthernet 0/0`
    * `crypto map VPN-MAP`
* #### Configure Middlebury Router
  * Create Access List
    * `access-list number permit ip src_net  src_mask_wildcard  dst_net  dst_mask_wildcard`
    * `access-list 101 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255`
    * source network - middlebury internal
    * dest network - champlain internal
  * Configure IKE Phase 1 ISAKMP Policy
    * `crypto isakmp policy 10`
    * `encryption aes 256`
    * `authentication pre-share`
    * `group 5`
    * `exit`
    * `crypto isakmp key NET330 address 216.93.144.2`
  * Create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings:
    * `crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac`
  * Create the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. We will use sequence number 10 and identify it as an ipsec-isakmp map.
    * `crypto map VPN-MAP 10 ipsec-isakmp`
    * `description VPN connection to Champlain`
    * `set peer 216.93.144.2`
    * `set transform-set VPN-SET`
    * `match address 101`
  * Configure the "crypto map" on the outgoing interface
    * `interface FastEthernet 0/0`
    * `crypto map VPN-MAP`
* #### SUBMIT: Screenshots showing the full output of "show crypto ipsec sa" from both the Champlain and Middlebury Router showing that packets were encrypted/decrypted
  * <img width="638" height="667" alt="image" src="https://github.com/user-attachments/assets/1816ac2a-c1de-4011-b706-628effddf2ee" />
  * <img width="615" height="666" alt="image" src="https://github.com/user-attachments/assets/e05694ae-94c1-4393-ab1e-494d17274c64" />