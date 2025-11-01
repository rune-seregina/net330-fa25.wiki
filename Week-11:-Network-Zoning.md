**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 11-1 Cisco Access-List Assignment](#lab-11-1-cisco-access-list-assignment)
    * [Create the ACL on router R3](#create-the-acl-on-router-r3)
      * [Apply the ACL R3](#apply-the-acl-r3)
      * [Test the Standard ACL R3](#test-the-standard-acl-r3)
      * [Save the config on all router](#save-the-config-on-all-router)
    * [Create the extended ACL on R2](#create-the-extended-acl-on-r2)
      * [Apply the ACL R2](#apply-the-acl-r2)
      * [Test the Extended ACL](#test-the-extended-acl)
    * [Configure the Standard ACL on R1](#configure-the-standard-acl-on-r1)
      * [Apply the ACL to the VTY lines](#apply-the-acl-to-the-vty-lines)
      * [Test the ACL R1](#test-the-acl-r1)
    * [Complete 2  out of 3 Additional Configurations (listed as Bonus Tasks in .pka) using Extended Access Lists on the appropriate router](#complete-2--out-of-3-additional-configurations-listed-as-bonus-tasks-in-pka-using-extended-access-lists-on-the-appropriate-router)
    * [Screenshot submission of all but VTY Line](#screenshot-submission-of-all-but-vty-line)
* Conclusion
  * [Packet Tracer File](#packet-tracer-file)
***
#### Resources & Guides
* x
***
#### Lab 11-1 Cisco Access-List Assignment
* #### Create the ACL on router R3
  * In global configuration mode, create a standard named ACL called STND-1.
    * `conf t`
    * `ip access-list standard STND-1`
  * In standard ACL configuration mode, add a statement that denies any packets with a source address of 192.168.11.0/24.
    * `deny 192.168.11.0 0.0.0.255`
  * Permit all other traffic.
    * `permit any`
* #### Apply the ACL R3
  * Apply the ACL STND-1 as a filter on packets entering R3 through Serial interface 0/0/0.
    * `interface se0/0/0`
    * `ip access-group STND-1 in`
* #### Test the Standard ACL R3
  * Test the ACL by pinging from PC3 to PC5. Since the ACL is designed to block traffic with source addresses from the 192.168.11.0/24 network, PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10).
    * <img width="352" height="83" alt="image" src="https://github.com/user-attachments/assets/790bea88-2b62-46c3-ac8d-308438070278" />
* #### Save the config on all router
  * `write memory`
  * `copy run start`
* #### Create the extended ACL on R2
  * In global configuration mode, create a named extended ACL called EXTEND-1.
    * `conf t`
    * `ip access-list extended EXTEND-1`
  * in extended ACL configuration mode, create the necessary statements to block traffic from the 192.168.10.0/24 network to the host.
    * `deny ip 192.168.10.0 0.0.0.255 host 192.168.11.1`
  * Permit all other traffic.
    * `permit ip any any`
* #### Apply the ACL R2
  * Apply the ACL EXTEND-1 as a filter of outbound packets leaving R2 through Serial interface 0/0/0.
    * `interface se0/0/0`
    * `ip access-group EXTEND-1 out`
* #### Test the Extended ACL
  * From PC-1, ping 200.200.200.1 on R1. These pings should fail, because all traffic from the 192.168.10.0/24 network is filtered when the destination is 200.200.200.1. If the destination is any other address, the pings should succeed. Confirm this by pinging PC-5 (192.169.30.10) from PC-1.
    * <img width="484" height="189" alt="image" src="https://github.com/user-attachments/assets/876349c3-52b7-45d8-a48e-4f9b627a587f" />
    * <img width="307" height="56" alt="image" src="https://github.com/user-attachments/assets/3c61a5c5-fc35-43c1-b695-be8517da813a" />
* #### Screenshot submission of all but VTY Line
  * <img width="667" height="512" alt="image" src="https://github.com/user-attachments/assets/0503aeb1-909a-43f9-a13f-6a6d516de5ba" />
* #### Configure the Standard ACL on R1
  * Configure a standard ACL on R1 that permits traffic from 10.2.2.0/30 and 192.168.30.0/24. Deny all other traffic. Call the ACL STND-2.
    * `ip access-list standard STND-2`
    * `permit 10.2.2.0 0.0.0.3`
    * `permit 192.168.30.0 0.0.0.255`
    * `deny any`
R1(config-std-nacl)# exit
* #### Apply the ACL to the VTY lines
  * Enter line configuration mode for VTY lines 0–4.
    * `line vty 0 4`
  * Use the access-class command to apply the ACL to the vty lines in the inbound direction. Note that this differs from the command used to apply ACLs to other interfaces.
    * `access-class STND-2 in`
* #### Test the ACL R1
  * Telnet to R1 from R2. Note that R2 does not have IP addresses in the address range listed in the ACL STND-2 permit statements. Connection attempts should fail.
    * <img width="388" height="65" alt="image" src="https://github.com/user-attachments/assets/b2823f6d-14c5-459b-9461-f8ddbfa5cb55" />
* #### Complete 2  out of 3 Additional Configurations (listed as Bonus Tasks in .pka) using Extended Access Lists on the appropriate router
  * Create an extended ACL
    * `ip access-list extended SERVER-ACCESS`
  * Deny the ISP from reaching the File Server
    * `deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210`
  * Allow only mail (SMTP) traffic to the Mail Server
    * `permit tcp any host 192.168.20.200 eq 25`
  * Permit all other traffic
    * permit ip any any`
  * Apply the ACL to the correct interface
    * `interface se0/0/0`
    * `ip access-group SERVER-ACCESS in`
  * Testing
    * <img width="299" height="54" alt="image" src="https://github.com/user-attachments/assets/cc5818cf-41a9-4560-8940-dda13c908ba5" />
    * <img width="260" height="39" alt="image" src="https://github.com/user-attachments/assets/fa952d36-c5bf-4345-beee-ae505c7e3a8d" />